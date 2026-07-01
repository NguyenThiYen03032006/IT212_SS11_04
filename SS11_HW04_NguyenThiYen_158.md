# BÀI LÀM
# Thiết kế Mega-Prompt để AI sinh Mock Data và Unit Test cho UserAuthentication

---

# 1. Mega-Prompt

```text
Bạn là một Senior Java Developer, Software Test Engineer và QA Automation Engineer có hơn 15 năm kinh nghiệm trong phát triển hệ thống Enterprise sử dụng Java 17, JUnit 5 và Clean Code.

## Mục tiêu

Tự động sinh dữ liệu kiểm thử (Mock Data) và mã nguồn Unit Test cho phương thức:

login(String username, String password)

## Ngữ cảnh

Đây là chức năng xác thực người dùng của hệ thống E-commerce.

Hiện tại:

- Chưa có Database Test.
- Không có dữ liệu mẫu.
- Không cung cấp source code của phương thức login().
- Hãy tự giả định logic hợp lý dựa trên tên hàm và các kịch bản kiểm thử.

Giả định:

- Nếu username và password đúng thì đăng nhập thành công.
- Sai password thì trả về false.
- Tài khoản bị khóa thì trả về false.
- Chuỗi SQL Injection phải bị từ chối.
- Password rỗng phải bị từ chối.

## Yêu cầu

Bước 1

Sinh Mock Data dạng JSON gồm đúng 5 user tương ứng với các trường hợp:

1. Đăng nhập thành công.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. SQL Injection.
5. Password rỗng.

Mỗi object phải gồm:

- username
- password
- accountLocked
- expectedResult
- description

Bước 2

Sinh mã nguồn Java JUnit 5.

Yêu cầu:

- Java 17
- JUnit 5
- Đọc Mock Data từ JSON.
- Có thể sử dụng Jackson ObjectMapper để parse JSON.
- Giả định class UserAuthentication tồn tại.
- Nếu chưa có implementation thì tạo Stub đơn giản để test.
- Viết Test theo dạng Parameterized Test hoặc Dynamic Test.
- Assert đúng expectedResult.
- Đặt tên Test rõ ràng.
- Tuân thủ Clean Code.

## Định dạng đầu ra

Trả lời theo đúng thứ tự:

1. Mock Data (JSON)
2. Mã nguồn Java JUnit 5

Không giải thích thêm.
```

---

# 2. Mock Data (JSON)

```json
[
  {
    "username": "john",
    "password": "Password123",
    "accountLocked": false,
    "expectedResult": true,
    "description": "Thông tin đăng nhập hợp lệ"
  },
  {
    "username": "john",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Sai mật khẩu"
  },
  {
    "username": "lockedUser",
    "password": "Password123",
    "accountLocked": true,
    "expectedResult": false,
    "description": "Tài khoản bị khóa"
  },
  {
    "username": "' OR '1'='1",
    "password": "' OR '1'='1",
    "accountLocked": false,
    "expectedResult": false,
    "description": "SQL Injection"
  },
  {
    "username": "emptyPassword",
    "password": "",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Mật khẩu rỗng"
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DynamicTest;
import org.junit.jupiter.api.TestFactory;

import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class UserAuthenticationTest {

    private final UserAuthentication authentication = new UserAuthentication();

    private final String json = """
        [
          {
            "username":"john",
            "password":"Password123",
            "accountLocked":false,
            "expectedResult":true,
            "description":"Thông tin đăng nhập hợp lệ"
          },
          {
            "username":"john",
            "password":"WrongPassword",
            "accountLocked":false,
            "expectedResult":false,
            "description":"Sai mật khẩu"
          },
          {
            "username":"lockedUser",
            "password":"Password123",
            "accountLocked":true,
            "expectedResult":false,
            "description":"Tài khoản bị khóa"
          },
          {
            "username":"' OR '1'='1",
            "password":"' OR '1'='1",
            "accountLocked":false,
            "expectedResult":false,
            "description":"SQL Injection"
          },
          {
            "username":"emptyPassword",
            "password":"",
            "accountLocked":false,
            "expectedResult":false,
            "description":"Mật khẩu rỗng"
          }
        ]
        """;

    @TestFactory
    Stream<DynamicTest> loginTests() throws Exception {

        ObjectMapper mapper = new ObjectMapper();

        List<LoginTestData> testData =
                mapper.readValue(json, new TypeReference<>() {});

        return testData.stream().map(data ->
                DynamicTest.dynamicTest(data.getDescription(), () -> {

                    authentication.setAccountLocked(data.isAccountLocked());

                    boolean actual =
                            authentication.login(
                                    data.getUsername(),
                                    data.getPassword());

                    assertEquals(data.isExpectedResult(), actual);

                }));
    }
}

class LoginTestData {

    private String username;
    private String password;
    private boolean accountLocked;
    private boolean expectedResult;
    private String description;

    public String getUsername() {
        return username;
    }

    public String getPassword() {
        return password;
    }

    public boolean isAccountLocked() {
        return accountLocked;
    }

    public boolean isExpectedResult() {
        return expectedResult;
    }

    public String getDescription() {
        return description;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public void setAccountLocked(boolean accountLocked) {
        this.accountLocked = accountLocked;
    }

    public void setExpectedResult(boolean expectedResult) {
        this.expectedResult = expectedResult;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}

class UserAuthentication {

    private boolean accountLocked;

    public void setAccountLocked(boolean accountLocked) {
        this.accountLocked = accountLocked;
    }

    public boolean login(String username, String password) {

        if (accountLocked) {
            return false;
        }

        if (password == null || password.isBlank()) {
            return false;
        }

        if (username.contains("'") || password.contains("'")) {
            return false;
        }

        return username.equals("john")
                && password.equals("Password123");
    }
}
```

---

# 4. Kết luận

Mega-Prompt trên sử dụng đầy đủ **5 thành phần của Prompt**:

- **Role (Vai trò):** Senior Java Developer, Software Test Engineer và QA Automation Engineer.
- **Task (Mục tiêu):** Sinh đồng thời Mock Data và mã nguồn Unit Test cho phương thức `login()`.
- **Context (Ngữ cảnh):** Hệ thống chưa có Database Test, không cung cấp source code, AI tự giả định logic hợp lý.
- **Constraints (Ràng buộc):** Java 17, JUnit 5, Mock Data JSON gồm đúng 5 kịch bản, đọc dữ liệu bằng Jackson, áp dụng Clean Code.
- **Output Format (Định dạng):** Trả về đúng thứ tự gồm Mock Data (JSON) và mã nguồn Java JUnit 5, giúp người dùng có thể sử dụng trực tiếp trong quá trình kiểm thử.