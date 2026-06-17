### **1\. Bối cảnh và ý đồ thiết kế quy trình 2 bước**

Trong phát triển phần mềm, AI có thể sinh ra mã nguồn hoạt động được nhưng vẫn tồn tại lỗi logic tiềm ẩn. Vì vậy, thay vì chỉ dùng AI một lần để tạo code, quy trình được thiết kế theo mô hình **Generate → Audit → Improve**.

* **Bước 1 (Code Generation):** AI đóng vai trò lập trình viên, sinh mã nguồn theo yêu cầu nghiệp vụ.  
* **Bước 2 (AI Auditing):** Một AI khác đóng vai trò kiểm thử viên độc lập, rà soát và phản biện mã nguồn vừa sinh ra để phát hiện lỗi logic, lỗi biên, lỗi bảo mật hoặc các trường hợp đặc biệt chưa được xử lý.

Cách tiếp cận này giúp giảm nguy cơ Hallucination, tăng độ tin cậy của mã nguồn và thể hiện vai trò "kiểm duyệt viên" của người sử dụng AI.

### **Bước 1 \- Prompt sinh mã nguồn**

Bạn là lập trình viên Java cao cấp.

Hãy viết lớp TicketValidator bằng Java để kiểm tra tính hợp lệ của mã vé xe khách GreenBus.

Quy tắc:

1. Mã vé không được null hoặc rỗng.  
2. Mã vé phải có định dạng:

BUS-XX-YYMMDD

Trong đó:

* BUS- là tiền tố cố định.  
* XX là mã tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa từ A-Z.  
* YYMMDD là ngày đi xe gồm 6 chữ số.

Ví dụ:

BUS-HN-260615  
BUS-SG-261231

3. Ngày trong mã vé phải là ngày hợp lệ.  
4. Không chấp nhận ngày sai như:  
   * 321399  
   * 260231  
   * 991332  
5. Ngày đi xe phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.  
6. Trả về true nếu hợp lệ, false nếu không hợp lệ.  
7. Tránh phát sinh NullPointerException.  
8. Viết thêm hàm main() để minh họa các trường hợp hợp lệ và không hợp lệ.  
9. Ưu tiên sử dụng API java.time hiện đại nếu cần.  
10. Giải thích ngắn gọn cách hoạt động của chương trình.

### **Bước 2 \- Prompt kiểm chứng độc lập (AI Auditing Prompt)**

Bạn là Kỹ sư Kiểm thử và Kiểm toán phần mềm độc lập.

Nhiệm vụ của bạn KHÔNG phải viết lại code ngay lập tức.

Hãy phân tích mã nguồn Java được cung cấp và tìm mọi lỗi hoặc rủi ro tiềm ẩn.

Kiểm tra tối thiểu các nội dung sau:

1. Lỗi NullPointerException.  
2. Lỗi xử lý chuỗi khi dùng substring().  
3. Lỗi định dạng ngày tháng.  
4. Trường hợp ngày 29/02 năm không nhuận.  
5. Trường hợp chuyển giao năm mới.  
6. So sánh ngày có chính xác không.  
7. Lỗi liên quan tới múi giờ hệ thống.  
8. Regex có kiểm tra đầy đủ yêu cầu nghiệp vụ hay không.  
9. Trường hợp chuỗi quá ngắn hoặc quá dài.  
10. Các trường hợp boundary test.

Sau khi phân tích:

* Liệt kê tất cả lỗi tìm được.  
* Giải thích nguyên nhân.  
* Đánh giá mức độ nghiêm trọng.  
* Đề xuất cách sửa.

Cuối cùng hãy sinh phiên bản TicketValidator tối ưu hơn nếu phát hiện lỗi.

## **3\. Minh chứng thực tế (Text Log)**

### **Bước 1 \- AI sinh mã nguồn lần đầu**

public class TicketValidator {

    public static boolean isValid(String ticketCode) {

        if (ticketCode \== null || ticketCode.isEmpty()) {  
            return false;  
        }

        if (\!ticketCode.matches("BUS-\[A-Z\]{2}-\\\\d{6}")) {  
            return false;  
        }

        String datePart \= ticketCode.substring(7);

        int year \= Integer.parseInt(datePart.substring(0, 2));  
        int month \= Integer.parseInt(datePart.substring(2, 4));  
        int day \= Integer.parseInt(datePart.substring(4, 6));

        if (month \< 1 || month \> 12\) {  
            return false;  
        }

        if (day \< 1 || day \> 31\) {  
            return false;  
        }

        return true;  
    }  
}

### **Bước 2 \- AI Auditing phát hiện lỗi**

PHÁT HIỆN LỖI:

1\. Không kiểm tra ngày thực tế.  
   Ví dụ:  
   BUS-HN-260231

   31/02/2026 không tồn tại nhưng vẫn được chấp nhận.

2\. Không kiểm tra năm nhuận.  
   Ví dụ:  
   BUS-HN-250229

   29/02/2025 không hợp lệ.

3\. Không kiểm tra ngày trong quá khứ.

4\. Dùng substring() phụ thuộc vị trí cố định.  
   Nếu regex bị thay đổi trong tương lai có thể gây lỗi.

5\. Chưa sử dụng API java.time hiện đại.

6\. Chưa xử lý so sánh ngày hệ thống.

Đề xuất:  
\- Sử dụng LocalDate.  
\- Sử dụng DateTimeFormatter.  
\- Parse ngày bằng ResolverStyle.STRICT.  
\- So sánh với LocalDate.now().

### **Mã nguồn cuối cùng sau khi kiểm duyệt**

import java.time.LocalDate;  
import java.time.format.DateTimeFormatter;  
import java.time.format.DateTimeParseException;  
import java.time.format.ResolverStyle;  
import java.util.regex.Pattern;

public class TicketValidator {

    private static final Pattern TICKET\_PATTERN \=  
            Pattern.compile("^BUS-\[A-Z\]{2}-(\\\\d{6})$");

    private static final DateTimeFormatter FORMATTER \=  
            DateTimeFormatter.ofPattern("uuMMdd")  
                             .withResolverStyle(ResolverStyle.STRICT);

    public static boolean isValid(String ticketCode) {

        if (ticketCode \== null || ticketCode.isBlank()) {  
            return false;  
        }

        var matcher \= TICKET\_PATTERN.matcher(ticketCode);

        if (\!matcher.matches()) {  
            return false;  
        }

        String datePart \= matcher.group(1);

        try {

            LocalDate travelDate \=  
                    LocalDate.parse(datePart, FORMATTER);

            return \!travelDate.isBefore(LocalDate.now());

        } catch (DateTimeParseException ex) {

            return false;  
        }  
    }

    public static void main(String\[\] args) {

        System.out.println(  
                isValid("BUS-HN-260615"));

        System.out.println(  
                isValid("BUS-SG-260231"));

        System.out.println(  
                isValid("BUS-DN-991332"));

        System.out.println(  
                isValid(null));

        System.out.println(  
                isValid(""));  
    }  
}

### **Kết luận**

Quy trình **Generate → Audit → Improve** giúp AI không chỉ sinh mã nguồn mà còn tự kiểm tra chéo kết quả của chính mình. Đây là cách tiếp cận phù hợp với Lesson 5 vì người học không phụ thuộc hoàn toàn vào AI mà chủ động kiểm chứng, phản biện và cải thiện chất lượng mã nguồn trước khi sử dụng hoặc nộp bài.

