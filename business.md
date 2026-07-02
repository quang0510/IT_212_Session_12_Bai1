# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ: HỆ THỐNG eKYC ABC BANK

**Người thực hiện:** Senior Business Analyst (AI)
**Dự án:** Số hóa quy trình mở tài khoản trực tuyến (eKYC) - ABC Bank
**Mục tiêu:** Zero manual operation

---

## 1. Phân tích hệ thống (System Analysis)

### 1.1 Actors (Các tác nhân tham gia hệ thống)
*   **Khách hàng (Customer):** Người dùng cuối thực hiện tải app và thao tác mở tài khoản.
*   **Hệ thống eKYC (eKYC Engine):** Module thực hiện bóc tách dữ liệu (OCR), kiểm tra thực thể sống (Liveness check) và đối chiếu khuôn mặt (Face Matching).
*   **Hệ thống Core Banking:** Hệ thống lõi của ngân hàng chịu trách nhiệm tạo tài khoản mới và lưu trữ thông tin tài chính của khách hàng.
*   **Hệ thống Cơ sở dữ liệu quốc gia về dân cư (Optional):** Cổng kết nối (API) để kiểm tra chéo tính hợp lệ của CCCD (nếu có).

### 1.2 Business Flow (Luồng nghiệp vụ)
1.  **Tải ứng dụng & Bắt đầu:** Khách hàng tải ứng dụng ABC Bank và chọn "Mở tài khoản mới".
2.  **Xác thực số điện thoại:** Khách hàng nhập số điện thoại, hệ thống gửi OTP và khách hàng xác thực.
3.  **Thu thập giấy tờ tùy thân:** Khách hàng chụp ảnh mặt trước và mặt sau của CCCD/CMND.
4.  **Trích xuất thông tin (OCR):** Hệ thống eKYC xử lý ảnh chụp, trích xuất các thông tin văn bản (Họ tên, Ngày sinh, Số CCCD, Địa chỉ...) và trả về màn hình cho khách hàng kiểm tra.
5.  **Xác thực thực thể sống (Liveness Check):** Khách hàng quay video khuôn mặt theo hướng dẫn (quay trái, phải, chớp mắt, hoặc 3D quét).
6.  **Đối chiếu khuôn mặt (Face Matching):** Hệ thống so sánh khuôn mặt thực tế với ảnh chân dung trên CCCD.
7.  **Kiểm tra tính hợp lệ & Rủi ro:** Hệ thống đối chiếu dữ liệu nội bộ (Blacklist) và quy tắc nghiệp vụ (độ tuổi, tính trùng lặp tài khoản).
8.  **Tạo tài khoản tự động:** Nếu tất cả dữ liệu hợp lệ (Pass), Core Banking tự động sinh số tài khoản.
9.  **Hoàn tất:** Trả thông tin số tài khoản và thông tin đăng nhập (mật khẩu cấp lần đầu) cho khách hàng qua SMS/Email và hiển thị trên màn hình App.

### 1.3 Functional Requirements (Yêu cầu chức năng)
*   **FR01 - Đăng ký/Xác thực số điện thoại:** Hệ thống phải cho phép người dùng nhập số điện thoại và xác thực bằng mã OTP.
*   **FR02 - Chụp ảnh giấy tờ:** Ứng dụng phải tích hợp camera có khung căn lề để người dùng chụp rõ nét 2 mặt CCCD.
*   **FR03 - Nhận dạng ký tự quang học (OCR):** Hệ thống phải trích xuất chính xác ít nhất 95% dữ liệu văn bản từ ảnh chụp CCCD.
*   **FR04 - Xác thực thực thể sống (Liveness Check):** Hệ thống phải nhận diện được người thật thao tác, chống giả mạo (Anti-spoofing) qua ảnh in, video phát lại hoặc mặt nạ.
*   **FR05 - Đối chiếu khuôn mặt (Face Matching):** Hệ thống phải so sánh và chấm điểm độ trùng khớp (Matching score) giữa ảnh thật và ảnh trên giấy tờ, với tỷ lệ chấp nhận sai (FAR) < 0.1%.
*   **FR06 - Xác nhận thông tin:** Ứng dụng phải cho phép người dùng kiểm tra và chỉ định chỉnh sửa các thông tin bị lỗi OCR (trong giới hạn cho phép).
*   **FR07 - Tích hợp Core Banking:** Hệ thống gọi API sang Core Banking để khởi tạo Customer ID (CIF) và Số tài khoản (Account Number).
*   **FR08 - Thông báo:** Hệ thống tự động gửi SMS/Email thông báo kết quả mở tài khoản thành công kèm thông tin đăng nhập.

### 1.4 Non-Functional Requirements (Yêu cầu phi chức năng)
*   **NFR01 - Hiệu năng (Performance):** Toàn bộ quy trình eKYC (từ lúc bắt đầu chụp đến khi có kết quả đối chiếu) không vượt quá 30 giây. Khả năng chịu tải đồng thời (Concurrency) đạt 10.000 users.
*   **NFR02 - Bảo mật (Security):** Mọi dữ liệu hình ảnh, video và thông tin cá nhân (PII) truyền trên mạng phải được mã hóa đầu cuối (End-to-End Encryption). Không lưu trữ ảnh/video trực tiếp trên thiết bị (Cache memory) của người dùng.
*   **NFR03 - Tính khả dụng (Availability):** Hệ thống eKYC phải đảm bảo thời gian hoạt động (Uptime) ở mức 99.99%.
*   **NFR04 - Trải nghiệm người dùng (Usability):** Giao diện thiết kế theo chuẩn UI/UX trực quan, hỗ trợ điều hướng rõ ràng cho người dùng ở mọi độ tuổi.

### 1.5 Assumptions & Business Rules (Giả định và Quy tắc nghiệp vụ)
*   **BR01 - Độ tuổi:** Khách hàng phải từ đủ 18 tuổi trở lên (dựa trên ngày sinh trích xuất từ OCR).
*   **BR02 - Tính duy nhất:** Mỗi số điện thoại và mỗi số CCCD chỉ được phép liên kết mở 01 tài khoản tại ngân hàng.
*   **BR03 - Tình trạng giấy tờ:** CCCD phải còn hiệu lực, không bị mờ nhòe, cắt góc hay có dấu hiệu chỉnh sửa (Fake ID detection).
*   **BR04 - Zero Manual Operation Rule:** Bất kỳ trường hợp nào không đạt điểm xác thực tự động (OCR confidence score < 85%, Face matching score < 90%, hoặc Liveness = Fail) hệ thống sẽ **từ chối ngay lập tức (Auto-Reject)** thay vì đẩy về hàng đợi cho Giao dịch viên xử lý thủ công (nhằm bám sát mục tiêu Zero manual operation).

---

## 2. Chuyển đổi Artifacts

### 2.1 Danh sách User Story
*   **US01:** As a *Khách hàng*, I want to *đăng ký bằng số điện thoại và mã OTP* So that *tôi có thể bắt đầu quy trình mở tài khoản một cách an toàn.*
*   **US02:** As a *Khách hàng*, I want to *được hướng dẫn chụp 2 mặt CCCD rõ nét* So that *hệ thống có thể đọc thông tin của tôi dễ dàng nhất.*
*   **US03:** As a *Khách hàng*, I want to *hệ thống tự động điền thông tin từ CCCD vào biểu mẫu* So that *tôi không phải nhập tay thủ công mất thời gian.*
*   **US04:** As a *Khách hàng*, I want to *xác thực khuôn mặt theo hướng dẫn trực quan trên màn hình* So that *ngân hàng biết chắc chắn tôi là chủ nhân của giấy tờ tùy thân.*
*   **US05:** As a *Khách hàng*, I want to *nhận được thông báo có số tài khoản và thông tin đăng nhập ngay sau khi hoàn tất* So that *tôi có thể bắt đầu giao dịch ngân hàng lập tức.*
*   **US06:** As a *Hệ thống*, I want to *tự động từ chối các hồ sơ eKYC không đạt chuẩn* So that *ngân hàng không phải tốn nguồn lực vận hành thủ công (Zero manual operation).*

### 2.2 Danh sách Use Case
*   **UC01: Xác thực số điện thoại**
    *   *Actor:* Khách hàng.
    *   *Mục đích:* Xác thực tính sở hữu của số điện thoại dùng để mở tài khoản.
*   **UC02: Thu thập thông tin giấy tờ (OCR)**
    *   *Actor:* Khách hàng, Hệ thống eKYC.
    *   *Mục đích:* Chụp ảnh, quét văn bản và trích xuất dữ liệu tự động từ thẻ CCCD.
*   **UC03: Xác thực khuôn mặt (Liveness & Face Matching)**
    *   *Actor:* Khách hàng, Hệ thống eKYC.
    *   *Mục đích:* Ngăn chặn gian lận giả mạo khuôn mặt và so khớp ảnh selfie với ảnh chụp trên giấy tờ.
*   **UC04: Kiểm tra điều kiện nghiệp vụ**
    *   *Actor:* Hệ thống eKYC, Hệ thống Core Banking.
    *   *Mục đích:* Kiểm tra độ tuổi, trùng lặp giấy tờ, trùng lặp tài khoản và danh sách đen (Blacklist).
*   **UC05: Khởi tạo tài khoản**
    *   *Actor:* Hệ thống Core Banking.
    *   *Mục đích:* Tự động sinh số CIF và Số tài khoản mới trả về cho khách hàng khi dữ liệu hợp lệ.
