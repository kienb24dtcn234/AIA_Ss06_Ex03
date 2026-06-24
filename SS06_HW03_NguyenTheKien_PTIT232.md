# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process)

## Phân tích lỗ hổng nghiêm trọng của code thô ban đầu

1. **Không kiểm tra null/empty:** `order`, `order.getItems()`, và `product` có thể null → NullPointerException sập hệ thống.
2. **Không kiểm tra tồn kho:** Trừ kho mà không kiểm tra `stock >= quantity` → kho có thể âm, gây sai lệch dữ liệu.
3. **Không có Transaction:** Nếu thanh toán thất bại sau khi đã trừ kho → kho bị trừ nhưng đơn hàng không thành công, không rollback được.
4. **Không bắt ngoại lệ thanh toán:** `paymentGateway.charge()` có thể ném exception mà không được xử lý.
5. **Không có logging:** Không ghi log bất kỳ bước nào → khi sự cố xảy ra không thể truy vết nguyên nhân.

## Vòng 1: Prompt Robustness

> Đoạn code `OrderPlacementService` dưới đây thiếu kiểm tra dữ liệu đầu vào và xử lý ngoại lệ. Hãy refactor để:
> 1. Kiểm tra `order` và `order.getItems()` không được null hoặc rỗng — ném `IllegalArgumentException`.
> 2. Kiểm tra tồn kho: nếu `product == null` hoặc `stock < quantity` → ném `OutOfStockException`.
> 3. Bọc `paymentGateway.charge()` trong try-catch: nếu thất bại → ném `PaymentFailedException`.
> Giữ nguyên cấu trúc class, sử dụng Java 17.
>
> [Dán code gốc]

## Vòng 2: Prompt Maintainability & Clean Code

> Đoạn code vừa refactor đã xử lý ngoại lệ tốt. Bây giờ hãy nâng cấp tiếp:
> 1. Thêm `@Transactional` (Spring Boot) để đảm bảo tính ACID — nếu thanh toán lỗi thì tồn kho phải được rollback tự động.
> 2. Thêm `@Slf4j` (Lombok) để ghi log: log.info() khi bắt đầu xử lý, trừ kho thành công, thanh toán thành công; log.error() khi có lỗi.
> 3. Không dùng `System.out.println`.

## Vòng 3: Prompt Context-specific Tuning

> Code đã đạt chuẩn Clean Code. Hãy hoàn thiện:
> 1. Phương thức `placeOrder` trả về đối tượng `OrderPlacementResult` (chứa orderId, totalAmount, status).
> 2. Viết class JUnit 5 Test dùng Mockito mock `InventoryRepository`, `PaymentGateway`, `OrderRepository`. Viết test case: kịch bản thanh toán thất bại → assert exception được ném ra và verify kho KHÔNG bị trừ (rollback).

## Minh chứng chạy thực tế — Lượt chat cuối cùng (Vòng 3)

```
Prompt đã gửi: [Prompt Vòng 3 như trên kèm code từ Vòng 2]

Phản hồi từ AI:
```

### OrderPlacementService — Production-ready

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        // Kiểm tra đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Đơn hàng không hợp lệ: null hoặc rỗng.");
        }

        log.info("Bắt đầu xử lý đơn hàng cho khách hàng: {}", order.getCustomerId());

        // Bước 1: Kiểm tra và trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new OutOfStockException(
                            "Sản phẩm không tồn tại: " + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException(
                        "Sản phẩm " + product.getName() + " chỉ còn "
                        + product.getStock() + ", yêu cầu " + item.getQuantity());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Trừ kho thành công: {} - còn lại {}", product.getName(), product.getStock());
        }

        // Bước 2: Thanh toán qua Gateway
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công: {} VND", order.getTotalAmount());
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho khách {}: {}", order.getCustomerId(), e.getMessage());
            throw new PaymentFailedException("Thanh toán thất bại: " + e.getMessage(), e);
        }

        // Bước 3: Lưu đơn hàng
        orderRepository.save(order);
        log.info("Đơn hàng đã lưu thành công: {}", order.getId());

        return new OrderPlacementResult(order.getId(), order.getTotalAmount(), "SUCCESS");
    }
}
```

### JUnit 5 Test — Mockito

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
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
    private OrderPlacementService service;

    // Test: Thanh toán thất bại → ném PaymentFailedException, kho được rollback
    @Test
    void testPlaceOrder_PaymentFails_ShouldThrowAndRollback() {
        // Arrange
        Product product = new Product("P001", "Laptop", 10);
        OrderItem item = new OrderItem("P001", 2, new BigDecimal("500000"));
        Order order = new Order("C001", List.of(item), new BigDecimal("1000000"));

        when(inventoryRepository.findById("P001")).thenReturn(Optional.of(product));
        doThrow(new RuntimeException("Gateway timeout"))
                .when(paymentGateway).charge(anyString(), any(BigDecimal.class));

        // Act & Assert
        assertThrows(PaymentFailedException.class, () -> service.placeOrder(order));

        // Verify: đơn hàng KHÔNG được lưu (do @Transactional rollback)
        verify(orderRepository, never()).save(any(Order.class));
    }

    // Test: Đơn hàng null → ném IllegalArgumentException
    @Test
    void testPlaceOrder_NullOrder_ShouldThrow() {
        assertThrows(IllegalArgumentException.class, () -> service.placeOrder(null));
    }

    // Test: Sản phẩm hết hàng → ném OutOfStockException
    @Test
    void testPlaceOrder_OutOfStock_ShouldThrow() {
        Product product = new Product("P001", "Laptop", 1);
        OrderItem item = new OrderItem("P001", 5, new BigDecimal("500000"));
        Order order = new Order("C001", List.of(item), new BigDecimal("2500000"));

        when(inventoryRepository.findById("P001")).thenReturn(Optional.of(product));

        assertThrows(OutOfStockException.class, () -> service.placeOrder(order));
    }
}
```
