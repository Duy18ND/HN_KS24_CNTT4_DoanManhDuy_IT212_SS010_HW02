# BÀI 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

### 1. Nội dung Prompt tối ưu thiết kế (Áp dụng cấu trúc 5 thành phần)

```text
[Vai trò] Hãy đóng vai trò là một Senior Business Analyst kiêm System Architect chuyên nghiệp.
[Mục tiêu] Nhiệm vụ của bạn là viết tài liệu Đặc tả Yêu cầu Chức năng (Functional Requirements) cho module Đăng nhập (Authentication) của dự án Shop AI.
[Bối cảnh] Dự án "Shop AI" hiện đang sử dụng cơ chế xác thực bằng chuẩn JWT (JSON Web Token) và phân quyền theo mô hình RBAC (Role-Based Access Control).
[Ràng buộc] Tài liệu đặc tả bắt buộc phải xử lý triệt để (mô tả rõ logic nghiệp vụ và phản hồi của hệ thống) đối với 3 trường hợp ngoại lệ (Edge Cases) sau:
1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra trên giao diện.
3. Tài khoản người dùng đang ở trạng thái bị khóa (Inactive) nhưng cố tình thực hiện hành động đăng nhập.
[Định dạng] Trình bày dưới dạng tài liệu SRS chuyên nghiệp (gồm: Tên chức năng, Tiền điều kiện, Luồng xử lý chính, Luồng ngoại lệ & Xử lý biên). Toàn bộ nội dung trả về phải nằm gọn trong một khối code markdown.
```

---

### 2. Tài liệu Functional Requirements do AI sinh ra (Minh chứng chạy thực tế)

```markdown
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)
## Module: Authentication (Đăng nhập)
## Hệ thống: Shop AI (Công nghệ: JWT, RBAC)

### 1. Thông tin chung
- **Tên chức năng:** Đăng nhập hệ thống (User Login)
- **Tác nhân (Actor):** Khách hàng, Quản trị viên, Nhân viên (Các Role trong mô hình RBAC)
- **Mục đích:** Xác thực danh tính người dùng và cấp phát JWT token để phân quyền truy cập các tài nguyên bảo mật của hệ thống Shop AI.

### 2. Tiền điều kiện (Pre-conditions)
- Khách hàng/Nhân viên đã đăng ký tài khoản và tồn tại trong cơ sở dữ liệu hệ thống.
- Hệ thống phân quyền (RBAC) đã được thiết lập với các Role (vai trò) tương ứng.

### 3. Luồng xử lý chính (Main Flow)
1. Khách hàng truy cập trang Đăng nhập và nhập thông tin định danh (`email`/`username`) kèm mật khẩu (`password`).
2. Khách hàng nhấn nút "Đăng nhập".
3. Trình duyệt gửi HTTP POST request chứa thông tin đăng nhập đến API `/api/v1/auth/login`.
4. Hệ thống mã hóa mật khẩu gửi lên và so khớp với mật khẩu trong cơ sở dữ liệu.
5. Khi xác thực thành công, hệ thống khởi tạo và trả về một `Access Token` (chuẩn JWT) cùng với một `Refresh Token`. Cấu trúc JWT Payload đính kèm ID người dùng và tập hợp quyền (roles) của họ.
6. Frontend lưu trữ JWT một cách an toàn và chuyển hướng người dùng đến trang chủ/trang quản trị tương ứng với phân quyền.

### 4. Luồng ngoại lệ và Xử lý biên (Exception Flow & Edge Cases)

#### Ngoại lệ 1: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp
- **Trigger:** Cơ chế Rate Limiting / Attempt Counter phát hiện số lần gọi API đăng nhập thất bại do sai mật khẩu chạm ngưỡng 5 lần đối với cùng một định danh.
- **Hành động hệ thống:** Ngay tại lần sai thứ 5, hệ thống sẽ **tạm khóa tài khoản** trong một khoảng thời gian cấu hình trước (ví dụ: 15 phút), hoặc yêu cầu giải mã reCAPTCHA ở các lần thử tiếp theo. Các request đăng nhập trong thời gian khóa sẽ bị từ chối ngay cả khi nhập đúng mật khẩu.
- **Phản hồi hệ thống (API Response):** Trả về mã lỗi `HTTP 429 Too Many Requests` hoặc `HTTP 423 Locked` kèm thông báo: *"Tài khoản của bạn đã bị tạm khóa do nhập sai mật khẩu quá 5 lần. Vui lòng thử lại sau 15 phút hoặc chọn Quên mật khẩu."*

#### Ngoại lệ 2: Token JWT hết hạn (expired) trong phiên làm việc
- **Trigger:** Người dùng đang thao tác trên giao diện và gọi một API nghiệp vụ bất kỳ. Hệ thống phân giải Access Token và phát hiện thời gian hết hạn (trường `exp` trong payload) đã qua trong quá khứ.
- **Hành động hệ thống:** Backend từ chối request. Ở phía Frontend, một Interceptor sẽ bắt lỗi này, tự động kích hoạt tiến trình chạy ngầm (Silent API Call) gửi `Refresh Token` lên endpoint `/api/v1/auth/refresh` để xin cấp lại `Access Token` mới. Nếu cấp lại thành công, request cũ được tự động gửi lại. Nếu `Refresh Token` cũng đã hết hạn, hệ thống ép buộc người dùng đăng xuất (Force Logout).
- **Phản hồi hệ thống (API Response):** Trả về mã lỗi `HTTP 401 Unauthorized` kèm message: *"Token has expired"*.

#### Ngoại lệ 3: Tài khoản bị khóa (Inactive) cố tình đăng nhập
- **Trigger:** Tác nhân gửi request đăng nhập bằng một tài khoản có trạng thái (status) là `INACTIVE` (bị khóa bởi admin) với thông tin mật khẩu hoàn toàn chính xác.
- **Hành động hệ thống:** Ở bước xác thực thông tin (Bước 4 của Main Flow), trước khi tiến hành ký phát JWT, hệ thống kiểm tra thuộc tính trạng thái. Do trạng thái là `INACTIVE`, quá trình xác thực bị ngắt ngay lập tức, không có token nào được sinh ra.
- **Phản hồi hệ thống (API Response):** Trả về mã lỗi `HTTP 403 Forbidden` kèm thông báo: *"Tài khoản của bạn đã bị ngưng hoạt động. Vui lòng liên hệ Bộ phận Chăm sóc khách hàng hoặc Quản trị viên để được hỗ trợ."*
```
