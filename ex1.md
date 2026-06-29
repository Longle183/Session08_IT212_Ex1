# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống cũ

Khi nhập dữ liệu từ hệ thống Core Banking cũ, dữ liệu thường không đồng nhất và có thể chứa nhiều lỗi. Một số trường hợp biên cần kiểm tra gồm:

* **ID giao dịch bị thiếu hoặc rỗng** (`id = null` hoặc `""`): Không thể định danh giao dịch nên cần bỏ qua bản ghi.
* **Số tiền (`amount`) không hợp lệ**: Có thể là số âm, bằng 0 hoặc chứa chuỗi ký tự như `"abc"`. Chỉ chấp nhận giá trị số lớn hơn 0.
* **Trạng thái (`status`) không hợp lệ**: Chỉ cho phép hai giá trị `"SUCCESS"` hoặc `"FAILED"`. Các giá trị khác phải bị loại bỏ.
* **Ngày giao dịch (`transactionDate`) sai định dạng**: Ví dụ `"2025/13/45"` hoặc `"abc"`, cần bắt ngoại lệ khi chuyển sang `LocalDateTime`.
* **JSON sai cấu trúc**: Thiếu dấu ngoặc, thiếu dấu phẩy hoặc thiếu trường dữ liệu có thể gây lỗi parse toàn bộ.
* **Dữ liệu null hoặc chuỗi JSON rỗng**: Cần kiểm tra ngay từ đầu để tránh phát sinh ngoại lệ.
* **Yêu cầu hệ thống**: Khi gặp bản ghi lỗi chỉ ghi log và bỏ qua, không được làm dừng toàn bộ quá trình import.

---

# 2. Prompt tối ưu

```text
Bạn hãy đóng vai trò là một Senior Java Developer có nhiều kinh nghiệm xử lý dữ liệu từ hệ thống Core Banking.

Nhiệm vụ của bạn là viết class TransactionParser bằng Java 17.

[Input]
Đầu vào là một chuỗi JSON thô (Raw JSON String) chứa danh sách giao dịch.
Mỗi giao dịch gồm các trường:
- id
- amount
- status
- transactionDate

Trong dữ liệu có thể tồn tại nhiều lỗi như:
- id null hoặc rỗng
- amount là chuỗi hoặc <= 0
- status khác SUCCESS hoặc FAILED
- transactionDate sai định dạng
- JSON có thể chứa bản ghi lỗi.

[Output]
Trả về List<TransactionDTO>, trong đó TransactionDTO là Java record gồm:
- String id
- BigDecimal amount
- String status
- LocalDateTime transactionDate

[Processing & Constraints]
- Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
- Kiểm tra dữ liệu biên:
  + id không được null hoặc rỗng.
  + amount phải lớn hơn 0.
  + status chỉ nhận SUCCESS hoặc FAILED.
  + transactionDate phải parse được sang LocalDateTime.
- Nếu một bản ghi không hợp lệ:
  + ghi log lỗi bằng SLF4J.
  + bỏ qua bản ghi đó.
  + tiếp tục xử lý các bản ghi còn lại.
- Không được làm sập toàn bộ tiến trình khi gặp dữ liệu lỗi.
- Áp dụng Java 17 và Clean Code.

[Dry-run]
Trước khi viết code:
1. Phác thảo thuật toán (Pseudo Code).
2. Giải thích từng bước xử lý dữ liệu.
3. Sau đó mới sinh mã nguồn Java hoàn chỉnh gồm:
   - TransactionDTO record.
   - TransactionParser.
```

---

# 3. Minh chứng chạy thực tế

## Prompt gửi AI

```text
(Bao gồm toàn bộ Prompt ở phần 2)
```

---

## Phản hồi của AI

### Bước 1. Phác thảo thuật toán

```text
Thuật toán:

1. Kiểm tra chuỗi JSON có null hoặc rỗng không.
2. Dùng ObjectMapper đọc thành JsonNode.
3. Duyệt từng phần tử trong mảng JSON.
4. Với mỗi giao dịch:
   - Đọc id.
   - Đọc amount.
   - Đọc status.
   - Đọc transactionDate.
5. Kiểm tra:
   - id không rỗng.
   - amount > 0.
   - status thuộc SUCCESS hoặc FAILED.
   - transactionDate parse thành công.
6. Nếu hợp lệ:
   - Tạo TransactionDTO.
   - Thêm vào List.
7. Nếu không hợp lệ:
   - Ghi log lỗi.
   - Bỏ qua bản ghi.
8. Trả về List<TransactionDTO>.
```

---

### Bước 2. Mã nguồn Java

#### TransactionDTO.java

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime transactionDate
) {
}
```

---

#### TransactionParser.java

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String json) {

        List<TransactionDTO> transactions = new ArrayList<>();

        if (json == null || json.isBlank()) {
            return transactions;
        }

        try {

            JsonNode root = objectMapper.readTree(json);

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        log.error("Invalid transaction id");
                        continue;
                    }

                    BigDecimal amount = new BigDecimal(
                            node.path("amount").asText()
                    );

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        log.error("Invalid amount: {}", amount);
                        continue;
                    }

                    String status = node.path("status").asText();

                    if (!status.equals("SUCCESS")
                            && !status.equals("FAILED")) {

                        log.error("Invalid status: {}", status);
                        continue;
                    }

                    LocalDateTime date =
                            LocalDateTime.parse(
                                    node.path("transactionDate").asText()
                            );

                    transactions.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    date
                            )
                    );

                } catch (Exception ex) {

                    log.error(
                            "Skip invalid record: {}",
                            ex.getMessage()
                    );
                }
            }

        } catch (Exception ex) {

            log.error(
                    "Cannot parse JSON: {}",
                    ex.getMessage()
            );
        }

        return transactions;
    }
}
```

---

## Kết quả

* Sử dụng **Jackson ObjectMapper** để parse JSON.
* Trả về `List<TransactionDTO>`.
* Kiểm tra đầy đủ các điều kiện biên.
* Ghi log lỗi bằng **SLF4J**.
* Bỏ qua các bản ghi lỗi nhưng vẫn tiếp tục xử lý các bản ghi hợp lệ.
* Tuân thủ Java 17 và nguyên tắc Clean Code.
