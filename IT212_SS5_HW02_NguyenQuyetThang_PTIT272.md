
// Prompt sau khi tối ưu

```text
Bạn là một Senior Java Backend Architect có kinh nghiệm thiết kế hệ thống chịu tải cao bằng Spring Boot.

Bối cảnh:
Tôi đang xây dựng Notification Service gửi thông báo qua Email và SMS cho khoảng 1 triệu người dùng khi có sự kiện khuyến mãi. Nếu gửi đồng bộ ngay trong request API, hệ thống có nguy cơ timeout và nghẽn tài nguyên.

Mục tiêu:
Hãy tư vấn kiến trúc xử lý gửi thông báo bất đồng bộ phù hợp cho hệ thống Spring Boot.

Yêu cầu:
1. Đề xuất ít nhất 3 phương án kiến trúc khác nhau.
   Ví dụ:
   - Spring @Async
   - Message Queue như RabbitMQ/Kafka
   - Batch Processing hoặc Worker Service riêng

2. Lập bảng so sánh trade-offs cho từng phương án theo các tiêu chí:
   - Ưu điểm
   - Nhược điểm
   - Độ phức tạp triển khai
   - Khả năng mở rộng
   - Khả năng chịu lỗi
   - Mức độ phù hợp với 1 triệu người dùng

3. Phân tích What-if Scenario:
   - Nếu 1 triệu thông báo được gửi cùng lúc thì điều gì xảy ra?
   - Nếu Email/SMS provider bị chậm hoặc lỗi thì hệ thống nên xử lý thế nào?
   - Nếu cần retry, rate limit và dead-letter queue thì phương án nào phù hợp nhất?

4. Không viết code ngay ở phần đầu.
5. Sau khi phân tích, hãy đề xuất phương án tối ưu nhất cho hệ thống thực tế.
6. Nếu cần minh họa code, chỉ viết một đoạn Spring Boot ngắn cho phương án được chọn.

Định dạng đầu ra:
- Bảng so sánh kiến trúc.
- Phân tích What-if Scenario.
- Kết luận lựa chọn phương án.
- Code minh họa ngắn nếu cần.
```

// Phản hồi từ AI

```text
BẢNG SO SÁNH CÁC PHƯƠNG ÁN GỬI THÔNG BÁO BẤT ĐỒNG BỘ

| Phương án | Ưu điểm | Nhược điểm | Độ phức tạp | Khả năng mở rộng | Khả năng chịu lỗi | Phù hợp 1 triệu user |
|---|---|---|---|---|---|---|
| Spring @Async | Dễ triển khai, phù hợp hệ thống nhỏ, ít thay đổi kiến trúc | Phụ thuộc tài nguyên JVM hiện tại, khó kiểm soát retry, dễ quá tải thread pool | Thấp | Thấp - Trung bình | Thấp | Không phù hợp nếu tải rất lớn |
| RabbitMQ / Kafka | Tách request API khỏi xử lý gửi thông báo, có queue đệm, dễ scale worker | Cần thêm hạ tầng message broker, cần quản lý retry và monitoring | Trung bình - Cao | Cao | Cao | Phù hợp |
| Batch Processing / Worker Service | Có thể chia nhỏ dữ liệu, kiểm soát tốc độ gửi, phù hợp job khuyến mãi lớn | Không realtime hoàn toàn, cần scheduler và cơ chế tracking trạng thái | Trung bình | Trung bình - Cao | Trung bình - Cao | Phù hợp nếu không cần gửi tức thì |
| Kết hợp Queue + Worker + Rate Limit | Chịu tải tốt, dễ retry, dễ scale ngang, tránh làm sập provider | Phức tạp hơn, cần thiết kế DLQ, log, monitoring | Cao | Rất cao | Rất cao | Phù hợp nhất |

PHÂN TÍCH WHAT-IF SCENARIO

1. Nếu 1 triệu thông báo được gửi cùng lúc

- Nếu dùng gửi đồng bộ: API dễ timeout, thread bị chiếm lâu, server nhanh chóng quá tải.
- Nếu dùng Spring @Async đơn giản: request có thể trả về nhanh hơn, nhưng thread pool vẫn có thể bị nghẽn khi số lượng task quá lớn.
- Nếu dùng Message Queue: API chỉ đẩy message vào queue, worker xử lý dần. Hệ thống ổn định hơn vì queue đóng vai trò bộ đệm tải.

2. Nếu Email/SMS Provider bị chậm hoặc lỗi

- Với gửi đồng bộ: người dùng phải chờ lâu hoặc nhận lỗi trực tiếp.
- Với @Async: lỗi có thể khó theo dõi nếu không thiết kế logging và retry tốt.
- Với Queue + Worker: worker có thể retry theo số lần giới hạn. Nếu vẫn lỗi, message được đưa vào Dead Letter Queue để xử lý sau.

3. Nếu cần Retry, Rate Limit và Dead Letter Queue

- Spring @Async không phải lựa chọn tốt nhất vì retry và DLQ phải tự viết khá nhiều.
- RabbitMQ hoặc Kafka phù hợp hơn vì hỗ trợ mô hình queue, consumer group, retry topic hoặc dead-letter queue.
- Worker có thể kiểm soát tốc độ gửi để không vượt giới hạn của Email/SMS Provider.

KẾT LUẬN LỰA CHỌN

Phương án tối ưu nhất cho hệ thống gửi thông báo đến 1 triệu người dùng là sử dụng Message Queue kết hợp Worker Service và Rate Limit.

Kiến trúc đề xuất:

API tạo chiến dịch khuyến mãi
        |
        v
Notification Producer
        |
        v
Message Queue (Kafka/RabbitMQ)
        |
        v
Notification Worker
        |
        v
Email/SMS Provider

Lý do:
- API không bị timeout.
- Có thể scale worker ngang.
- Có thể retry khi gửi lỗi.
- Có thể kiểm soát tốc độ gửi để tránh vượt quota.
- Có thể dùng Dead Letter Queue để lưu message thất bại.
```

// Code minh họa ngắn cho phương án Queue + Worker

```java
@Service
public class NotificationProducer {

    private final RabbitTemplate rabbitTemplate;

    public NotificationProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void sendNotificationJob(NotificationMessage message) {
        rabbitTemplate.convertAndSend(
                "notification.exchange",
                "notification.promotion",
                message
        );
    }
}
```

```java
@Component
public class NotificationWorker {

    private final EmailService emailService;
    private final SmsService smsService;

    public NotificationWorker(
            EmailService emailService,
            SmsService smsService
    ) {
        this.emailService = emailService;
        this.smsService = smsService;
    }

    @RabbitListener(queues = "notification.queue")
    public void process(NotificationMessage message) {

        try {
            if (message.isEmailEnabled()) {
                emailService.sendEmail(
                        message.getEmail(),
                        message.getTitle(),
                        message.getContent()
                );
            }

            if (message.isSmsEnabled()) {
                smsService.sendSms(
                        message.getPhoneNumber(),
                        message.getContent()
                );
            }

        } catch (Exception e) {
            throw new RuntimeException(
                    "Failed to send notification, message will be retried",
                    e
            );
        }
    }
}
```

// Nhận xét cá nhân

Prompt thô ban đầu chỉ yêu cầu viết hàm gửi email bất đồng bộ nên AI rất dễ sinh code dùng `@Async` ngay. Cách đó có thể phù hợp với bài toán nhỏ, nhưng không đủ an toàn cho hệ thống gửi thông báo đến 1 triệu người dùng.

Prompt tối ưu đã yêu cầu AI đưa ra nhiều phương án, so sánh trade-offs và phân tích các tình huống tải cao. Nhờ vậy, kết quả không chỉ là code, mà còn có góc nhìn kiến trúc hệ thống. Với bài toán thực tế, em thấy lựa chọn Message Queue kết hợp Worker, Retry, Rate Limit và Dead Letter Queue là hợp lý nhất.