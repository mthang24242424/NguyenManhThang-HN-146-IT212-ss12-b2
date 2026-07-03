# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## TÍNH NĂNG ĐỊNH DANH ĐIỆN TỬ (eKYC) - NGÂN HÀNG ABC BANK
### Chuẩn IEEE 830-1998 (Phiên bản Banking Compliance)

---

## PHẦN 1: INTRODUCTION (GIỚI THIỆU CHUNG)

### 1.1 Purpose (Mục đích tài liệu)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này được xây dựng nhằm định nghĩa chi tiết các yêu cầu chức năng, phi chức năng, quy tắc nghiệp vụ và sơ đồ thiết kế cho tính năng Định danh điện tử (eKYC) trên ứng dụng Mobile Banking của Ngân hàng TMCP ABC (ABC Bank).
Tài liệu này là cơ sở kỹ thuật chính thống phục vụ cho:
* Đội ngũ phát triển phần mềm (Backend, Frontend, AI/OCR Engineers) thiết kế hệ thống.
* Đội ngũ đảm bảo chất lượng (QA/QC) xây dựng kịch bản kiểm thử (Test Cases, Integration Tests).
* Đội ngũ kiểm soát rủi ro và tuân thủ (Compliance & Risk Team) của ngân hàng thẩm định quy trình.

### 1.2 Scope (Phạm vi hệ thống eKYC)
Hệ thống eKYC là một phân hệ cốt lõi trong quy trình chuyển đổi số của ABC Bank, hỗ trợ khách hàng cá nhân mở tài khoản trực tuyến từ xa mà không cần trực tiếp đến phòng giao dịch.
Phạm vi hệ thống bao gồm:
* **Đăng ký thông tin:** Thu thập thông tin định danh cơ bản của khách hàng (Email, SĐT).
* **Công nghệ OCR (Optical Character Recognition):** Tải lên và tự động trích xuất thông tin từ ảnh chụp Căn cước công dân (CCCD) gắn chip/Chứng minh nhân dân (CMND) của Việt Nam.
* **Xác thực sinh trắc học (Liveness Check & Face Matching):** Chụp ảnh Selfie động, kiểm tra người thật và đối khớp khuôn mặt với ảnh trên giấy tờ tùy thân.
* **Quyết định Kích hoạt:** Tự động đối chiếu cơ sở dữ liệu danh sách đen (Blacklist) của ngân hàng và đưa ra quyết định kích hoạt tài khoản tự động hoặc chuyển kiểm duyệt thủ công.

### 1.3 Definitions & Acronyms (Các thuật ngữ và từ viết tắt)
* **eKYC (electronic Know Your Customer):** Quy trình định danh khách hàng bằng phương thức điện tử từ xa.
* **OCR (Optical Character Recognition):** Công nghệ nhận dạng ký tự quang học, chuyển đổi hình ảnh chữ viết trên giấy tờ tùy thân thành văn bản số.
* **Liveness Check (Kiểm tra thực thể sống):** Công nghệ sinh trắc học kiểm tra xem hình ảnh/video selfie thu được là từ một người thực đang thao tác trực tiếp tại thời điểm đó, chứ không phải hình ảnh chụp lại, video phát lại hoặc mô hình giả mạo.
* **Face Matching (Đối khớp khuôn mặt):** Thuật toán so sánh đặc điểm sinh trắc học giữa ảnh selfie của khách hàng và ảnh chân dung trên CCCD để tính điểm tương đồng (Confidence Score).
* **Blacklist (Danh sách đen):** Danh sách các cá nhân có rủi ro cao, gian lận tài chính, rửa tiền hoặc thuộc diện cấm mở tài khoản theo quy định pháp luật.
* **AML (Anti-Money Laundering):** Quy trình và luật phòng chống rửa tiền.
* **PEP (Politically Exposed Persons):** Cá nhân có ảnh hưởng chính trị.

---

## PHẦN 2: OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

### 2.1 Product Perspective (Góc nhìn sản phẩm)
Tính năng eKYC được tích hợp trực tiếp vào ứng dụng ABC Bank Mobile Banking (chạy trên iOS và Android). Hệ thống eKYC đóng vai trò là một service xử lý trung gian giao tiếp với các hệ thống nội bộ của ngân hàng và các đối tác bên ngoài:

```
[Mobile App] 
     │ (HTTPS / REST API)
     ▼
[API Gateway] ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
     │                            │ (Xác thực tài khoản)
     ▼                            ▼
[eKYC Microservice] ───► [Core Banking System]
     │ (gọi API)
     ├───► [AI OCR & Liveness Engines] (Nhận dạng & Xác thực)
     ├───► [National Citizen DB] (Cơ sở dữ liệu Quốc gia - nếu tích hợp)
     └───► [Internal Blacklist / AML DB] (Quản lý rủi ro)
```

### 2.2 User Classes and Characteristics (Đặc điểm người dùng)
Hệ thống phục vụ các nhóm người dùng chính sau:
1. **Khách hàng cá nhân (End User - Customer):** Người dùng có nhu cầu đăng ký mở tài khoản ngân hàng từ xa. Họ yêu cầu giao diện đơn giản, hướng dẫn chụp ảnh rõ ràng, tốc độ phản hồi nhanh và bảo mật thông tin cá nhân cao.
2. **Kiểm soát viên (Bank Operator / Risk Officer):** Nhân viên phòng Quản lý rủi ro hoặc Vận hành của ABC Bank. Họ sử dụng cổng Admin Portal nội bộ để xem xét, phê duyệt thủ công các đơn đăng ký eKYC bị hệ thống đưa vào diện nghi vấn (điểm tin cậy trung bình, ảnh mờ, cảnh báo giả mạo mức độ nhẹ).
3. **Quản trị viên hệ thống (System Admin):** Cấu hình các tham số ngưỡng đối khớp (Thresholds), quản lý danh sách đen và giám sát sức khỏe của hệ thống API.

### 2.3 Constraints (Các giới hạn và ràng buộc)

#### 2.3.1 Ràng buộc Pháp lý & Tuân thủ tại Việt Nam
* **Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân:** Ngân hàng phải có sự đồng ý rõ ràng của khách hàng trước khi thu thập, xử lý và lưu trữ dữ liệu sinh trắc học và thông tin CCCD. Tuyệt đối không chia sẻ dữ liệu này cho bên thứ ba khi chưa được sự cho phép.
* **Luật Phòng, chống rửa tiền (AML):** Quy trình eKYC phải lọc danh sách PEPs và Blacklist của ngân hàng để ngăn chặn tội phạm mở tài khoản ảo.
* **Thông tư hướng dẫn của Ngân hàng Nhà nước Việt Nam (NHNN):** Quy định giới hạn hạn mức giao dịch đối với tài khoản mở bằng eKYC (ví dụ: tối đa 100 triệu đồng/tháng nếu không gặp mặt trực tiếp để xác minh lại) và yêu cầu lưu trữ lịch sử video/ảnh định danh đầy đủ.

#### 2.3.2 Ràng buộc Công nghệ
* **Chất lượng Camera thiết bị di động:** Hệ thống phụ thuộc vào chất lượng camera của người dùng. Trong điều kiện thiếu sáng hoặc camera độ phân giải thấp, tỷ lệ OCR lỗi hoặc Liveness check thất bại sẽ tăng lên.
* **Tốc độ đường truyền mạng:** Người dùng sử dụng 3G/4G yếu có thể gặp khó khăn khi tải lên ảnh CCCD (mặt trước/mặt sau) dung lượng cao và video selfie động.

---

## PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

### 3.1 Module 1: Đăng ký thông tin tài khoản (Account Registration)
* **Yêu cầu chức năng:**
  * Khách hàng nhập các thông tin ban đầu: Số điện thoại di động và Địa chỉ Email.
  * Hệ thống thực hiện gửi mã OTP (One-Time Password) qua SMS/Email để xác thực quyền sở hữu thiết bị của khách hàng.
  * Khách hàng nhập OTP chính xác để chuyển sang bước định danh tiếp theo.
* **Quy tắc xác thực (Validation Rules):**
  * Số điện thoại phải đúng định dạng số điện thoại Việt Nam (10 chữ số, bắt đầu bằng đầu số hợp lệ của các nhà mạng).
  * Email phải đúng định dạng chuẩn RFC 5322.

### 3.2 Module 2: Upload & Đọc CCCD (OCR Engine)
* **Yêu cầu chức năng:**
  * Hệ thống yêu cầu quyền truy cập camera trên thiết bị di động.
  * Hướng dẫn người dùng đặt CCCD nằm trọn trong khung hình vẽ sẵn trên màn hình ứng dụng.
  * Chụp và tải lên 2 ảnh: Mặt trước và Mặt sau của CCCD gắn chip (hoặc CMND 12 số).
  * Công nghệ AI OCR tự động trích xuất các trường thông tin:
    * *Họ và tên* (Full Name)
    * *Số căn cước công dân* (ID Number)
    * *Ngày sinh* (Date of Birth)
    * *Giới tính* (Gender)
    * *Quốc tịch* (Nationality)
    * *Quê quán* (Place of Origin)
    * *Nơi thường trú* (Place of Residence)
    * *Ngày hết hạn* (Expiry Date)
* **Quy tắc Nghiệp vụ (Business Rules) & Xử lý lỗi:**
  * **Kiểm tra tính hợp lệ của ảnh:** Hệ thống tự động từ chối ảnh chụp bị mất góc, mờ, lóa sáng quá mức, hoặc ảnh chụp lại từ màn hình thiết bị khác (Screen re-photography check).
  * **Kiểm tra tính hợp lệ của giấy tờ:** Ngày hết hạn của CCCD phải lớn hơn ngày hiện tại (CCCD còn hạn sử dụng).
  * Khách hàng được quyền kiểm tra và chỉnh sửa lại các thông tin được OCR nhận diện sai trước khi nhấn xác nhận (trừ trường Số CCCD và Họ tên để tránh sửa đổi gian lận).

### 3.3 Module 3: Xác thực khuôn mặt (Liveness Check & Face Matching)
* **Yêu cầu chức năng:**
  * **Liveness Check (Chống giả mạo sinh trắc học):**
    * Ứng dụng yêu cầu người dùng đưa khuôn mặt vào vòng tròn camera trước.
    * Hệ thống yêu cầu người dùng thực hiện một chuỗi thao tác ngẫu nhiên (chớp mắt, quay đầu nhẹ sang trái/phải, mỉm cười) trong vòng 5 giây.
    * Thuật toán AI phân tích hình ảnh chuyển động để đảm bảo đây là người thật, loại bỏ trường hợp đưa ảnh in tĩnh hoặc đưa video có sẵn trước camera.
  * **Face Matching (Đối khớp khuôn mặt):**
    * Hệ thống thực hiện cắt (crop) ảnh chân dung từ ảnh CCCD mặt trước thu được ở Module 2.
    * So sánh các vector đặc trưng sinh trắc học giữa ảnh selfie Liveness và ảnh chân dung trên CCCD.
    * Tính toán **Face Matching Score** (Thang điểm từ 0% đến 100%).

### 3.4 Module 4: Quyết định Kích hoạt tài khoản (Account Activation)
Hệ thống tự động điều phối quy trình phê duyệt dựa trên điểm số đối khớp khuôn mặt và kết quả đối soát dữ liệu phòng chống rửa tiền (AML)/Danh sách đen (Blacklist):

| Điểm đối khớp (Score) | Kiểm tra Blacklist | Hợp lệ giấy tờ (OCR) | Quyết định hệ thống (Action) |
|---|---|---|---|
| **>= 85%** | Không trùng | Hợp lệ, không cảnh báo | **Tự động kích hoạt tài khoản (Auto-Activation):** Tạo số tài khoản thanh toán mới tại Core Banking và gửi SMS/Email chúc mừng kèm thông tin tài khoản cho khách hàng. |
| **70% -> 84.9%** | Không trùng | Hợp lệ hoặc cảnh báo nhẹ | **Chờ duyệt thủ công (Manual Approval):** Đưa hồ sơ eKYC lên Admin Portal để Kiểm soát viên (Bank Operator) xem xét bằng mắt thường. |
| **< 70%** | Bất kỳ | Bất kỳ | **Từ chối kích hoạt tự động (Rejected):** Thông báo lỗi đối khớp khuôn mặt không thành công và yêu cầu khách hàng thực hiện lại hoặc ra quầy giao dịch. |
| **Bất kỳ** | Trùng khớp | Bất kỳ | **Từ chối kích hoạt & Cảnh báo bảo mật:** Đưa thông tin vào hệ thống theo dõi gian lận, hiển thị thông báo chung về việc mở tài khoản chưa thành công. |

---

## PHẦN 4: NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

### 4.1 Security & Compliance (Bảo mật dữ liệu và tuân thủ)
* **Mã hóa dữ liệu:** 
  * Toàn bộ dữ liệu truyền tải giữa Mobile App, API Gateway và Backend Services phải được mã hóa qua giao thức **TLS 1.3** (HTTPS).
  * Thông tin nhạy cảm của khách hàng (Số CCCD, Họ tên, Email, SĐT) lưu trong Cơ sở dữ liệu phải được mã hóa ở mức cột bằng thuật toán **AES-256** với khóa mã hóa quản lý tập trung (KMS).
* **Bảo vệ dữ liệu sinh trắc học:** 
  * Hệ thống không được lưu trữ ảnh gốc selfie sau khi quy trình eKYC hoàn tất (trừ trường hợp yêu cầu lưu trữ hồ sơ theo quy định của NHNN nhưng phải lưu trong vùng lưu trữ tuyệt mật biệt lập).
  * Ảnh selfie phải được chuyển đổi thành các vector số đặc trưng đại diện khuôn mặt (Face Vectors/Embeddings) không thể dịch ngược lại thành ảnh gốc để so khớp.
* **Tuân thủ quy định:** Hệ thống tuân thủ Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân và tiêu chuẩn an toàn bảo mật PCI-DSS cho các module tích hợp thanh toán.

### 4.2 Performance (Hiệu năng vận hành)
* **SLA Phản hồi API (API Response Latency):**
  * Thời gian xử lý của API OCR trích xuất thông tin giấy tờ: `< 2.0 giây` với tệp ảnh dung lượng thông thường dưới 5MB.
  * Thời gian xử lý của API Liveness Check & Face Matching đối khớp sinh trắc học: `< 3.0 giây`.
  * Tổng thời gian từ lúc khách hàng nhấn nút gửi hồ sơ đến khi nhận được kết quả (tự động kích hoạt hoặc chờ duyệt) phải dưới `10 giây`.
* **Khả năng chịu tải (Throughput):** Hệ thống chịu tải tối thiểu `500 giao dịch eKYC đồng thời` (Transactions Per Second - TPS) vào các khung giờ cao điểm mà không phát sinh lỗi nghẽn dịch vụ.

### 4.3 Availability (Tính sẵn sàng của hệ thống)
* Hệ thống eKYC phải đảm bảo tính sẵn sàng hoạt động 24/7/365.
* Chỉ số sẵn sàng dịch vụ tối thiểu: **Uptime đạt 99.9%**.
* Thời gian bảo trì hệ thống (Maintenance Window) định kỳ phải được lên lịch vào các giờ thấp điểm (từ 01:00 AM đến 03:00 AM Chủ Nhật) và phải thông báo trước cho khách hàng tối thiểu 3 ngày.

---

## PHẦN 5: VISUAL DIAGRAM (SƠ ĐỒ TRỰC QUAN)

### 5.1 Use Case Diagram (Sơ đồ Use Case)
Mô tả luồng tương tác của các tác nhân (Khách hàng, Hệ thống eKYC ABC Bank, Kiểm soát viên) đối với các tính năng của hệ thống.

```mermaid
graph TD
    subgraph Tác nhân
        Customer[Khách hàng]
        System[Hệ thống eKYC ABC Bank]
        Operator[Kiểm soát viên Bank]
    end

    subgraph Tính năng eKYC
        UC1[Đăng ký thông tin tài khoản]
        UC2[Tải lên ảnh CCCD mặt trước/sau]
        UC3[Trích xuất thông tin OCR]
        UC4[Chụp ảnh chân dung Selfie]
        UC5[Xác thực khuôn mặt & Liveness Check]
        UC6[Đối khớp khuôn mặt Face Matching]
        UC7[Tự động kích hoạt tài khoản]
        UC8[Duyệt phê duyệt thủ công]
    end

    Customer --> UC1
    Customer --> UC2
    Customer --> UC4

    UC3 --> System
    UC5 --> System
    UC6 --> System
    UC7 --> System

    Operator --> UC8

    UC2 -.->|include| UC3
    UC4 -.->|include| UC5
    UC5 -.->|include| UC6
    UC6 -.->|include| UC7
    UC8 -.->|extends| UC7
```

### 5.2 Activity Diagram (Sơ đồ Hoạt động quy trình eKYC)
Minh họa luồng nghiệp vụ chi tiết của quá trình thực hiện định danh khách hàng trực tuyến từ xa tại ABC Bank.

```mermaid
stateDiagram-v2
    [*] --> NhapThongTin: 1. Đăng ký thông tin (Email, SĐT, Mật khẩu)
    NhapThongTin --> TảiAnhCCCD: 2. Tải lên/Chụp ảnh CCCD (Mặt trước & Mặt sau)
    TảiAnhCCCD --> XuLyOCR: 3. Hệ thống thực hiện trích xuất OCR
    
    state XuLyOCR {
        [*] --> KiemTraGiayTo: Kiểm tra ảnh CCCD (Mờ, Lóa, Giả mạo?)
        KiemTraGiayTo --> HopLe: Thành công
        KiemTraGiayTo --> KhongHopLe: Thất bại (Ảnh lỗi/Giả mạo)
    }
    
    XuLyOCR --> YeuCauChupLaiCCCD: Trạng thái KhongHopLe
    YeuCauChupLaiCCCD --> TảiAnhCCCD
    
    XuLyOCR --> ChupAnhSelfie: Trạng thái HopLe
    ChupAnhSelfie --> LivenessCheck: 4. Chụp ảnh Selfie động (Liveness Check)
    
    state LivenessCheck {
        [*] --> CheckRealPerson: Kiểm tra người thật (Chớp mắt, Quay đầu)
        CheckRealPerson --> Real: Người thật
        CheckRealPerson --> Fake: Giả mạo (Ảnh chụp lại, video)
    }
    
    LivenessCheck --> YeuCauSelfieLai: Trạng thái Fake
    YeuCauSelfieLai --> ChupAnhSelfie
    
    LivenessCheck --> FaceMatching: Trạng thái Real
    FaceMatching --> SoSanhKhuonMat: 5. So khớp khuôn mặt Selfie với ảnh CCCD
    
    state SoSanhKhuonMat {
        [*] --> TinhDiemMatch: Điểm đối khớp (Score)
        TinhDiemMatch --> Tren85: Score >= 85%
        TinhDiemMatch --> Tu70Den85: 70% <= Score < 85%
        TinhDiemMatch --> Duoi70: Score < 70%
    }
    
    SoSanhKhuonMat --> TuDongKichHoat: Trạng thái Tren85 (và không thuộc Blacklist)
    SoSanhKhuonMat --> ChoDuyetThuCong: Trạng thái Tu70Den85 (hoặc có cảnh báo nhẹ)
    SoSanhKhuonMat --> TuChoiKichHoat: Trạng thái Duoi70 (hoặc trùng Blacklist)
    
    ChoDuyetThuCong --> KiemSoatVienDuyet: 6. Kiểm soát viên xem xét hồ sơ
    KiemSoatVienDuyet --> TuDongKichHoat: Phê duyệt thành công
    KiemSoatVienDuyet --> TuChoiKichHoat: Bị từ chối
    
    TuDongKichHoat --> [*]: Kích hoạt tài khoản & Gửi SMS/Email thông báo
    TuChoiKichHoat --> [*]: Thông báo từ chối eKYC
```
