# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng 

---

### 1. Nội dung Prompt tối ưu thiết kế (Áp dụng cấu trúc 5 thành phần cốt lõi & Cài cắm bẫy dữ liệu)

```text
[Role]
Hãy đóng vai trò là một Chuyên gia Phân tích nghiệp vụ hệ thống cấp cao (Senior System Analyst) có kinh nghiệm thiết kế giải pháp bảo mật Identity & Access Management (IAM) cho các hệ thống Thương mại điện tử lớn.

[Context]
Hệ thống 'Shop AI' đang xây dựng tài liệu Đặc tả yêu cầu phần mềm (SRS). Module cần đặc tả là Authentication (Đăng nhập và phân quyền), ứng dụng chuẩn bảo mật Stateless JWT (JSON Web Token) kết hợp mô hình phân quyền dựa trên vai trò RBAC (Role-Based Access Control). Dự án đòi hỏi tính an toàn thông tin và trải nghiệm người dùng liền mạch ở mức rất cao.

[Goal]
Hãy biên soạn tài liệu Yêu cầu chức năng (Functional Requirements Specification) chi tiết, chuẩn hóa cho tính năng "Đăng nhập hệ thống". Tài liệu phải làm rõ luồng xử lý từ lúc người dùng gửi thông tin đến khi hệ thống cấp phát Token và gán quyền hạn.

[Constraints & Edge Cases]
Tài liệu của bạn bắt buộc phải đặc tả chi tiết, rõ ràng cơ chế kiểm soát xử lý và thông điệp lỗi (Error Messages/HTTP Status Codes) cho 3 trường hợp ngoại lệ (Edge Cases) sau đây:
1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp: Hệ thống phải tự động kích hoạt cơ chế phòng vệ chống tấn công Brute-Force (ví dụ: Khóa tài khoản tạm thời trong 30 phút, ghi vết log bảo mật, gửi cảnh báo về email).
2. Token JWT hết hạn (Expired) trong lúc phiên làm việc đang diễn ra: Đặc tả quy trình luồng xử lý (ví dụ: Sử dụng Refresh Token để cấp lại Access Token ngầm định không làm gián đoạn người dùng, hoặc bắt buộc tái đăng nhập an toàn nếu cả hai token đều hết hạn).
3. Tài khoản người dùng đang ở trạng thái khóa (Inactive/Banned) nhưng cố tình đăng nhập: Hệ thống phải chặn ngay từ tầng xác thực đầu tiên, từ chối cấp Token và trả về thông báo lỗi thân thiện nhưng không làm lộ lý do bảo mật sâu.

[Format]
Trình bày tài liệu cấu trúc Markdown chuyên nghiệp, phân cấp rõ ràng gồm: 
- Mã chức năng (Mã UC/FR ID)
- Mô tả chức năng tổng quan
- Tiền điều kiện (Pre-conditions)
- Luồng xử lý chính (Main Flow)
- Luồng ngoại lệ chi tiết cho 3 lỗi biên trên (Alternative/Exception Flows)


# ĐẶC TẢ YÊU CẦU CHỨC NĂNG: MODULE AUTHENTICATION - SHOP AI

---

## 1. THÔNG TIN CHUNG
* **Mã chức năng:** FR-AUTH-001
* **Tên chức năng:** Đăng nhập hệ thống & Phân quyền người dùng (Sign In & RBAC Integration)
* **Mức độ ưu tiên:** Tối cao (Critical)
* **Mô tả tổng quan:** Xác thực danh tính người dùng qua cặp thông tin Credentials (Username/Password), cấp phát cặp mã token bảo mật (Access Token, Refresh Token) và thiết lập quyền hạn truy cập dựa trên mô hình RBAC.

---

## 2. CÁC THÀNH PHẦN LUỒNG NGHIỆP VỤ

### 2.1. Tiền điều kiện (Pre-conditions)
* Người dùng đã có tài khoản hợp lệ trên hệ thống Shop AI.
* Tài khoản của người dùng phải ở trạng thái hoạt động (`ACTIVE`).

### 2.2. Luồng xử lý chính (Main Flow)
1. **Bước 1:** Người dùng truy cập trang đăng nhập, điền đầy đủ `Username` và `Password` rồi nhấn nút "Đăng nhập".
2. **Bước 2:** Hệ thống tiếp nhận Request, kiểm tra định dạng và thực hiện giải mã (nếu có).
3. **Bước 3:** Hệ thống truy vấn Database để kiểm tra sự tồn tại của `Username` và đối chiếu mật khẩu đã được băm (hashing).
4. **Bước 4:** Hệ thống xác thực thông tin chính xác, tiến hành truy vấn danh sách các vai trò (`Roles`) và quyền hạn (`Permissions`) được gán cho User đó theo mô hình RBAC.
5. **Bước 5:** Hệ thống sinh mã JWT Access Token (chứa thông tin Claims về User ID, Roles, Permissions; thời gian hết hạn 15 phút) và một mã Refresh Token (thời gian hết hạn 7 ngày, lưu trữ an toàn dưới Database/Redis).
6. **Bước 6:** Hệ thống thiết lập Access Token vào HTTP-Only Cookie hoặc trả về Body Response an toàn. Chuyển hướng người dùng về trang giao diện tương ứng với vai trò của họ.

---

## 3. ĐẶC TẢ CHI TIẾT CÁC LUỒNG NGOẠI LỆ (EXCEPTION FLOWS)

### 🚨 Luồng ngoại lệ 3.1: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp (Brute-Force Protection)
* **Điều kiện kích hoạt:** Biến đếm số lần đăng nhập sai (`failed_login_attempts`) của một tài khoản đạt ngưỡng $\ge 5$ trong vòng 10 phút.
* **Hành vi hệ thống:**
    1. Hệ thống lập tức thay đổi thuộc tính trạng thái tài khoản sang `TEMPORARY_LOCKED`.
    2. Thiết lập thời gian khóa tự động là **30 phút**.
    3. Trả về mã lỗi **HTTP 423 Locked** kèm theo thông báo JSON thân thiện ở Frontend: `{"error": "ACCOUNT_LOCKED", "message": "Tài khoản của bạn đã bị tạm khóa 30 phút do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau hoặc khôi phục mật khẩu."}`.
    4. Hệ thống ghi vết nhật ký hệ thống (Security Audit Log) mức độ `CRITICAL` kèm địa chỉ IP của Request.
    5. Phát đi một Event bất đồng bộ lệnh cho Mail Server gửi một thư cảnh báo bảo mật tới Email của chủ tài khoản để thông báo về hành vi đăng nhập bất thường.

### 🚨 Luồng ngoại lệ 3.2: Token JWT hết hạn trong lúc phiên làm việc đang diễn ra (Token Expiration Flow)
* **Điều kiện kích hoạt:** Hệ thống Gateway/Filter phát hiện Access Token đính kèm trong Request có thời gian tồn tại vượt quá thời hạn cho phép (`ExpiredJwtException`).
* **Hành vi hệ thống:**
    1. Hệ thống không làm sập giao diện người dùng, không đẩy người dùng ra trang Login ngay lập tức. Gateway chặn request và kiểm tra mã `RefreshToken` hợp lệ gửi kèm.
    2. **Kịch bản A (Refresh Token còn hạn):** Hệ thống thực hiện kiểm tra đối sánh Refresh Token dưới kho lưu trữ Redis. Nếu trùng khớp và còn hạn, hệ thống tự động sinh một `Access Token` mới với thời hạn 15 phút mới, đính kèm vào Header của Response trả về cho Frontend, đồng thời cho phép Request hiện tại đi tiếp vào Service đích (**Silent Refresh**). Người dùng không cảm thấy bất kỳ sự gián đoạn nào.
    3. **Kịch bản B (Refresh Token cũng hết hạn):** Hệ thống hủy toàn bộ phiên làm việc (Clear Security Context), trả về mã lỗi **HTTP 401 Unauthorized** với thông báo: `{"error": "SESSION_EXPIRED", "message": "Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại để bảo mật thông tin."}`. Frontend tiếp nhận mã này và chuyển hướng người dùng về trang đăng nhập chính.

### 🚨 Luồng ngoại lệ 3.3: Tài khoản ở trạng thái khóa (Inactive/Banned) cố tình đăng nhập
* **Điều kiện kích hoạt:** Hệ thống đối chiếu thông tin xác thực chính xác, nhưng thuộc tính trạng thái (`status`) của tài khoản trong Database mang giá trị `INACTIVE` hoặc `BANNED`.
* **Hành vi hệ thống:**
    1. Hệ thống lập tức ngắt luồng xử lý, từ chối sinh mã Token mã hóa JWT.
    2. Để đảm bảo an toàn thông tin và chống dò đoán danh tính, hệ thống **không** trả về lý do cụ thể là "Tài khoản bị ban do vi phạm điều khoản". Thay vào đó, trả về mã lỗi **HTTP 403 Forbidden** cùng thông báo JSON: `{"error": "ACCESS_DENIED", "message": "Tài khoản hiện không có quyền truy cập hệ thống. Vui lòng liên hệ bộ phận Chăm sóc khách hàng để được hỗ trợ."}`.
    3. Ghi vết log hệ thống để kiểm toán nội bộ.
```