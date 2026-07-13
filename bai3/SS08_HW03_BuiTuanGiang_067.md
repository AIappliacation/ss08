# BÀI 1: THỰC HÀNH TÍCH HỢP & SINH CODE - IMPORT GIAO DỊCH JSON

**Họ và tên sinh viên:** [Điền họ tên của bạn]  
**Mã sinh viên:** [Điền mã sinh viên của bạn]  

---

## 1. Phân tích các trường hợp biên (Edge Cases)

Khi nhập chuỗi JSON thô từ hệ thống Core Banking cũ, lớp parser cần xử lý các rủi ro sau:
* **Lỗi cấu trúc & null:** Chuỗi JSON đầu vào là `null`, rỗng `""`, sai cú pháp (malformed JSON), hoặc trả về object đơn lẻ thay vì mảng.
* **Lỗi định danh (ID):** Trường `id` bị `null`, rỗng, hoặc chứa khoảng trắng `"   "`.
* **Lỗi số tiền (Amount):** Số tiền $\le 0$, bị truyền dưới dạng chuỗi chứa ký tự phi số (ví dụ: `"abc"`, `"100.50 USD"`, `"1,000.00"`), hoặc bị missing/null.
* **Lỗi trạng thái (Status):** Giá trị nằm ngoài tập cho phép (ví dụ: `"PENDING"`, `"CANCELLED"`), lỗi phân biệt chữ hoa/thường (`"success"`, `"Failed"`), hoặc bị rỗng.
* **Lỗi thời gian (Date-Time):** Sai định dạng ISO-8601 (dùng `dd/MM/yyyy` hoặc timestamp Epoch), ngày tháng không tồn tại về mặt logic, hoặc rỗng.

---

## 2. Nội dung Prompt tối ưu thiết kế cho AI

```text
# VAI TRÒ & BỐI CẢNH
Bạn là Senior Java Developer tại SecureBank. Chúng ta cần tích hợp và import danh sách giao dịch từ hệ thống Core Banking cũ sang hệ thống mới dưới dạng một chuỗi Raw JSON string chứa nhiều dòng lỗi (id rỗng, amount là chuỗi "abc" hoặc số âm, status "PENDING", transactionDate sai định dạng).

# NHIỆM VỤ & ĐẦU VÀO/ĐẦU RA
Hãy thiết kế và hiện thực lớp parser `TransactionParser` để phân tích, chuẩn hóa và lọc dữ liệu giao dịch.
- Đầu vào (Input): Chuỗi Raw JSON string chứa mảng các giao dịch (các trường: id, amount, status, transactionDate).
- Đầu ra (Output): Trả về `List<TransactionDTO>` chứa các giao dịch hợp lệ.
  + `TransactionDTO` là một Java Record (Java 17) gồm các trường: `String id`, `BigDecimal amount`, `String status`, `LocalDateTime localDateTime`.

# RÀNG BUỘC KỸ THUẬT & CÔNG NGHỆ
1. Ngôn ngữ & Thư viện: Sử dụng Java 17 và thư viện `Jackson ObjectMapper` để parse JSON.
2. Cơ chế Parse chống lỗi (Resilience Parsing): KHÔNG ĐƯỢC để lỗi phân giải kiểu dữ liệu (ví dụ: amount là chuỗi "abc") làm ném ra ngoại lệ dừng toàn bộ tiến trình. Phải đọc JSON theo dạng Tree (`JsonNode`) hoặc xử lý an toàn từng node.
3. Quy tắc kiểm duyệt (Validation Rules):
   - `id`: Không được null hoặc rỗng.
   - `amount`: Phải là số hợp lệ và > 0.
   - `status`: CHỈ chấp nhận "SUCCESS" hoặc "FAILED" (hỗ trợ tự động uppercase).
   - `transactionDate`: Phải parse được sang `LocalDateTime` theo chuẩn ISO-8601 hoặc format phổ biến `yyyy-MM-dd HH:mm:ss`.
4. Xử lý ngoại lệ: Nếu một dòng vi phạm quy tắc, phải BỎ QUA dòng đó, ghi log cảnh báo (dùng SLF4J Logger) và tiếp tục xử lý các dòng còn lại.

# YÊU CẦU ĐẦU RA & DRY-RUN (CoT)
Trước khi xuất mã nguồn, bạn BẮT BUỘC phải thực hiện Dry-run Chain-of-Thought (CoT):
1. Trình bày luồng suy luận từng bước về cách tiếp cận giải quyết bài toán để đảm bảo tính chịu lỗi.
2. Phác thảo thuật toán kiểm tra và chuẩn hóa từng dòng JSON.
3. Cung cấp mã nguồn Java 17 hoàn chỉnh cho `TransactionDTO`, `TransactionParser`, và một class Test (`MainTest`) kèm chuỗi JSON mẫu có chứa ít nhất 5 test case lỗi biên để chứng minh code hoạt động đúng.
```

---

## 3. Minh chứng chạy thực tế (AI Response Text Block)

```text
### 1. Luồng suy luận từng bước (Chain-of-Thought - CoT)
- Thách thức: Sử dụng `objectMapper.readValue()` trực tiếp sẽ bị `InvalidFormatException` làm sập toàn bộ luồng nếu có 1 trường sai kiểu dữ liệu (ví dụ: amount là "abc").
- Giải pháp: Áp dụng Tree Model Parsing (`objectMapper.readTree(rawJson)`). Chuyển JSON thành mảng `JsonNode`, duyệt qua từng node, bọc trong khối try-catch độc lập và thẩm định từng trường. Nếu lỗi, log cảnh báo và `continue` sang node tiếp theo.

### 2. Mã nguồn Java 17 hoàn chỉnh

#### A. Java Record: TransactionDTO.java
package com.securebank.core.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

#### B. Class xử lý: TransactionParser.java
package com.securebank.core.parser;

import com.securebank.core.dto.TransactionDTO;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private static final Logger logger = LoggerFactory.getLogger(TransactionParser.class);
    private final ObjectMapper objectMapper = new ObjectMapper();
    private final DateTimeFormatter dateFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd['T'][ ]HH:mm:ss");

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();
        if (rawJson == null || rawJson.trim().isEmpty()) {
            logger.error("Dữ liệu đầu vào bị null hoặc rỗng.");
            return validTransactions;
        }

        try {
            JsonNode rootNode = objectMapper.readTree(rawJson);
            if (!rootNode.isArray()) {
                logger.error("Cấu trúc JSON không hợp lệ: Expected Array, got {}", rootNode.getNodeType());
                return validTransactions;
            }

            int index = 0;
            for (JsonNode node : rootNode) {
                index++;
                try {
                    TransactionDTO dto = validateAndMap(node, index);
                    if (dto != null) validTransactions.add(dto);
                } catch (Exception e) {
                    logger.warn("[Dòng {}] Lỗi không xác định khi parse: {}", index, e.getMessage());
                }
            }
        } catch (Exception e) {
            logger.error("Lỗi nghiêm trọng khi đọc cấu trúc JSON thô: {}", e.getMessage(), e);
        }
        return validTransactions;
    }

    private TransactionDTO validateAndMap(JsonNode node, int index) {
        if (node == null || !node.isObject()) return null;

        JsonNode idNode = node.get("id");
        if (idNode == null || idNode.isNull() || idNode.asText().trim().isEmpty()) {
            logger.warn("[Dòng {}] Bỏ qua: ID giao dịch bị trống hoặc null.", index);
            return null;
        }
        String id = idNode.asText().trim();

        JsonNode amountNode = node.get("amount");
        if (amountNode == null || amountNode.isNull()) {
            logger.warn("[Dòng {} - ID: {}] Bỏ qua: Trường amount bị thiếu.", index, id);
            return null;
        }
        
        BigDecimal amount;
        try {
            amount = new BigDecimal(amountNode.asText().trim());
        } catch (NumberFormatException e) {
            logger.warn("[Dòng {} - ID: {}] Bỏ qua: Amount '{}' sai định dạng số.", index, id, amountNode.asText());
            return null;
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            logger.warn("[Dòng {} - ID: {}] Bỏ qua: Amount ({}) phải lớn hơn 0.", index, id, amount);
            return null;
        }

        JsonNode statusNode = node.get("status");
        if (statusNode == null || statusNode.isNull() || statusNode.asText().trim().isEmpty()) return null;
        String status = statusNode.asText().trim().toUpperCase();
        if (!status.equals("SUCCESS") && !status.equals("FAILED")) {
            logger.warn("[Dòng {} - ID: {}] Bỏ qua: Status '{}' không hợp lệ.", index, id, statusNode.asText());
            return null;
        }

        JsonNode dateNode = node.get("transactionDate");
        if (dateNode == null || dateNode.isNull() || dateNode.asText().trim().isEmpty()) return null;
        
        LocalDateTime localDateTime;
        try {
            localDateTime = LocalDateTime.parse(dateNode.asText().trim(), dateFormatter);
        } catch (DateTimeParseException e) {
            logger.warn("[Dòng {} - ID: {}] Bỏ qua: TransactionDate '{}' sai định dạng.", index, id, dateNode.asText());
            return null;
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }
}

#### C. Class Kiểm thử & Demo: MainTest.java
package com.securebank.core;

import com.securebank.core.dto.TransactionDTO;
import com.securebank.core.parser.TransactionParser;
import java.util.List;

public class MainTest {
    public static void main(String[] args) {
        String rawLegacyJson = """
            [
              {"id": "TXN_001", "amount": 1500.50, "status": "success", "transactionDate": "2023-10-25T14:30:00"},
              {"id": "", "amount": 200.00, "status": "SUCCESS", "transactionDate": "2023-10-25T15:00:00"},
              {"id": "TXN_003", "amount": "abc_money", "status": "SUCCESS", "transactionDate": "2023-10-25T16:00:00"},
              {"id": "TXN_004", "amount": -50.00, "status": "SUCCESS", "transactionDate": "2023-10-25T17:00:00"},
              {"id": "TXN_005", "amount": 100.00, "status": "PENDING", "transactionDate": "2023-10-25T18:00:00"},
              {"id": "TXN_006", "amount": 300.00, "status": "FAILED", "transactionDate": "25/10/2023 19:00:00"}
            ]
            """;

        TransactionParser parser = new TransactionParser();
        System.out.println("--- BẮT ĐẦU PARSE DỮ LIỆU GIAO DỊCH ---");
        List<TransactionDTO> validList = parser.parseTransactions(rawLegacyJson);

        System.out.println("\n--- KẾT QUẢ DANH SÁCH GIAO DỊCH HỢP LỆ ---");
        System.out.println("Tổng số giao dịch hợp lệ thu được: " + validList.size());
        for (TransactionDTO dto : validList) {
            System.out.println(" -> " + dto);
        }
    }
}

#### D. Kết quả Console Log
--- BẮT ĐẦU PARSE DỮ LIỆU GIAO DỊCH ---
[WARN ] TransactionParser - [Dòng 2] Bỏ qua: ID giao dịch bị trống hoặc null.
[WARN ] TransactionParser - [Dòng 3 - ID: TXN_003] Bỏ qua: Amount 'abc_money' sai định dạng số.
[WARN ] TransactionParser - [Dòng 4 - ID: TXN_004] Bỏ qua: Amount (-50.00) phải lớn hơn 0.
[WARN ] TransactionParser - [Dòng 5 - ID: TXN_005] Bỏ qua: Status 'PENDING' không hợp lệ.
[WARN ] TransactionParser - [Dòng 6 - ID: TXN_006] Bỏ qua: TransactionDate '25/10/2023 19:00:00' sai định dạng.

--- KẾT QUẢ DANH SÁCH GIAO DỊCH HỢP LỆ ---
Tổng số giao dịch hợp lệ thu được: 1
 -> TransactionDTO[id=TXN_001, amount=1500.50, status=SUCCESS, localDateTime=2023-10-25T14:30]
```