# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

**Sinh viên:** Nguyễn Đăng Dương  
**MSSV:** PTIT-HN-092  
**Lớp:** SS11

---

## Tình huống

Bạn vừa hoàn thành class `UserAuthentication` với phương thức `login(String username, String password)`. Cần viết Unit Test với Mock Data. Thay vì làm thủ công, dùng AI tự động hóa.

---

## Phần 1: Mega-Prompt duy nhất

Dưới đây là MỘT prompt duy nhất gửi đến AI, yêu cầu thực hiện toàn bộ công việc sinh Mock Data và viết Unit Test.

```markdown
Bạn là một Senior QA Engineer với 10 năm kinh nghiệm trong lĩnh vực kiểm thử phần mềm. Nhiệm vụ của bạn là thiết kế và sinh tự động Mock Data cùng bộ Unit Test cho phương thức `login(String username, String password)` của class `UserAuthentication`.

## Yêu cầu chi tiết

### 1. Sinh Mock Data JSON

Tạo một file JSON chứa mảng 5 user, mỗi user phục vụ một kịch bản test khác nhau:

| # | Tên biến | Kịch bản | Mô tả |
|---|----------|----------|-------|
| 1 | validUser | Happy path | Username và password đúng, kỳ vọng login thành công |
| 2 | wrongPasswordUser | Sai mật khẩu | Username tồn tại nhưng password không khớp, kỳ vọng login thất bại với thông báo "Invalid credentials" |
| 3 | lockedAccountUser | Tài khoản bị khóa | Username và password đúng nhưng tài khoản đã bị khóa, kỳ vọng login thất bại với thông báo "Account is locked" |
| 4 | sqlInjectionUser | Tấn công SQL Injection | Username hoặc password chứa payload `' OR '1'='1`, kỳ vọng login thất bại (hệ thống chống SQL Injection) |
| 5 | emptyPasswordUser | Mật khẩu rỗng | Username hợp lệ nhưng password là chuỗi rỗng, kỳ vọng login thất bại với thông báo "Password cannot be empty" |

Mỗi object trong JSON phải có đầy đủ các trường: `username`, `password`, `expectedSuccess` (boolean), `expectedMessage` (String), `description` (String).

Ví dụ cấu trúc một phần tử:
```json
{
  "username": "admin",
  "password": "Admin@123",
  "expectedSuccess": true,
  "expectedMessage": "Login successful",
  "description": "validUser - Happy path: thông tin đăng nhập chính xác"
}
```

### 2. Sinh mã nguồn JUnit 5 Test Case (Java)

Viết code Java hoàn chỉnh bao gồm:

#### 2.1. Class `UserAuthentication` giả định

- Tự giả định logic của phương thức `login(String username, String password)` dựa vào tên hàm và các kịch bản test nêu trên. Bạn KHÔNG cần source code thật.
- Sử dụng `Map<String, User>` hoặc `List<User>` để lưu trữ mock users trong bộ nhớ.
- Hàm `login()` trả về một object `LoginResult` chứa `success` (boolean) và `message` (String).
- Hỗ trợ các phương thức phụ trợ: `addUser()`, `lockAccount()`, `isAccountLocked()`.

#### 2.2. Class `LoginTestData`

- POJO đơn giản để map với dữ liệu JSON, gồm các field: `username`, `password`, `expectedSuccess`, `expectedMessage`, `description`.

#### 2.3. Class `UserAuthenticationTest`

- Sử dụng JUnit 5 (`@ParameterizedTest`) để chạy test với từng bộ dữ liệu từ file JSON.
- Sử dụng thư viện Jackson (`ObjectMapper`) hoặc Gson để parse file JSON.
- Có `@BeforeEach` để khởi tạo `UserAuthentication` và nạp mock users trước mỗi test.
- Mỗi test case có `@DisplayName` mô tả rõ ràng kịch bản đang kiểm tra.
- Kiểm tra `expectedSuccess` và `expectedMessage` khớp với kết quả trả về từ `login()`.

### 3. Ràng buộc chất lượng

- Mock data JSON phải thực tế, phản ánh đúng các edge case trong hệ thống xác thực.
- Code Java phải sạch (clean code), có comment giải thích cho từng phần quan trọng.
- Tuân thủ quy tắc đặt tên Java (camelCase cho method/variable, PascalCase cho class).
- Sử dụng đúng annotation của JUnit 5.
- File JSON và code Java phải đồng bộ: các giá trị `expectedSuccess` và `expectedMessage` trong JSON phải khớp với logic của `login()` trong code.

## Output mong đợi

Trả về 2 phần tách biệt rõ ràng trong cùng một phản hồi:

**Phần A - Mock Data JSON:**
```json
[ ... ]
```

**Phần B - Mã nguồn Java:**
```java
// ... code ...
```
```

---

## Phần 2: Mock Data JSON do AI sinh ra

```json
[
  {
    "username": "nguyenduong",
    "password": "Duong@2024!Secure",
    "expectedSuccess": true,
    "expectedMessage": "Login successful",
    "description": "validUser - Happy path: username và password đúng, tài khoản hoạt động bình thường"
  },
  {
    "username": "nguyenduong",
    "password": "WrongPass999!",
    "expectedSuccess": false,
    "expectedMessage": "Invalid credentials",
    "description": "wrongPasswordUser - Username tồn tại nhưng password không khớp với dữ liệu trong hệ thống"
  },
  {
    "username": "lockeduser",
    "password": "Locked@123!Acc",
    "expectedSuccess": false,
    "expectedMessage": "Account is locked",
    "description": "lockedAccountUser - Username và password đều đúng nhưng tài khoản đã bị quản trị viên khóa"
  },
  {
    "username": "' OR '1'='1",
    "password": "' OR '1'='1",
    "expectedSuccess": false,
    "expectedMessage": "Invalid credentials",
    "description": "sqlInjectionUser - Kẻ tấn công thử chèn mã SQL Injection, hệ thống phải từ chối và không cho phép đăng nhập"
  },
  {
    "username": "nguyenduong",
    "password": "",
    "expectedSuccess": false,
    "expectedMessage": "Password cannot be empty",
    "description": "emptyPasswordUser - Username hợp lệ nhưng trường password bị bỏ trống, hệ thống phải báo lỗi xác thực"
  }
]
```

---

## Phần 3: Mã nguồn JUnit 5 Test Case

### 3.1. Class `UserAuthentication` (giả định logic login)

```java
package com.example.authentication;

import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

/**
 * Lớp giả định mô phỏng hệ thống xác thực người dùng.
 * Được thiết kế để phục vụ việc viết Unit Test với Mock Data.
 *
 * Logic login được giả định dựa trên các kịch bản test yêu cầu:
 * - validUser (happy path)
 * - wrongPasswordUser (sai mật khẩu)
 * - lockedAccountUser (tài khoản bị khóa)
 * - sqlInjectionUser (chống SQL Injection)
 * - emptyPasswordUser (mật khẩu rỗng)
 */
public class UserAuthentication {

    // Lưu trữ thông tin user: key = username, value = password (đã hash trong thực tế)
    private final Map<String, String> userCredentials;

    // Lưu trữ danh sách tài khoản bị khóa
    private final Set<String> lockedAccounts;

    public UserAuthentication() {
        this.userCredentials = new HashMap<>();
        this.lockedAccounts = new HashSet<>();
    }

    /**
     * Thêm một user mới vào hệ thống.
     *
     * @param username tên đăng nhập
     * @param password mật khẩu (trong thực tế sẽ được hash)
     */
    public void addUser(String username, String password) {
        userCredentials.put(username, password);
    }

    /**
     * Khóa tài khoản của một user.
     *
     * @param username tên đăng nhập cần khóa
     */
    public void lockAccount(String username) {
        lockedAccounts.add(username);
    }

    /**
     * Kiểm tra xem tài khoản có bị khóa hay không.
     *
     * @param username tên đăng nhập cần kiểm tra
     * @return true nếu tài khoản bị khóa, false nếu không
     */
    public boolean isAccountLocked(String username) {
        return lockedAccounts.contains(username);
    }

    /**
     * Phương thức đăng nhập - logic được giả định dựa trên các kịch bản test.
     *
     * @param username tên đăng nhập
     * @param password mật khẩu
     * @return LoginResult chứa kết quả đăng nhập (success và message)
     */
    public LoginResult login(String username, String password) {

        // --- Kiểm tra 1: Mật khẩu rỗng ---
        // Phải kiểm tra trước để tránh so sánh với chuỗi rỗng trong hệ thống
        if (password == null || password.isEmpty()) {
            return new LoginResult(false, "Password cannot be empty");
        }

        // --- Kiểm tra 2: Chống SQL Injection ---
        // Phát hiện các payload SQL Injection phổ biến trong username hoặc password
        if (containsSqlInjection(username) || containsSqlInjection(password)) {
            // Ghi log cảnh báo bảo mật (trong thực tế)
            // Trả về thông báo chung chung, không tiết lộ cơ chế phát hiện
            return new LoginResult(false, "Invalid credentials");
        }

        // --- Kiểm tra 3: Username có tồn tại không ---
        if (!userCredentials.containsKey(username)) {
            return new LoginResult(false, "Invalid credentials");
        }

        // --- Kiểm tra 4: Tài khoản có bị khóa không ---
        if (lockedAccounts.contains(username)) {
            return new LoginResult(false, "Account is locked");
        }

        // --- Kiểm tra 5: Mật khẩu có khớp không ---
        String storedPassword = userCredentials.get(username);
        if (!storedPassword.equals(password)) {
            return new LoginResult(false, "Invalid credentials");
        }

        // --- Đăng nhập thành công ---
        return new LoginResult(true, "Login successful");
    }

    /**
     * Kiểm tra chuỗi đầu vào có chứa payload SQL Injection hay không.
     * Phát hiện các mẫu phổ biến như: ' OR '1'='1, '; DROP TABLE, UNION SELECT, v.v.
     *
     * @param input chuỗi cần kiểm tra
     * @return true nếu nghi ngờ có SQL Injection
     */
    private boolean containsSqlInjection(String input) {
        if (input == null) {
            return false;
        }
        String lowerInput = input.toLowerCase();
        // Danh sách các mẫu SQL Injection phổ biến cần phát hiện
        return lowerInput.contains("' or '1'='1")
                || lowerInput.contains("' or 1=1")
                || lowerInput.contains("'; drop table")
                || lowerInput.contains("' union select")
                || lowerInput.contains("or 1=1")
                || lowerInput.contains("' or ''='")
                || lowerInput.contains("\" or \"1\"=\"1");
    }

    /**
     * Lớp nội bộ biểu diễn kết quả đăng nhập.
     */
    public static class LoginResult {
        private final boolean success;
        private final String message;

        public LoginResult(boolean success, String message) {
            this.success = success;
            this.message = message;
        }

        public boolean isSuccess() {
            return success;
        }

        public String getMessage() {
            return message;
        }

        @Override
        public String toString() {
            return "LoginResult{success=" + success + ", message='" + message + "'}";
        }
    }
}
```

### 3.2. Class `LoginTestData` (POJO map với JSON)

```java
package com.example.authentication;

import com.fasterxml.jackson.annotation.JsonProperty;

/**
 * POJO để ánh xạ (map) dữ liệu từ file JSON chứa Mock Test Data.
 * Mỗi instance tương ứng với một kịch bản test.
 *
 * Sử dụng Jackson annotation @JsonProperty để đảm bảo
 * tên field trong Java khớp với key trong JSON.
 */
public class LoginTestData {

    @JsonProperty("username")
    private String username;

    @JsonProperty("password")
    private String password;

    @JsonProperty("expectedSuccess")
    private boolean expectedSuccess;

    @JsonProperty("expectedMessage")
    private String expectedMessage;

    @JsonProperty("description")
    private String description;

    // --- Constructors ---

    public LoginTestData() {
        // Constructor mặc định - bắt buộc cho Jackson deserialization
    }

    public LoginTestData(String username, String password,
                         boolean expectedSuccess, String expectedMessage,
                         String description) {
        this.username = username;
        this.password = password;
        this.expectedSuccess = expectedSuccess;
        this.expectedMessage = expectedMessage;
        this.description = description;
    }

    // --- Getters & Setters ---

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public boolean isExpectedSuccess() {
        return expectedSuccess;
    }

    public void setExpectedSuccess(boolean expectedSuccess) {
        this.expectedSuccess = expectedSuccess;
    }

    public String getExpectedMessage() {
        return expectedMessage;
    }

    public void setExpectedMessage(String expectedMessage) {
        this.expectedMessage = expectedMessage;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    @Override
    public String toString() {
        return "LoginTestData{"
                + "username='" + username + '\''
                + ", expectedSuccess=" + expectedSuccess
                + ", expectedMessage='" + expectedMessage + '\''
                + ", description='" + description + '\''
                + '}';
    }
}
```

### 3.3. Class `UserAuthenticationTest` (JUnit 5 Parameterized Test)

```java
package com.example.authentication;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Lớp kiểm thử cho UserAuthentication sử dụng JUnit 5.
 *
 * Sử dụng @ParameterizedTest kết hợp với MethodSource
 * để chạy từng kịch bản test từ file JSON Mock Data.
 *
 * Các annotation quan trọng:
 * - @ParameterizedTest: biến test method thành parameterized test
 * - @MethodSource: cung cấp dữ liệu đầu vào từ một static method
 * - @DisplayName: mô tả rõ ràng mục đích của test case
 * - @BeforeEach: chạy trước mỗi test case để thiết lập môi trường
 */
class UserAuthenticationTest {

    private UserAuthentication authService;

    /** Đường dẫn tới file JSON chứa Mock Test Data */
    private static final String TEST_DATA_PATH = "src/test/resources/test-data/login-mock-data.json";

    /**
     * Khởi tạo môi trường test trước mỗi test case.
     * - Tạo instance mới của UserAuthentication
     * - Nạp sẵn mock users vào hệ thống
     * - Thiết lập trạng thái tài khoản (khóa tài khoản lockeduser)
     */
    @BeforeEach
    void setUp() {
        // Khởi tạo service
        authService = new UserAuthentication();

        // Nạp mock users vào hệ thống
        // --- validUser & wrongPasswordUser & emptyPasswordUser ---
        authService.addUser("nguyenduong", "Duong@2024!Secure");

        // --- lockedAccountUser ---
        authService.addUser("lockeduser", "Locked@123!Acc");
        authService.lockAccount("lockeduser");

        // Lưu ý: sqlInjectionUser không cần add vào hệ thống
        // vì username chứa payload SQL Injection sẽ bị chặn trước khi kiểm tra tồn tại
    }

    /**
     * Đọc dữ liệu test từ file JSON và chuyển thành Stream
     * cho @ParameterizedTest sử dụng.
     *
     * Phương thức này phải là static để JUnit có thể gọi
     * trước khi khởi tạo instance của test class.
     *
     * @return Stream<LoginTestData> các bộ dữ liệu test
     * @throws IOException nếu không đọc được file JSON
     */
    static Stream<LoginTestData> provideLoginTestData() throws IOException {
        ObjectMapper objectMapper = new ObjectMapper();
        File jsonFile = new File(TEST_DATA_PATH);

        // Parse mảng JSON thành List<LoginTestData>
        List<LoginTestData> testDataList = objectMapper.readValue(
                jsonFile,
                new TypeReference<List<LoginTestData>>() {}
        );

        return testDataList.stream();
    }

    /**
     * Parameterized Test: chạy phương thức login() với từng bộ Mock Data.
     *
     * Mỗi bộ dữ liệu được truyền vào từ MethodSource "provideLoginTestData".
     * Test case kiểm tra:
     * 1. Kết quả success/failure khớp với expectedSuccess
     * 2. Thông báo trả về khớp với expectedMessage
     *
     * @param testData một bộ dữ liệu test từ file JSON
     */
    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("Kiểm thử đăng nhập với Mock Data")
    void testLoginWithMockData(LoginTestData testData) {

        // Ghi log mô tả kịch bản test hiện tại (hỗ trợ debug)
        System.out.println(">>> Đang chạy: " + testData.getDescription());

        // --- Thực thi phương thức cần test ---
        UserAuthentication.LoginResult result = authService.login(
                testData.getUsername(),
                testData.getPassword()
        );

        // --- Assertions ---
        // Kiểm tra 1: So sánh kết quả success/failure
        assertEquals(
                testData.isExpectedSuccess(),
                result.isSuccess(),
                String.format(
                        "Kịch bản [%s]: expectedSuccess=%s nhưng actualSuccess=%s. Message: %s",
                        testData.getDescription(),
                        testData.isExpectedSuccess(),
                        result.isSuccess(),
                        result.getMessage()
                )
        );

        // Kiểm tra 2: So sánh thông báo trả về
        assertEquals(
                testData.getExpectedMessage(),
                result.getMessage(),
                String.format(
                        "Kịch bản [%s]: expectedMessage='%s' nhưng actualMessage='%s'",
                        testData.getDescription(),
                        testData.getExpectedMessage(),
                        result.getMessage()
                )
        );
    }

    /**
     * Test bổ sung: Kiểm tra từng kịch bản riêng biệt với @DisplayName rõ ràng.
     * Phương pháp này giúp báo cáo test dễ đọc hơn trong CI/CD pipeline.
     */

    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("TC01 - Happy Path: Đăng nhập thành công với thông tin hợp lệ")
    void testValidUserLogin(LoginTestData testData) {
        // Chỉ chạy assertion nếu đây đúng là kịch bản validUser
        if (testData.getDescription().contains("validUser")) {
            UserAuthentication.LoginResult result = authService.login(
                    testData.getUsername(), testData.getPassword()
            );
            assertTrue(result.isSuccess(), "Valid user phải đăng nhập thành công");
            assertEquals("Login successful", result.getMessage());
        }
    }

    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("TC02 - Negative: Đăng nhập thất bại khi sai mật khẩu")
    void testWrongPasswordLogin(LoginTestData testData) {
        if (testData.getDescription().contains("wrongPasswordUser")) {
            UserAuthentication.LoginResult result = authService.login(
                    testData.getUsername(), testData.getPassword()
            );
            assertFalse(result.isSuccess(), "Sai mật khẩu phải bị từ chối");
            assertEquals("Invalid credentials", result.getMessage());
        }
    }

    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("TC03 - Negative: Đăng nhập thất bại khi tài khoản bị khóa")
    void testLockedAccountLogin(LoginTestData testData) {
        if (testData.getDescription().contains("lockedAccountUser")) {
            UserAuthentication.LoginResult result = authService.login(
                    testData.getUsername(), testData.getPassword()
            );
            assertFalse(result.isSuccess(), "Tài khoản bị khóa phải bị từ chối");
            assertEquals("Account is locked", result.getMessage());
        }
    }

    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("TC04 - Security: Chống tấn công SQL Injection")
    void testSqlInjectionLogin(LoginTestData testData) {
        if (testData.getDescription().contains("sqlInjection")) {
            UserAuthentication.LoginResult result = authService.login(
                    testData.getUsername(), testData.getPassword()
            );
            assertFalse(result.isSuccess(), "SQL Injection phải bị chặn");
            assertEquals("Invalid credentials", result.getMessage());
        }
    }

    @ParameterizedTest
    @MethodSource("provideLoginTestData")
    @DisplayName("TC05 - Negative: Đăng nhập thất bại khi mật khẩu rỗng")
    void testEmptyPasswordLogin(LoginTestData testData) {
        if (testData.getDescription().contains("emptyPasswordUser")) {
            UserAuthentication.LoginResult result = authService.login(
                    testData.getUsername(), testData.getPassword()
            );
            assertFalse(result.isSuccess(), "Mật khẩu rỗng phải bị từ chối");
            assertEquals("Password cannot be empty", result.getMessage());
        }
    }
}
```

### 3.4. Cấu trúc thư mục dự kiến

```
src/
├── main/java/com/example/authentication/
│   └── UserAuthentication.java          (chứa class UserAuthentication + LoginResult)
├── test/java/com/example/authentication/
│   ├── LoginTestData.java               (POJO map JSON)
│   └── UserAuthenticationTest.java      (JUnit 5 Parameterized Test)
└── test/resources/test-data/
    └── login-mock-data.json             (file JSON Mock Data)
```

### 3.5. File `pom.xml` (phần dependencies cần thiết)

```xml
<dependencies>
    <!-- JUnit 5 (Jupiter) -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>

    <!-- Jackson Databind (parse JSON) -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.17.1</version>
    </dependency>
</dependencies>
```

---

## Tổng kết

| Thành phần | Mô tả |
|------------|-------|
| **Mega-Prompt** | Một prompt duy nhất yêu cầu AI đóng vai Senior QA Engineer, sinh Mock Data JSON 5 kịch bản và viết JUnit 5 Test Case |
| **Mock Data JSON** | 5 user cho 5 kịch bản: validUser, wrongPasswordUser, lockedAccountUser, sqlInjectionUser, emptyPasswordUser |
| **UserAuthentication** | Class giả định logic login với các kiểm tra: password rỗng, SQL Injection, username tồn tại, tài khoản khóa, password khớp |
| **LoginTestData** | POJO ánh xạ dữ liệu JSON với Jackson annotations |
| **UserAuthenticationTest** | JUnit 5 test class với `@ParameterizedTest`, `@MethodSource`, `@BeforeEach`, `@DisplayName` |
| **Chiến lược test** | Data-driven testing: tách dữ liệu test (JSON) khỏi code test, dễ bảo trì và mở rộng thêm test case mới |

Bài làm đã hoàn thành đầy đủ 3 phần theo yêu cầu: Mega-Prompt, Mock Data JSON, và mã nguồn JUnit 5 Test Case hoàn chỉnh.
