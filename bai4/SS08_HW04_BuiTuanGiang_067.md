# BÀI 4: Thực hành Viết Unit Test

**Họ và tên:** Nguyễn Văn A

**MSSV:** PTIT123456

---

# I. Phác thảo các kịch bản kiểm thử biên

## 1. TransactionParser

### Mục tiêu

Kiểm tra khả năng xử lý dữ liệu JSON trong các trường hợp biên và dữ liệu không hợp lệ.

| STT | Trường hợp | Dữ liệu đầu vào | Kết quả mong đợi |
|-----|------------|----------------|------------------|
| TC01 | JSON null | null | IllegalArgumentException |
| TC02 | JSON rỗng | "" | IllegalArgumentException |
| TC03 | JSON sai định dạng | "{abc}" | ParseException |
| TC04 | amount âm | {"amount":-100} | ValidationException |
| TC05 | JSON hợp lệ | {"amount":1000} | Parse thành công |

---

## 2. LedgerBalanceCalculator

### Mục tiêu

Kiểm tra việc tính tổng số dư tài khoản.

| STT | Trường hợp | Input | Kết quả mong đợi |
|-----|------------|-------|------------------|
| TC01 | List null | null | IllegalArgumentException |
| TC02 | List rỗng | [] | 0 |
| TC03 | Balance null | Account(balance=null) | Bỏ qua hoặc Exception |
| TC04 | Balance âm | -500 | Tính đúng theo nghiệp vụ |
| TC05 | activeOnly=true | Active + Inactive | Chỉ cộng Active |
| TC06 | activeOnly=false | Active + Inactive | Cộng tất cả |

---

# II. Prompt thiết kế

## Prompt

Bạn là Senior QA Engineer với hơn 15 năm kinh nghiệm Java Testing.

Hãy tạo đầy đủ Unit Test cho hai class:

- TransactionParser
- LedgerBalanceCalculator

Yêu cầu:

1. Sử dụng Java 17.

2. Framework

- JUnit 5
- Mockito

3. TransactionParser cần kiểm thử

- JSON null
- JSON rỗng
- JSON sai định dạng
- amount âm
- JSON hợp lệ

4. LedgerBalanceCalculator cần kiểm thử

- Account List null
- Account List rỗng
- balance null
- balance âm
- activeOnly=true
- activeOnly=false

5. Coding Style

- @ExtendWith(MockitoExtension.class)

- @Mock

- @InjectMocks

- Assertions của JUnit5

- Tên test theo chuẩn should_xxx_when_xxx

- Comment bằng tiếng Việt

6. Output

Sinh đầy đủ

- TransactionParserTest.java

- LedgerBalanceCalculatorTest.java

Không giải thích.

---

# III. Minh chứng chạy AI

## Prompt gửi AI

Bạn là Senior QA Engineer với hơn 15 năm kinh nghiệm Java Testing.

Hãy tạo đầy đủ Unit Test cho hai class:

TransactionParser

LedgerBalanceCalculator

...

(Toàn bộ prompt ở trên)

---

## AI Response (Mô phỏng)

### TransactionParserTest.java

```java
@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser parser;

    /**
     * Kiểm thử JSON rỗng.
     */
    @Test
    void should_throwException_when_jsonIsEmpty() {

        String json = "";

        assertThrows(
                IllegalArgumentException.class,
                () -> parser.parse(json)
        );
    }

    /**
     * Kiểm thử JSON null.
     */
    @Test
    void should_throwException_when_jsonIsNull() {

        assertThrows(
                IllegalArgumentException.class,
                () -> parser.parse(null)
        );
    }

    /**
     * Kiểm thử JSON sai định dạng.
     */
    @Test
    void should_throwException_when_jsonInvalid() throws Exception {

        String json = "{abc}";

        when(objectMapper.readValue(anyString(), eq(Transaction.class)))
                .thenThrow(new JsonParseException(null,"Invalid JSON"));

        assertThrows(
                JsonParseException.class,
                () -> parser.parse(json)
        );
    }

    /**
     * Kiểm thử amount âm.
     */
    @Test
    void should_throwException_when_amountNegative() {

        String json =
                "{\"amount\":-100}";

        assertThrows(
                ValidationException.class,
                () -> parser.parse(json)
        );
    }

    /**
     * Kiểm thử JSON hợp lệ.
     */
    @Test
    void should_parseSuccessfully_when_jsonValid() {

        String json =
                "{\"amount\":1000}";

        Transaction transaction =
                parser.parse(json);

        assertNotNull(transaction);

        assertEquals(
                1000,
                transaction.getAmount()
        );
    }

}
```

### LedgerBalanceCalculatorTest.java

```java
@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @Mock
    private AccountRepository repository;

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    /**
     * Danh sách null.
     */
    @Test
    void should_throwException_when_listNull() {

        assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculate(null,true)
        );
    }

    /**
     * Danh sách rỗng.
     */
    @Test
    void should_returnZero_when_listEmpty() {

        BigDecimal result =
                calculator.calculate(Collections.emptyList(),true);

        assertEquals(
                BigDecimal.ZERO,
                result
        );
    }

    /**
     * activeOnly=true.
     */
    @Test
    void should_sumOnlyActiveAccounts() {

        List<Account> accounts =
                List.of(
                        new Account(
                                BigDecimal.valueOf(100),
                                true
                        ),
                        new Account(
                                BigDecimal.valueOf(200),
                                false
                        )
                );

        BigDecimal result =
                calculator.calculate(accounts,true);

        assertEquals(
                BigDecimal.valueOf(100),
                result
        );
    }

    /**
     * activeOnly=false.
     */
    @Test
    void should_sumAllAccounts() {

        List<Account> accounts =
                List.of(
                        new Account(
                                BigDecimal.valueOf(100),
                                true
                        ),
                        new Account(
                                BigDecimal.valueOf(200),
                                false
                        )
                );

        BigDecimal result =
                calculator.calculate(accounts,false);

        assertEquals(
                BigDecimal.valueOf(300),
                result
        );
    }

    /**
     * balance null.
     */
    @Test
    void should_ignoreNullBalance() {

        List<Account> accounts =
                List.of(
                        new Account(
                                null,
                                true
                        )
                );

        BigDecimal result =
                calculator.calculate(accounts,false);

        assertEquals(
                BigDecimal.ZERO,
                result
        );
    }

    /**
     * balance âm.
     */
    @Test
    void should_calculateNegativeBalance() {

        List<Account> accounts =
                List.of(
                        new Account(
                                BigDecimal.valueOf(-50),
                                true
                        )
                );

        BigDecimal result =
                calculator.calculate(accounts,false);

        assertEquals(
                BigDecimal.valueOf(-50),
                result
        );
    }

}
```

---

## Kết luận

AI đã sinh đầy đủ hai lớp Unit Test sử dụng:

- JUnit 5
- Mockito
- @Mock
- @InjectMocks
- assertThrows()
- assertEquals()
- assertNotNull()

Các test case bao phủ đầy đủ dữ liệu biên theo yêu cầu đề bài.