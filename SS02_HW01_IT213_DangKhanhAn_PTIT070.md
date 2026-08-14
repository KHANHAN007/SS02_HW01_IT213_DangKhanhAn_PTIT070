## Đáp án tối ưu: Phương án B

Phương án B tách cấu hình theo từng môi trường bằng **Spring Profiles**:

* `application-local.properties`: cấu hình Ollama và Qwen chạy local.
* `application-cloud.properties`: cấu hình OpenRouter và Gemini chạy cloud.
* `application.properties`: chọn profile mặc định bằng `spring.profiles.active`.

Khi chạy local:

```properties
spring.profiles.active=local
```

Khi chạy Staging/Production có thể đổi thành:

```properties
spring.profiles.active=cloud
```

Hoặc cấu hình bên ngoài ứng dụng:

```bash
java -jar crm.jar --spring.profiles.active=cloud
```

Spring Boot sẽ tự động nạp file tương ứng:

* `local` → `application.properties` và `application-local.properties`
* `cloud` → `application.properties` và `application-cloud.properties`

Nếu các bean `ChatModel` được cấu hình bằng `@Profile("local")` và `@Profile("cloud")`, Spring chỉ khởi tạo implementation phù hợp. Service hoặc Controller chỉ cần phụ thuộc vào interface `ChatModel`, nên không phải sửa mã Java khi đổi mô hình.

### Ưu điểm của phương án B

* Cấu hình từng môi trường được đóng gói riêng.
* Tránh nạp đồng thời cấu hình Ollama và OpenRouter.
* Giảm nguy cơ có nhiều bean `ChatModel` gây xung đột.
* Dễ đọc, kiểm thử, bảo trì và mở rộng thêm profile.
* API key được lấy từ biến môi trường, không ghi trực tiếp trong mã nguồn.
* Chuyển môi trường chỉ bằng properties, biến môi trường hoặc tham số khi chạy.

## Hạn chế của phương án A

Phương án A gộp cấu hình Ollama và OpenRouter vào cùng `application.properties`.

Mặc dù đặt:

```properties
spring.profiles.active=local
```

nhưng các cấu hình cloud vẫn nằm trong file cấu hình chung nên vẫn được Spring đọc. Nếu project có cả Ollama starter và OpenAI starter, Spring AI có thể tự động cấu hình đồng thời:

* `OllamaChatModel`
* `OpenAiChatModel`

Khi một service inject:

```java
private final ChatModel chatModel;
```

Spring có thể không xác định được bean cần sử dụng và phát sinh lỗi kiểu:

```text
NoUniqueBeanDefinitionException
```

Ngoài ra, ứng dụng local vẫn có thể yêu cầu biến:

```properties
${OPENROUTER_API_KEY}
```

Nếu biến chưa được thiết lập, quá trình khởi động có thể thất bại dù người dùng chỉ muốn chạy Ollama.

Phương án này cũng khó bảo trì vì:

* Cấu hình nhiều môi trường bị trộn lẫn.
* Dễ chọn nhầm model hoặc base URL.
* Khó quản lý bí mật theo môi trường.
* Khi thêm môi trường mới, file chung ngày càng phức tạp.

## Hạn chế của phương án C

Phương án C không thực sự sử dụng Spring Profiles. Thuộc tính:

```properties
spring.ai.active-model-type=ollama
```

không phải thuộc tính chuẩn để Spring AI tự động chọn `ChatModel`.

Các key sau cũng không đúng với cấu hình chuẩn được nêu trong bài:

```properties
spring.ai.ollama.url
spring.ai.openai.url
```

Key phù hợp phải là:

```properties
spring.ai.ollama.base-url
spring.ai.openai.base-url
```

Ngoài ra, phương án này còn thiếu:

* Tên model Qwen và Gemini.
* `OPENROUTER_API_KEY`.
* Cấu hình tách riêng cho local và cloud.
* Cơ chế tạo/chọn bean theo môi trường.

Muốn `spring.ai.active-model-type` hoạt động, lập trình viên phải tự viết Java để đọc thuộc tính và tạo bean có điều kiện, ví dụ dùng `@ConditionalOnProperty`. Điều đó không đáp ứng đầy đủ yêu cầu chuyển đổi bằng cấu hình có sẵn mà không sửa hoặc bổ sung mã Java.

## Kết luận

**Phương án B là tối ưu nhất** vì sử dụng đúng cơ chế Spring Profiles, tách biệt rõ cấu hình local và cloud, hạn chế xung đột bean, bảo vệ API key tốt hơn và dễ bảo trì. Phương án A trộn cấu hình nên có nguy cơ cùng lúc tạo nhiều `ChatModel`; phương án C dùng key không chuẩn và cần thêm mã Java tùy chỉnh mới có thể hoạt động.
