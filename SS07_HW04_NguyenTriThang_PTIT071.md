Đáp án

Chọn phương án B

Giải thích
Phương án B là tốt nhất vì mô tả rất rõ:

- Vai trò: Senior QA Engineer.
- Công nghệ: JUnit 5.
- Yêu cầu dùng Parameterized Test.
- Liệt kê đầy đủ các Edge Case cần kiểm thử.
- Yêu cầu sinh mã nguồn hoàn chỉnh.

Nhờ đó AI biết chính xác cần kiểm thử gì và mức độ bao phủ mong muốn.
Loại trừ các phương án còn lại
Phương án A
Quá chung chung.

Không yêu cầu Parameterized Test.
Không liệt kê các trường hợp biên.
AI có thể bỏ sót nhiều trường hợp quan trọng.
Phương án C
Sai mục tiêu bài toán.

Đề yêu cầu viết unit test nhưng phương án C lại yêu cầu sửa PasswordValidator để khỏi phải test.
Không đáp ứng yêu cầu kiểm thử.
Mã nguồn JUnit 5
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc123@#",
            "Password1@",
            "Java2025$"
    })
    void shouldReturnTrueForValidPassword(
            String password) {

        assertTrue(
                validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {
            "Ab1@",          // quá ngắn
            "Abcdefg1234567890123@", // quá dài
            "abcdef123@",    // thiếu chữ hoa
            "ABCDEF123@",    // thiếu chữ thường
            "Abcdefgh@",     // thiếu số
            "Abcdefg123",    // thiếu ký tự đặc biệt
            "Abc 123@"       // chứa khoảng trắng
    })
    void shouldReturnFalseForInvalidPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }
}
Kết luận
Phương án B tối ưu nhất vì xác định rõ vai trò, công nghệ, kỹ thuật kiểm thử và toàn bộ các trường hợp biên cần bao phủ nên AI dễ tạo bộ test đầy đủ và chính xác hơn.