# BÀI 2: Tối ưu Prompt (Multiple Options + Trade-offs + What-if Scenario)

## Prompt sau khi tối ưu

**Vai trò (Role):**
Bạn là Senior Software Architect chuyên thiết kế hệ thống phân tán và xử lý bất đồng bộ quy mô lớn.

**Bối cảnh (Context):**
Tôi đang xây dựng Notification Service cho hệ thống thương mại điện tử. Khi có chương trình khuyến mãi, hệ thống cần gửi Email và SMS cho khoảng 1 triệu người dùng. Nếu gửi đồng bộ trong API Request sẽ gây Timeout và nghẽn hệ thống.

**Nhiệm vụ (Task):**

1. Đề xuất ít nhất 3 phương án triển khai gửi thông báo bất đồng bộ:

   * Spring Boot @Async + ThreadPool
   * Message Queue (RabbitMQ)
   * Apache Kafka

2. Lập bảng so sánh chi tiết giữa các phương án theo các tiêu chí:

   * Hiệu năng
   * Khả năng mở rộng
   * Độ tin cậy
   * Khả năng retry
   * Độ phức tạp triển khai
   * Chi phí vận hành

3. Phân tích Trade-offs của từng giải pháp và đề xuất phương án phù hợp nhất cho hệ thống 1 triệu người dùng.

4. Phân tích các kịch bản What-if:

   * Điều gì xảy ra nếu Mail Server bị lỗi?
   * Điều gì xảy ra nếu RabbitMQ hoặc Kafka bị quá tải?
   * Điều gì xảy ra nếu có 1 triệu request gửi cùng lúc?
   * Làm thế nào để Retry, Dead Letter Queue và Rate Limiting hoạt động?

5. Sau khi hoàn thành phân tích, sinh ra kiến trúc đề xuất và mã nguồn Spring Boot minh họa.

**Yêu cầu đầu ra (Output Format):**

* Bảng so sánh.
* Phân tích ưu nhược điểm.
* Phân tích What-if.
* Kiến trúc đề xuất.
* Mã nguồn Java minh họa.

---

## Ví dụ phản hồi AI

```text
BẢNG SO SÁNH

+----------------------+---------+-----------+----------+-------+------------+
| Giải pháp            | Scale   | Reliability | Retry  | Cost  | Complexity |
+----------------------+---------+-----------+----------+-------+------------+
| @Async               | Trung bình | Thấp    | Hạn chế | Thấp  | Thấp       |
| RabbitMQ             | Cao     | Cao       | Tốt     | TB    | TB         |
| Kafka                | Rất cao | Rất cao   | Rất tốt | Cao   | Cao        |
+----------------------+---------+-----------+----------+-------+------------+

KẾT LUẬN

- < 100.000 user: @Async đủ dùng.
- 100.000 - 1 triệu user: RabbitMQ phù hợp.
- > 1 triệu user hoặc Event Streaming lớn: Kafka tối ưu nhất.

WHAT-IF SCENARIO

1. Mail Server Down
   -> Message được giữ trong Queue.
   -> Consumer retry sau 5 phút.
   -> Sau N lần thất bại chuyển vào DLQ.

2. RabbitMQ Quá Tải
   -> Tăng số Consumer.
   -> Scale ngang nhiều Node.
   -> Bật Prefetch và Rate Limiting.

3. 1 Triệu Request Đồng Thời
   -> API chỉ ghi Message vào Queue.
   -> Trả HTTP 202 Accepted.
   -> Consumer xử lý nền.

KIẾN TRÚC ĐỀ XUẤT

Client
   ↓
Notification API
   ↓
RabbitMQ / Kafka
   ↓
Email Worker
   ↓
SMTP Server
```

### Mã nguồn Spring Boot minh họa

```java id="jx4r9m"
@Service
@RequiredArgsConstructor
public class NotificationService {

    private final RabbitTemplate rabbitTemplate;

    public void sendPromotion(NotificationDto dto) {
        rabbitTemplate.convertAndSend(
                "promotion.exchange",
                "promotion.email",
                dto
        );
    }
}

@Component
public class EmailConsumer {

    @RabbitListener(queues = "promotion.email.queue")
    public void process(NotificationDto dto) {

        System.out.println(
                "Sending email to: "
                        + dto.getEmail());

        // Call SMTP Service
    }
}
```

## Kết luận

Prompt mới áp dụng đồng thời:

* Multiple Options (3 kiến trúc khác nhau)
* Trade-offs (bảng so sánh ưu nhược điểm)
* What-if Scenario (phân tích tải lớn và sự cố)

=> Giúp AI đánh giá kiến trúc toàn diện trước khi sinh mã nguồn thay vì mặc định dùng @Async.
