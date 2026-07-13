# BÀI 2: THỰC HÀNH GỠ LỖI TỪ STACK TRACE

**Họ và tên sinh viên:** [Điền họ tên của bạn]  
**Mã sinh viên:** [Điền mã sinh viên của bạn]  

---

## 1. Nội dung Prompt Gỡ lỗi tối ưu do bạn thiết kế

```text
# VAI TRÒ
Bạn là Senior Java Debugger & Database Specialist tại hệ thống ngân hàng SecureBank.

# BỐI CẢNH & HỆ THỐNG
Khi chạy thử nghiệm phương thức lưu giao dịch mới `saveTransaction` vào cơ sở dữ liệu quan hệ (H2 Database), hệ thống đột ngột bị sập và ném ra ngoại lệ `JdbcSQLIntegrityConstraintViolationException` trên Console. 

# DỮ LIỆU ĐẦU VÀO (INPUT)
1. Mã nguồn Java gây lỗi:
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
```

2. Dấu vết lỗi xuất hiện ở Console (Stack Trace):
```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
```

# NHIỆM VỤ & RÀNG BUỘC KỸ THUẬT
1. **Giải nghĩa Stack Trace & Root Cause Analysis:** Phân tích chi tiết dòng lỗi, chỉ rõ tại sao câu lệnh SQL INSERT lại thất bại ở cơ sở dữ liệu và nguyên nhân gốc rễ ở tầng Business Logic.
2. **Thiết kế Ngoại lệ tùy chỉnh:** Viết mã nguồn cho class `UserNotFoundException` (kế thừa `Exception`) để xử lý nghiệp vụ khi không tìm thấy người dùng.
3. **Tối ưu & Tái cấu trúc (Refactor) mã nguồn `TransactionRepository`:**
   - Viết thêm hàm `boolean isUserExists(Long userId)` để truy vấn kiểm tra sự tồn tại của `userId` trong bảng `USERS` (`SELECT 1 FROM USERS WHERE ID = ?`).
   - Sửa đổi lại hàm `saveTransaction`: GỌI hàm kiểm tra `isUserExists` TRƯỚC KHI thực hiện câu lệnh `INSERT`.
   - Nếu `userId` không tồn tại, phải ném ra ngoại lệ `UserNotFoundException` kèm thông báo lỗi nghiệp vụ rõ ràng, thay vì để CSDL ném lỗi sập hệ thống.
   - Đảm bảo đóng tài nguyên JDBC (`PreparedStatement`, `ResultSet`) an toàn bằng `try-with-resources`.

# YÊU CẦU ĐẦU RA
Trả về kết quả bằng văn bản Markdown rõ ràng với 2 phần:
- Phần 1: Giải thích nguyên nhân lỗi từ Stack Trace (ngắn gọn, chuyên nghiệp).
- Phần 2: Toàn bộ mã nguồn Java đã được sửa đổi (`UserNotFoundException.java` và `TransactionRepository.java` hoàn chỉnh).
```

---

## 2. Minh chứng chạy thực tế (AI Response Text Block)

```text
### PHẦN 1: GIẢI NGHĨA STACK TRACE & NGUYÊN NHÂN GỐC RỄ (ROOT CAUSE)

#### 1. Phân tích Stack Trace
- **Ngoại lệ bị ném ra:** `org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException`. Đây là ngoại lệ tiêu chuẩn của JDBC khi câu lệnh thao tác dữ liệu vi phạm các ràng buộc toàn vẹn của CSDL.
- **Chi tiết vi phạm:** `"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"`. CSDL H2 từ chối thực thi lệnh SQL vì ràng buộc khóa ngoại tại bảng `TRANSACTIONS` liên kết với khóa chính (`ID`) của bảng `USERS` đã bị vi phạm.
- **Vị trí gây lỗi:** Lỗi xảy ra chính xác tại dòng số 13 của file `TransactionRepository.java` (`at TransactionRepository.saveTransaction(TransactionRepository.java:13)`), khi phương thức `ps.executeUpdate()` được gọi.

#### 2. Nguyên nhân gốc rễ (Root Cause)
- **Về mặt Cơ sở dữ liệu:** Bạn đang cố gắng chèn một bản ghi giao dịch mới vào bảng `TRANSACTIONS` với giá trị `user_id` **chưa từng tồn tại** trong bảng cha (`USERS`). DB Engine đã chặn hành động này lại bằng lỗi `23506` (Constraint Violation).
- **Về mặt Logic Kiến trúc:** Phương thức `saveTransaction` viết thiếu bước kiểm tra nghiệp vụ (Business Validation): Thẩm định sự tồn tại của thực thể `User` trước khi thực hiện thao tác ghi dữ liệu phụ thuộc (Child Record). Chuyển tiếp trách nhiệm kiểm tra nghiệp vụ xuống cho Database Engine thông qua lỗi Fatal DB Exception là một anti-pattern trong hệ thống ngân hàng.

---

### PHẦN 2: MÃ NGUỒN TỐI ƯU VÀ AN TOÀN (REFACTORED CODE)

#### 1. Class Ngoại lệ tùy chỉnh: UserNotFoundException.java
package com.securebank.exception;

public class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }

    public UserNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }
}

#### 2. Lớp Repository đã tối ưu: TransactionRepository.java
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {
    
    private Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount) 
            throws UserNotFoundException, SQLException {
        
        // 1. Bước Thẩm định: Kiểm tra User có tồn tại không
        if (!isUserExists(userId)) {
            throw new UserNotFoundException("Giao dịch thất bại: Không tìm thấy người dùng với ID = " + userId + " trong hệ thống.");
        }

        // 2. Thực thi câu lệnh Insert an toàn khi nghiệp vụ đã hợp lệ
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    private boolean isUserExists(Long userId) throws SQLException {
        String query = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(query)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```