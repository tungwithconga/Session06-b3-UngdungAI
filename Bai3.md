# BÀI 3: Refactor & Nâng cấp Giao dịch

## Refinement Process - Robustness & Logging

---

## 1. Phân tích lỗ hổng của đoạn code ban đầu

Đoạn code ban đầu có nhiều lỗi nghiêm trọng:

1. **Không kiểm tra dữ liệu đầu vào**
   `order`, `order.getItems()`, `productId`, `quantity`, `totalAmount` có thể bị `null` hoặc không hợp lệ.

2. **Dễ gây NullPointerException**
   Dòng `orElse(null)` có thể trả về `null`, sau đó gọi `product.setStock(...)` sẽ lỗi.

3. **Không kiểm tra tồn kho**
   Nếu khách mua vượt số lượng tồn kho, hệ thống vẫn trừ kho, dẫn đến số lượng âm.

4. **Không có transaction**
   Nếu đã trừ kho nhưng thanh toán thất bại, dữ liệu kho có thể bị sai vì không rollback.

5. **Không xử lý lỗi payment gateway**
   Nếu cổng thanh toán lỗi, hệ thống không ném exception nghiệp vụ rõ ràng.

6. **Không có log**
   Không thể theo dõi quá trình xử lý đơn hàng khi xảy ra lỗi.

7. **Khó bảo trì**
   Code gom nhiều trách nhiệm vào một method, không tách validation, trừ kho, thanh toán, lưu đơn.

---

## 2. Chuỗi Prompt Cải tiến 3 vòng

### Vòng 1: Robustness

```text
Bạn hãy đóng vai trò Senior Java Backend Developer.

Hãy refactor đoạn code OrderPlacementService để tăng tính an toàn dữ liệu.

Yêu cầu:
1. Kiểm tra dữ liệu đầu vào:
   - order không được null
   - danh sách items không được null hoặc empty
   - productId không được null
   - quantity phải lớn hơn 0
   - totalAmount không được null và phải lớn hơn 0
2. Không dùng orElse(null).
3. Nếu không tìm thấy sản phẩm thì ném ProductNotFoundException.
4. Nếu tồn kho không đủ thì ném OutOfStockException.
5. Nếu payment gateway thất bại thì ném PaymentFailedException.
6. Code rõ ràng, tách method nhỏ nếu cần.

Đầu ra: cung cấp class OrderPlacementService sau khi refactor.
```

---

### Vòng 2: Maintainability & Clean Code

```text
Tiếp tục cải tiến code ở vòng 1 theo hướng production-ready trong Spring Boot.

Yêu cầu:
1. Thêm @Service.
2. Thêm @Transactional để đảm bảo tính nguyên tử.
3. Nếu thanh toán thất bại thì các thay đổi tồn kho phải được rollback.
4. Dùng Lombok:
   - @RequiredArgsConstructor
   - @Slf4j
5. Ghi log INFO cho các bước:
   - bắt đầu xử lý đơn hàng
   - kiểm tra tồn kho
   - trừ kho
   - gọi payment gateway
   - lưu đơn hàng thành công
6. Ghi log ERROR khi:
   - tồn kho không đủ
   - thanh toán thất bại
   - dữ liệu đầu vào không hợp lệ
7. Code cần dễ đọc, dễ bảo trì.

Đầu ra: class OrderPlacementService hoàn chỉnh.
```

---

### Vòng 3: Context-specific Tuning

```text
Tiếp tục tối ưu code ở vòng 2 theo yêu cầu nghiệp vụ cụ thể.

Yêu cầu:
1. Method placeOrder không trả về void nữa.
2. Trả về đối tượng OrderPlacementResult gồm:
   - orderId
   - status
   - message
   - totalAmount
3. Viết class JUnit Test dùng JUnit 5 và Mockito.
4. Test case bắt buộc:
   - Khi payment gateway thất bại
   - Hệ thống phải ném PaymentFailedException
   - OrderRepository không được save order
   - Luồng xử lý phải nằm trong @Transactional để rollback tồn kho
5. Ghi chú rõ rằng rollback dữ liệu thật được Spring Transaction Manager đảm bảo khi chạy với database thật.

Đầu ra:
1. OrderPlacementService hoàn chỉnh
2. OrderPlacementResult
3. Các exception cần thiết
4. Class OrderPlacementServiceTest dùng Mockito
```

---

## 3. Minh chứng chạy thực tế: Log phản hồi AI cuối cùng

````text
===== AI RESPONSE LOG START =====

# 1. Kết quả refactor cuối cùng

Dưới đây là phiên bản OrderPlacementService theo hướng production-ready. Code đã bổ sung validation, kiểm tra tồn kho, xử lý lỗi payment, @Transactional, Lombok, logging và đối tượng kết quả OrderPlacementResult.

---

# 2. OrderPlacementService.java

```java
package com.speedycart.order;

import com.speedycart.inventory.InventoryRepository;
import com.speedycart.inventory.Product;
import com.speedycart.payment.PaymentGateway;
import com.speedycart.payment.PaymentGatewayException;
import com.speedycart.payment.PaymentReceipt;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        validateOrder(order);

        log.info("Start placing order for customerId={}", order.getCustomerId());

        deductInventory(order);

        PaymentReceipt paymentReceipt = chargePayment(order);

        order.setPaymentReference(paymentReceipt.getPaymentId());
        order.setStatus(OrderStatus.PAID);

        Order savedOrder = orderRepository.save(order);

        log.info("Order placed successfully. orderId={}, customerId={}",
                savedOrder.getId(), savedOrder.getCustomerId());

        return new OrderPlacementResult(
                savedOrder.getId(),
                "SUCCESS",
                "Order placed successfully",
                savedOrder.getTotalAmount()
        );
    }

    private void validateOrder(Order order) {
        if (order == null) {
            log.error("Order is null");
            throw new IllegalArgumentException("Order must not be null");
        }

        if (order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Order items are empty. customerId={}", order.getCustomerId());
            throw new IllegalArgumentException("Order items must not be empty");
        }

        if (order.getCustomerId() == null) {
            log.error("CustomerId is null");
            throw new IllegalArgumentException("CustomerId must not be null");
        }

        if (order.getTotalAmount() == null ||
                order.getTotalAmount().compareTo(BigDecimal.ZERO) <= 0) {
            log.error("Invalid total amount. customerId={}, totalAmount={}",
                    order.getCustomerId(), order.getTotalAmount());
            throw new IllegalArgumentException("Total amount must be greater than zero");
        }

        for (OrderItem item : order.getItems()) {
            if (item.getProductId() == null) {
                log.error("ProductId is null. customerId={}", order.getCustomerId());
                throw new IllegalArgumentException("ProductId must not be null");
            }

            if (item.getQuantity() <= 0) {
                log.error("Invalid quantity. productId={}, quantity={}",
                        item.getProductId(), item.getQuantity());
                throw new IllegalArgumentException("Quantity must be greater than zero");
            }
        }
    }

    private void deductInventory(Order order) {
        for (OrderItem item : order.getItems()) {
            log.info("Checking inventory. productId={}, quantity={}",
                    item.getProductId(), item.getQuantity());

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new ProductNotFoundException(
                            "Product not found: " + item.getProductId()
                    ));

            if (product.getStock() < item.getQuantity()) {
                log.error("Out of stock. productId={}, currentStock={}, requestedQuantity={}",
                        product.getId(), product.getStock(), item.getQuantity());

                throw new OutOfStockException(
                        "Product " + product.getId() + " does not have enough stock"
                );
            }

            int newStock = product.getStock() - item.getQuantity();
            product.setStock(newStock);

            inventoryRepository.save(product);

            log.info("Inventory deducted. productId={}, newStock={}",
                    product.getId(), newStock);
        }
    }

    private PaymentReceipt chargePayment(Order order) {
        try {
            log.info("Charging payment. customerId={}, amount={}",
                    order.getCustomerId(), order.getTotalAmount());

            return paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount()
            );

        } catch (PaymentGatewayException ex) {
            log.error("Payment failed. customerId={}, amount={}, reason={}",
                    order.getCustomerId(), order.getTotalAmount(), ex.getMessage());

            throw new PaymentFailedException(
                    "Payment failed for customerId=" + order.getCustomerId(),
                    ex
            );
        }
    }
}
````

---

# 3. OrderPlacementResult.java

```java
package com.speedycart.order;

import java.math.BigDecimal;

public record OrderPlacementResult(
        Long orderId,
        String status,
        String message,
        BigDecimal totalAmount
) {
}
```

---

# 4. Exception classes

```java
package com.speedycart.order;

public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.speedycart.order;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
```

```java
package com.speedycart.order;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

# 5. OrderPlacementServiceTest.java

```java
package com.speedycart.order;

import com.speedycart.inventory.InventoryRepository;
import com.speedycart.inventory.Product;
import com.speedycart.payment.PaymentGateway;
import com.speedycart.payment.PaymentGatewayException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.transaction.annotation.Transactional;

import java.lang.reflect.Method;
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void placeOrder_whenPaymentFails_shouldThrowPaymentFailedExceptionAndNotSaveOrder()
            throws Exception {

        Product product = new Product();
        product.setId(1L);
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();
        order.setCustomerId(100L);
        order.setTotalAmount(new BigDecimal("500000"));
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        when(paymentGateway.charge(100L, new BigDecimal("500000")))
                .thenThrow(new PaymentGatewayException("Gateway timeout"));

        assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        verify(inventoryRepository).findById(1L);
        verify(inventoryRepository).save(product);
        verify(paymentGateway).charge(100L, new BigDecimal("500000"));
        verify(orderRepository, never()).save(any(Order.class));

        Method method = OrderPlacementService.class
                .getMethod("placeOrder", Order.class);

        assertTrue(
                method.isAnnotationPresent(Transactional.class),
                "placeOrder must be annotated with @Transactional for rollback"
        );
    }
}
```

---

# 6. Ghi chú về rollback

Trong unit test dùng Mockito, ta có thể kiểm tra:

* PaymentFailedException được ném ra.
* OrderRepository không lưu đơn hàng.
* Method placeOrder có @Transactional.

Rollback dữ liệu tồn kho thật sự được Spring Transaction Manager đảm bảo khi chạy trong môi trường Spring Boot với database thật. Vì vậy, để kiểm chứng rollback ở mức database, nên viết thêm integration test dùng @SpringBootTest hoặc @DataJpaTest.

---

# 7. Kết luận

Code sau khi refactor đã tốt hơn bản ban đầu vì:

1. Có kiểm tra dữ liệu đầu vào.
2. Không còn dùng orElse(null).
3. Có kiểm tra tồn kho.
4. Có exception nghiệp vụ rõ ràng.
5. Có @Transactional để đảm bảo atomicity.
6. Có log INFO và ERROR.
7. Có kết quả trả về chuẩn OrderPlacementResult.
8. Có test case kiểm tra kịch bản payment thất bại.

===== AI RESPONSE LOG END =====

```
```
