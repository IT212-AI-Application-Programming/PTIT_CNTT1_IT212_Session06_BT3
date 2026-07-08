# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

Đoạn code của lập trình viên tập sự mắc phải những lỗi chí mạng ảnh hưởng đến cả bảo mật, toàn vẹn dữ liệu và quá trình vận hành hệ thống:
- **Thiếu tính nguyên tử của giao dịch (No ACID/Atomicity):** Hệ thống thực hiện trừ tồn kho *trước* khi gọi thanh toán và *thiếu* annotation `@Transactional`. Nếu cổng thanh toán gặp sự cố hoặc database lỗi lúc lưu đơn hàng, số lượng tồn kho đã bị trừ trong vòng lặp trước đó sẽ KHÔNG được hoàn lại (rollback), gây thất thoát số liệu ảo và sai lệch kế toán.
- **Rủi ro NullPointerException (NPE):** Phương thức `findById(item.getProductId()).orElse(null)` có thể trả về giá trị `null` nếu ID sản phẩm bị sai hoặc sản phẩm bị xóa. Khi gọi tiếp `product.setStock(...)`, hệ thống sẽ lập tức crash với lỗi `NullPointerException`.
- **Thiếu kiểm duyệt logic nghiệp vụ (No Business Logic Validation):** Đoạn code lấy tồn kho hiện tại trừ thẳng đi số lượng mua mà không hề kiểm tra xem kho có đủ hàng hay không (`product.getStock() >= item.getQuantity()`). Hệ quả là số lượng tồn kho trong database có thể bị kéo xuống số âm.
- **Thiếu bắt và xử lý ngoại lệ:** Không có cơ chế quản lý và ném ngoại lệ rõ ràng khi gọi phương thức thanh toán `paymentGateway.charge()`.
- **Thiếu Logging:** Khi hệ thống crash hoặc hoạt động, không có một dòng log nào được sinh ra, khiến việc vận hành, theo dõi luồng xử lý và dò lỗi (troubleshooting) trên Production trở nên vô vọng.

---

## 2. Chi tiết 3 lượt Prompt cải tiến (Refinement Chain)

Dưới đây là chuỗi 3 prompt (được gửi tuần tự cho AI theo kỹ thuật Refinement) để mài dũa đoạn code thô thành mã nguồn chuẩn doanh nghiệp:

**[Prompt - Vòng 1: Robustness (Tính mạnh mẽ & Xử lý lỗi)]**
```text
Dưới đây là một đoạn code xử lý đặt hàng bằng Java đang có nhiều lỗ hổng:
[Chèn đoạn code thô ban đầu]
Hãy refactor đoạn code này để đảm bảo tính an toàn về dữ liệu:
1. Thêm các kiểm tra dữ liệu đầu vào (ném ngoại lệ nếu order null hoặc danh sách items rỗng).
2. Xử lý an toàn trường hợp không tìm thấy sản phẩm khi gọi `findById`.
3. Kiểm tra số lượng tồn kho: Nếu số lượng mua vượt quá số lượng tồn kho hiện tại, hãy ném ra ngoại lệ `OutOfStockException`.
4. Bắt lỗi phát sinh từ cổng thanh toán, nếu `paymentGateway.charge()` thất bại (trả về false hoặc ném exception), hãy ném ra ngoại lệ `PaymentFailedException`.
```

**[Prompt - Vòng 2: Maintainability & Clean Code (Bảo trì & Code sạch)]**
```text
Tuyệt vời. Bây giờ hãy tiếp tục nâng cấp đoạn code bạn vừa sinh ra ở vòng 1 để đạt chuẩn kiến trúc Production của Spring Boot:
1. Thêm annotation `@Transactional` vào phương thức để đảm bảo tính ACID. Hãy giải thích ngắn gọn bằng comment tại sao việc này giúp rollback lại số lượng tồn kho nếu quá trình thanh toán thất bại.
2. Tích hợp thư viện Lombok: Sử dụng `@RequiredArgsConstructor` để inject các dependency (bỏ qua autowired rườm rà) và `@Slf4j` để khai báo logger.
3. Ghi log (Logging) các bước xử lý chi tiết: Ghi log ở mức INFO khi bắt đầu tiến trình đặt hàng, khi trừ kho thành công và khi thanh toán thành công. Ghi log ở mức ERROR khi xảy ra ngoại lệ (hết hàng, lỗi thanh toán...).
```

**[Prompt - Vòng 3: Context-specific Tuning (Tinh chỉnh nghiệp vụ & Testing)]**
```text
Rất tốt. Để hoàn thiện tính năng này một cách triệt để, hãy thực hiện yêu cầu cuối cùng:
1. Thay vì kiểu trả về của hàm là `void`, hãy tạo một class `OrderPlacementResult` chứa trạng thái (success), mã giao dịch (transactionId) và message phản hồi.
2. Viết một class kiểm thử (JUnit 5 Test) cho class `OrderPlacementService` này. Sử dụng thư viện Mockito để mock các repository và gateway.
3. Bắt buộc phải viết một Test case kiểm thử kịch bản "Thanh toán thất bại" (nghĩa là ném ra PaymentFailedException), và sử dụng `verify(..., never())` của Mockito để khẳng định rằng `orderRepository.save()` KHÔNG được gọi, chứng minh quá trình đã được ngăn chặn và giao dịch sẵn sàng bị rollback.
```

---

## 3. Minh chứng chạy thực tế (Phản hồi của AI ở lượt cuối cùng)

*Dưới đây là mã nguồn trả về từ AI sau khi thực hiện trọn vẹn 3 vòng Refinement Prompt:*

### 1. Các Class phụ trợ (Exceptions & Result Object)
```java
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) { super(message); }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) { super(message); }
}

import lombok.Builder;
import lombok.Data;

@Data
@Builder
public class OrderPlacementResult {
    private boolean success;
    private String transactionId;
    private String message;
}
```

### 2. Service Class hoàn thiện (Production-ready)
```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    // @Transactional sẽ đảm bảo mọi thao tác save() trong thân hàm được gộp chung vào 1 giao dịch. 
    // Nếu có Exception (như PaymentFailedException) ném ra, Spring sẽ tự động Rollback lại database, 
    // nghĩa là số lượng tồn kho đã trừ sẽ được hoàn lại nguyên vẹn.
    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Dữ liệu đơn hàng không hợp lệ (Null hoặc Empty).");
            throw new IllegalArgumentException("Đơn hàng phải chứa ít nhất 1 sản phẩm.");
        }

        log.info("Bắt đầu xử lý đơn hàng cho Customer ID: {}", order.getCustomerId());

        try {
            // Bước 1: Kiểm tra và Trừ kho
            for (OrderItem item : order.getItems()) {
                Product product = inventoryRepository.findById(item.getProductId())
                        .orElseThrow(() -> new IllegalArgumentException("Không tìm thấy sản phẩm với ID: " + item.getProductId()));

                if (product.getStock() < item.getQuantity()) {
                    log.error("Sản phẩm ID {} đã hết hàng hoặc không đủ số lượng. Tồn kho: {}, Khách mua: {}", 
                              product.getId(), product.getStock(), item.getQuantity());
                    throw new OutOfStockException("Sản phẩm " + product.getName() + " không đủ số lượng.");
                }

                product.setStock(product.getStock() - item.getQuantity());
                inventoryRepository.save(product);
                log.info("Đã trừ kho thành công cho sản phẩm ID: {}", product.getId());
            }

            // Bước 2: Gọi cổng thanh toán
            log.info("Bắt đầu gọi cổng thanh toán cho số tiền: {}", order.getTotalAmount());
            boolean paymentSuccess = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            if (!paymentSuccess) {
                throw new PaymentFailedException("Cổng thanh toán từ chối giao dịch.");
            }
            log.info("Thanh toán thành công qua Gateway.");

            // Bước 3: Lưu dữ liệu đơn hàng
            Order savedOrder = orderRepository.save(order);
            log.info("Đã lưu đơn hàng thành công với Order ID: {}", savedOrder.getId());

            return OrderPlacementResult.builder()
                    .success(true)
                    .transactionId(String.valueOf(savedOrder.getId()))
                    .message("Đặt hàng thành công.")
                    .build();

        } catch (OutOfStockException | PaymentFailedException | IllegalArgumentException e) {
            log.error("Giao dịch đặt hàng thất bại, tiến hành Rollback. Nguyên nhân: {}", e.getMessage());
            // Ném exception ra ngoài để @Transactional bắt được và thực thi thao tác Rollback Database
            throw e; 
        } catch (Exception e) {
            log.error("Lỗi hệ thống nghiêm trọng không xác định trong quá trình đặt hàng", e);
            throw new RuntimeException("Đặt hàng thất bại do sự cố hệ thống", e);
        }
    }
}
```

### 3. JUnit 5 Test Class (Mockito) cho kịch bản Rollback
```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void shouldRollbackInventoryAndNotSaveOrder_whenPaymentFails() {
        // Arrange (Chuẩn bị dữ liệu mock)
        Product mockProduct = new Product();
        mockProduct.setId(100L);
        mockProduct.setStock(50);

        OrderItem item = new OrderItem();
        item.setProductId(100L);
        item.setQuantity(5);

        Order order = new Order();
        order.setCustomerId("USER-999");
        order.setTotalAmount(new BigDecimal("1000000"));
        order.setItems(List.of(item));

        // Khi tìm kiếm sản phẩm -> trả về sản phẩm hợp lệ
        when(inventoryRepository.findById(100L)).thenReturn(Optional.of(mockProduct));
        
        // Giả lập cổng thanh toán bị LỖI (trả về false)
        when(paymentGateway.charge(anyString(), any(BigDecimal.class))).thenReturn(false);

        // Act & Assert (Chạy hàm và kiểm tra Exception có bắn ra không)
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(order);
        });

        // Verify: Hàm save của inventoryRepository ĐÃ ĐƯỢC GỌI 1 lần (đã trừ kho ảo trong Ram)
        verify(inventoryRepository, times(1)).save(mockProduct);
        
        // Verify (Mục đích chứng minh Rollback): Hàm save của orderRepository TUYỆT ĐỐI KHÔNG ĐƯỢC GỌI 
        // do Exception ném ra trước đó đã cắt đứt luồng và chuyển Spring sang chế độ Rollback.
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```
