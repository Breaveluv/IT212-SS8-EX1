# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên (Edge Cases) khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ dưới dạng JSON thô, các trường hợp lỗi dữ liệu rất phổ biến. Dưới đây là các kịch bản cần xử lý:

*   **JSON không hợp lệ (Malformed JSON):** Chuỗi đầu vào không đúng định dạng JSON (thiếu ngoặc, dư dấu phẩy, v.v.), làm hỏng quá trình parse toàn bộ danh sách.
*   **Trường dữ liệu bị thiếu (Missing Fields):** Các bản ghi thiếu `id`, `amount`, `status` hoặc `transactionDate`.
*   **ID không hợp lệ:** `id` bị rỗng (`""`), chỉ chứa khoảng trắng hoặc là `null`.
*   **Số tiền (Amount) không hợp lệ:**
    *   Không phải định dạng số (ví dụ: `"abc"`, `"100.50$"`).
    *   Giá trị âm hoặc bằng 0 (yêu cầu nghiệp vụ `amount > 0`).
*   **Trạng thái (Status) không hợp lệ:** Giá trị khác `"SUCCESS"` hoặc `"FAILED"` (ví dụ: `"PENDING"`, `"ERROR"`, hoặc sai chính tả). Cần xử lý không phân biệt hoa thường.
*   **Định dạng ngày tháng sai (Invalid Date Format):** `transactionDate` không tuân thủ ISO 8601 (ví dụ: `"2023/10/26"`, `"32-12-2023"`, hoặc chuỗi văn bản bất kỳ).
*   **Dữ liệu rác:** Các đối tượng JSON chứa thêm các trường không xác định không nên làm sập ứng dụng.

---

## 2. Thiết kế Prompt tối ưu

**Nội dung Prompt:**

> Bạn là một Senior Java Developer chuyên về Spring Boot và xử lý dữ liệu. Nhiệm vụ của bạn là tạo ra một lớp `TransactionParser` và một `TransactionDTO` record để phân tích và chuẩn hóa dữ liệu giao dịch từ một chuỗi JSON thô.
>
> **Mục tiêu:**
> Phân tích một chuỗi JSON thô chứa danh sách các giao dịch, xử lý các trường hợp lỗi và trả về một danh sách các đối tượng `TransactionDTO` đã được chuẩn hóa.
>
> **Đầu vào (Input):**
> Một chuỗi `String` đại diện cho một mảng JSON thô. Mỗi đối tượng có các trường: `id` (String), `amount` (String/Number), `status` (String), `transactionDate` (String).
>
> **Đầu ra (Output):**
> Trả về `List<TransactionDTO>`. `TransactionDTO` là Java record (Java 17) gồm: `id` (String), `amount` (BigDecimal), `status` (String), `localDateTime` (LocalDateTime).
>
> **Ràng buộc kỹ thuật:**
> 1. Sử dụng Jackson `ObjectMapper` của Spring Boot.
> 2. **Kiểm duyệt dữ liệu biên:**
>    - `id`: Không được rỗng/null.
>    - `amount`: Phải là số > 0.
>    - `status`: Chỉ nhận "SUCCESS" hoặc "FAILED" (case-insensitive).
>    - `transactionDate`: Phải đúng định dạng ISO 8601 (LocalDateTime).
> 3. **Xử lý lỗi:** Nếu một dòng lỗi, bỏ qua dòng đó, ghi log lỗi (sử dụng `java.util.logging.Logger` hoặc `slf4j`) và tiếp tục xử lý các dòng khác. Không để exception làm sập toàn bộ tiến trình.
> 4. Sử dụng Java 17.
>
> **Yêu cầu Dry-run CoT:**
> Hãy trình bày luồng suy luận từng bước (Chain of Thought) và phác thảo thuật toán (Algorithm Sketch) trước khi xuất mã nguồn.

---

## 3. Minh chứng chạy thực tế (AI Response Log)

### Chain of Thought (CoT) & Algorithm Sketch:
1. **Khởi tạo:** Tạo `ObjectMapper` cấu hình `JavaTimeModule` để xử lý `LocalDateTime`. Cấu hình `FAIL_ON_UNKNOWN_PROPERTIES = false` để tăng độ bền vững.
2. **Parse tổng thể:** Sử dụng `readValue` với `TypeReference<List<Map<String, Object>>>` để đọc JSON vào một danh sách Map tạm thời. Điều này giúp cô lập lỗi của từng bản ghi.
3. **Lặp và Kiểm duyệt:**
   - Duyệt từng Map trong danh sách.
   - Dùng khối `try-catch` bên trong vòng lặp để bảo vệ tiến trình.
   - Trích xuất dữ liệu: Ép kiểu hoặc chuyển đổi an toàn sang `String`.
   - Kiểm tra logic: `if (id == null || id.isBlank()) continue;`, tương tự với `amount <= 0` và `status`.
   - Chuyển đổi ngày: Dùng `LocalDateTime.parse` với `ISO_LOCAL_DATE_TIME`.
4. **Kết quả:** Thêm các bản ghi hợp lệ vào danh sách trả về. Ghi log các bản ghi bị loại bỏ kèm lý do cụ thể.

### Mã nguồn Java:

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Record đại diện cho dữ liệu giao dịch đã chuẩn hóa
 */
record TransactionDTO(String id, BigDecimal amount, String status, LocalDateTime localDateTime) {}

/**
 * Lớp Parser xử lý chuỗi JSON thô từ hệ thống cũ
 */
public class TransactionParser {
    private static final Logger LOGGER = Logger.getLogger(TransactionParser.class.getName());
    private final ObjectMapper objectMapper;

    public TransactionParser() {
        this.objectMapper = new ObjectMapper();
        this.objectMapper.registerModule(new JavaTimeModule());
        this.objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();
        
        try {
            List<Map<String, Object>> rawList = objectMapper.readValue(rawJson, new TypeReference<>() {});
            
            for (Map<String, Object> map : rawList) {
                try {
                    String id = (String) map.get("id");
                    if (id == null || id.trim().isEmpty()) {
                        LOGGER.warning("Bỏ qua giao dịch: ID bị trống.");
                        continue;
                    }

                    Object amountRaw = map.get("amount");
                    BigDecimal amount;
                    try {
                        amount = new BigDecimal(String.valueOf(amountRaw));
                        if (amount.compareTo(BigDecimal.ZERO) <= 0) throw new NumberFormatException();
                    } catch (Exception e) {
                        LOGGER.warning("Bỏ qua giao dịch " + id + ": Số tiền không hợp lệ (" + amountRaw + ").");
                        continue;
                    }

                    String status = String.valueOf(map.get("status")).toUpperCase();
                    if (!status.equals("SUCCESS") && !status.equals("FAILED")) {
                        LOGGER.warning("Bỏ qua giao dịch " + id + ": Trạng thái không hợp lệ (" + status + ").");
                        continue;
                    }

                    String dateStr = (String) map.get("transactionDate");
                    LocalDateTime date;
                    try {
                        date = LocalDateTime.parse(dateStr, DateTimeFormatter.ISO_LOCAL_DATE_TIME);
                    } catch (Exception e) {
                        LOGGER.warning("Bỏ qua giao dịch " + id + ": Ngày tháng sai định dạng (" + dateStr + ").");
                        continue;
                    }

                    result.add(new TransactionDTO(id.trim(), amount, status, date));
                    
                } catch (Exception e) {
                    LOGGER.log(Level.SEVERE, "Lỗi không xác định khi xử lý một dòng giao dịch", e);
                }
            }
        } catch (JsonProcessingException e) {
            LOGGER.log(Level.SEVERE, "Lỗi định dạng JSON tổng thể", e);
        }

        return result;
    }
}
```