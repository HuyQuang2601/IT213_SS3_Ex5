# Bài 5: Dò lỗi & Đóng gói — Cơ chế tự sửa lỗi (Error Feedback Loop)

## 1. Mã nguồn Java `SelfHealingExtractionService`

Dưới đây là lớp Service hoàn chỉnh triển khai cơ chế tự sửa lỗi (Self-Healing / Error Feedback Loop) khi parse JSON với `BeanOutputConverter`.

```java
package com.rlogistics.etl.service;

import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

@Service
public class SelfHealingExtractionService {

    private final ChatModel chatModel;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    // Ví dụ Java Record đích
    public record CandidateExtraction(String fullName, String email, int yearsExperience) {}

    /**
     * Thực hiện trích xuất dữ liệu có cơ chế tự sửa lỗi (Retry & Error Feedback).
     * 
     * @param rawText    Văn bản thô cần trích xuất.
     * @param maxRetries Số lần thử lại tối đa khi xảy ra lỗi parse JSON.
     * @return Đối tượng CandidateExtraction (hoặc fallback object nếu quá số lần thử).
     */
    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        BeanOutputConverter<CandidateExtraction> converter = new BeanOutputConverter<>(CandidateExtraction.class);
        String formatInstructions = converter.getFormatInstructions();

        // Xây dựng cơ bản ban đầu
        String basePrompt = "Trích xuất thông tin từ văn bản sau thành JSON thuần túy:
" 
                + rawText + "
" + formatInstructions;

        String currentPrompt = basePrompt;
        int attempt = 0;

        while (attempt <= maxRetries) {
            try {
                // Gọi mô hình AI
                String aiResponse = chatModel.call(new Prompt(currentPrompt)).getResult().getOutput().getContent();
                
                // Thử parse JSON thành Java Record
                return converter.convert(aiResponse);

            } catch (Exception e) {
                attempt++;
                if (attempt > maxRetries) {
                    // Vượt quá số lần thử lại, trả về Fallback Object mặc định
                    return new CandidateExtraction("Unknown", "unknown@example.com", 0);
                }

                // Cộng dồn lỗi chi tiết của Jackson vào prompt để AI tự sửa (Feedback Loop)
                currentPrompt = basePrompt + 
                    "

[CẢNH BÁO LỖI TỪ LẦN TRƯỚC]: Phản hồi trước của bạn gây ra lỗi cú pháp JSON: " + 
                    e.getMessage() + 
                    "
Hãy sửa lại và ĐẢM BẢO chỉ trả về một đối tượng JSON hợp lệ đúng chuẩn schema!";
            }
        }

        // Fallback an toàn cuối cùng
        return new CandidateExtraction("Unknown", "unknown@example.com", 0);
    }
}
```

---

## 2. Phân tích Trade-off: Cơ chế Self-Healing

Cơ chế tự sửa lỗi qua vòng lặp phản hồi giúp hệ thống tăng độ vững chãi (Resilience), tuy nhiên nó đánh đổi giữa các yếu tố kỹ thuật sau:

### Ưu điểm & Độ tin cậy (Reliability)
* **Tăng tỷ lệ thành công (Success Rate):** Thay vì làm crash ứng dụng ngay từ lần lỗi đầu tiên (do hallucination của model nhỏ), hệ thống trao cho AI cơ hội "tự kiểm điểm" dựa trên thông báo lỗi chi tiết (`e.getMessage()`). Điều này giúp giải quyết thành công các lỗi cú pháp nhỏ (như thiếu dấu ngoặc nhọn, sai kiểu dữ liệu).
* **Trải nghiệm mượt mà:** Khách hàng hoặc hệ thống gọi ngầm không bị trả về mã lỗi HTTP 500 gián đoạn.

### Nhược điểm: Latency (Độ trễ phản hồi)
* **Tăng thời gian xử lý:** Mỗi lần retry đồng nghĩa với việc hệ thống phải thực hiện một vòng đời gọi mạng (Network Round-trip) mới tới LLM. Nếu phải retry 2-3 lần, thời gian phản hồi (Latency) có thể bị đội lên gấp 3–4 lần (từ 2s lên tới 6–8s), không phù hợp với các tác vụ yêu cầu thời gian thực (Real-time UI).

### Nhược điểm: Chi phí Token (Token Cost)
* **Phí chồng phí:** Trong các vòng lặp retry tiếp theo, `currentPrompt` bị phình to ra do phải gánh thêm nội dung lỗi dài dòng từ hệ thống trả về. Việc gửi lại prompt cũ + thông điệp lỗi làm tăng số lượng Input Tokens tiêu thụ cho mỗi lần gọi lại, dẫn đến chi phí vận hành API tăng lên (đặc biệt khi dùng các model cloud tính phí theo token).