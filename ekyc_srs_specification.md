# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## HỆ THỐNG ĐỊNH DANH ĐIỆN TỬ TỰ ĐỘNG (eKYC) - ABC BANK
### ĐỊNH HƯỚNG: ZERO MANUAL OPERATION (TỰ ĐỘNG HÓA HOÀN TOÀN)

**Mã tài liệu:** ABC-eKYC-SRS-001  
**Phiên bản:** v1.0  
**Ngày lập:** 02/07/2026  
**Trạng thái:** Dự thảo chuyển giao (Dev & QA)  
**Tác giả:** Senior System Analyst (FinTech & Digital Banking)  

---

## 1. INTRODUCTION (GIỚI THIỆU)

### 1.1. Purpose (Mục đích)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu chức năng (Functional Requirements) và phi chức năng (Non-Functional Requirements) cho phân hệ Định danh điện tử tự động (eKYC) thuộc ứng dụng Ngân hàng số ABC Bank. 
Mục đích của tài liệu này là cung cấp một bản thiết kế nghiệp vụ và kỹ thuật chuẩn hóa, rõ ràng để:
* Đội ngũ phát triển (Developers) thiết kế kiến trúc, xây dựng cơ sở dữ liệu và triển khai mã nguồn (API, Mobile App, Back-end Services).
* Đội ngũ kiểm thử (QA/QC) xây dựng kịch bản kiểm thử (Test Cases), tiêu chí nghiệm thu (Acceptance Criteria) và thực hiện kiểm thử tự động/thủ công.
* Ban dự án đánh giá mức độ hoàn thành và nghiệm thu hệ thống.

Tài liệu này tập trung vào mục tiêu **"Zero Manual Operation"** – tối đa hóa tỷ lệ phê duyệt tự động thông qua việc tích hợp NFC CCCD gắn chip, đối chiếu trực tiếp với CSDL Dân cư Quốc gia (C06 - Bộ Công an) và đánh giá rủi ro thời gian thực, giảm thiểu sự can thiệp thủ công của Kiểm soát viên Back-office xuống dưới 2%.

### 1.2. Scope (Phạm vi)
Phân hệ eKYC là cổng đăng ký đầu vào (Onboarding Gateway) của ABC Bank, bao gồm các thành phần sau nằm trong phạm vi phát triển:
* **Mobile App Client (iOS/Android):** Giao diện tương tác người dùng, tích hợp các bộ SDK chụp ảnh CCCD (Auto-capture), đọc thẻ chip qua kết nối NFC, và quét sinh trắc học khuôn mặt chống giả mạo (Liveness Check).
* **eKYC Backend Services:** Hệ thống điều phối luồng (Orchestrator), xử lý ảnh OCR, xác thực chữ ký số NFC (Passive Authentication), đánh giá rủi ro chống gian lận (Fraud & Risk Scoring) và kết nối với các đối tác.
* **Integrations (Tích hợp ngoại vi):**
  * Kết nối CSDL Dân cư Quốc gia (C06 - Bộ Công an) để đối chiếu thông tin và sinh trắc học.
  * Tích hợp Core Banking System (CBS) để tự động mở CIF, số tài khoản thanh toán.
  * Tích hợp Card Core System để phát hành thẻ thanh toán phi vật lý (Virtual Card) tự động.
  * Kết nối hệ thống AML/PEP/Blacklist tập trung để rà soát điều kiện pháp lý.
  * Kết nối Notification Service (SMS, Email, Push Notification) gửi OTP và thông tin kích hoạt.
* **eKYC Portal (Operations):** Giao diện Web dành cho Kiểm soát viên Back-office xử lý các hồ sơ ngoại lệ nằm trong nhóm rủi ro trung bình (Borderline cases) hoặc gọi Video KYC.

*Phạm vi ngoài hệ thống:* Tài liệu này không bao gồm các nghiệp vụ phát hành thẻ vật lý tại quầy, quy trình phê duyệt các sản phẩm tín dụng (cho vay, thẻ tín dụng) và các tính năng giao dịch tài chính sau khi đã kích hoạt tài khoản.

### 1.3. Definitions, Acronyms, and Abbreviations (Định nghĩa và Thuật ngữ viết tắt)

| Thuật ngữ | Tên đầy đủ | Định nghĩa / Giải thích |
| :--- | :--- | :--- |
| **eKYC** | Electronic Know Your Customer | Định danh khách hàng điện tử bằng phương thức trực tuyến thông qua công nghệ sinh trắc học và OCR. |
| **NFC** | Near-Field Communication | Công nghệ giao tiếp trường gần, dùng để đọc dữ liệu mã hóa trong chip bảo mật của CCCD gắn chip. |
| **OCR** | Optical Character Recognition | Công nghệ nhận dạng ký tự quang học, trích xuất dữ liệu chữ từ ảnh chụp CCCD. |
| **CBS** | Core Banking System | Hệ thống xử lý giao dịch lõi của ngân hàng (quản lý CIF, số dư, tài khoản). |
| **C06** | C06 - Ministry of Public Security | Cục Cảnh sát quản lý hành chính về trật tự xã hội - Bộ Công an Việt Nam. |
| **AML** | Anti-Money Laundering | Phòng chống rửa tiền theo quy định pháp luật và chuẩn quốc tế. |
| **PEP** | Politically Exposed Persons | Nhóm khách hàng là người có ảnh hưởng chính trị, cần giám sát chặt chẽ theo quy định AML. |
| **PII** | Personally Identifiable Information | Thông tin định danh cá nhân, cần được bảo vệ nghiêm ngặt theo Nghị định 13/2023/NĐ-CP. |
| **FAR** | False Acceptance Rate | Tỷ lệ chấp nhận sai (sinh trắc học nhận diện sai người nhưng vẫn cho qua). |
| **FRR** | False Rejection Rate | Tỷ lệ từ chối sai (sinh trắc học từ chối khách hàng hợp lệ do lỗi góc chụp/ánh sáng). |
| **Liveness** | Liveness Detection | Công nghệ kiểm tra thực thể sống, phát hiện gian lận bằng ảnh in, video phát lại hoặc mặt nạ 3D. |
| **OTP** | One-Time Password | Mật khẩu sử dụng một lần để xác thực giao dịch hoặc đăng ký. |
| **CIF** | Customer Information File | Hồ sơ thông tin định danh duy nhất của khách hàng trên Core Banking. |

### 1.4. References (Tài liệu tham khảo)
* **Luật pháp & Quy chế:**
  * Thông tư số 16/2020/TT-NHNN của Ngân hàng Nhà nước hướng dẫn về mở và sử dụng tài khoản thanh toán bằng phương thức điện tử.
  * Thông tư số 17/2024/TT-NHNN quy định về việc mở và sử dụng tài khoản thanh toán tại tổ chức cung ứng dịch vụ thanh toán (áp dụng kiểm tra sinh trắc học đối chiếu CSDL dân cư quốc gia).
  * Nghị định số 13/2023/NĐ-CP của Chính phủ về Bảo vệ dữ liệu cá nhân.
* **Tài liệu dự án:**
  * Tài liệu Phân tích Yêu cầu Nghiệp vụ (BRD) eKYC ABC Bank v1.0.

### 1.5. Overview (Tổng quan tài liệu)
Các phần tiếp theo của tài liệu bao gồm:
* **Phần 2: Overall Description:** Cung cấp bối cảnh tổng quan của hệ thống eKYC, các lớp người dùng tương tác, và các ràng buộc kỹ thuật cũng như quy định nghiệp vụ cốt lõi.
* **Phần 3: Specific Functional Requirements:** Chi tiết hóa các yêu cầu chức năng cho từng module dưới dạng bảng thông số kỹ thuật (Input, Output, Mô tả chi tiết) phục vụ trực tiếp cho Dev và QA.
* **Phần 4: Non-Functional Requirements:** Các tiêu chuẩn kỹ thuật về hiệu năng, an toàn bảo mật, độ chính xác sinh trắc học và tính sẵn sàng của hệ thống.

---

## 2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

### 2.1. Product Perspective (Bối cảnh sản phẩm)
Hệ thống eKYC là một phân hệ cổng (gateway) nằm trong kiến trúc Ngân hàng số của ABC Bank. Hệ thống tương tác trực tiếp với người dùng qua Mobile App Client, đồng thời đóng vai trò cầu nối tích hợp với các hệ thống trung gian dịch vụ tài chính và CSDL quốc gia.

Sơ đồ ngữ cảnh kết nối hệ thống eKYC:
```
[Mobile App Client] <--- HTTPS (TLS 1.3) ---> [eKYC Backend Services]
                                                       |
     +-----------------+-------------------------------+------------------------+-------------------+
     |                 |                               |                        |                   |
[NFC/OCR Engine]  [Biometrics Engine]  [C06 - Bộ Công an (Xác thực)]  [Fraud & Risk Engine]  [AML/PEP CSDL]
     |                 |                                                        |                   |
     +-----------------+-------------------------------+------------------------+-------------------+
                                                       |
                                            [Enterprise Service Bus]
                                                       |
                        +------------------------------+-------------------------+
                        |                                                        |
            [Core Banking System]                                     [Card Core System]
             (Mở CIF & Tài khoản)                                    (Phát hành Thẻ Virtual)
```

### 2.2. Product Functions (Các chức năng chính)
Hệ thống eKYC tự động hóa thực hiện 4 nhóm chức năng lõi sau:
1. **Đăng ký và xác thực thông tin đầu vào:** Thu thập số điện thoại, xác thực OTP, kiểm tra an toàn thiết bị của khách hàng.
2. **Xác thực giấy tờ tùy thân (CCCD):** Hỗ trợ song song hai luồng:
   * Luồng ưu tiên (NFC): Đọc dữ liệu chip bảo mật CCCD qua sóng NFC và xác thực chữ ký số mã hóa của Bộ Công an.
   * Luồng dự phòng (OCR): Chụp ảnh CCCD 2 mặt, tự động nhận diện góc và lóa sáng, trích xuất text thông tin qua OCR và chạy thuật toán phát hiện giấy tờ giả.
3. **Xác thực sinh trắc học khuôn mặt:** Quét liveness chống giả mạo (Deepfake/mặt nạ/ảnh chụp lại) và thực hiện đối chiếu khuôn mặt (Face Matching) với ảnh gốc trong chip CCCD hoặc từ CSDL C06.
4. **Đánh giá rủi ro & Cấp tài khoản tự động (Auto-provisioning):** Chạy công cụ chấm điểm rủi ro hành vi, rà soát danh sách đen AML/PEP/Blacklist nội bộ. Nếu điểm rủi ro thuộc vùng an toàn (Green), tự động gọi API mở CIF, tạo số tài khoản trên CBS và phát hành thẻ phi vật lý ngay lập tức.

### 2.3. User Classes and Characteristics (Các nhóm người dùng và đặc điểm)

#### 2.3.1. Khách hàng (Customer - Người dùng cuối)
* **Đặc điểm:** Cá nhân muốn mở tài khoản ngân hàng trực tuyến. Không yêu cầu hiểu biết sâu về công nghệ. Thiết bị di động sử dụng đa dạng (từ cấu hình thấp đến cao).
* **Kỳ vọng:** Quy trình mở tài khoản đơn giản, nhanh chóng (dưới 1 phút), giao diện trực quan sinh động và bảo mật.
* **Tần suất sử dụng:** 1 lần duy nhất cho quy trình đăng ký onboarding ban đầu.

#### 2.3.2. Kiểm soát viên Vận hành (Operations / Back-office Agent)
* **Đặc điểm:** Nhân viên vận hành của ngân hàng, được đào tạo chuyên sâu về quy trình định danh và nhận diện gian lận giấy tờ/sinh trắc học.
* **Kỳ vọng:** Hệ thống tự động xử lý tốt để giảm lượng công việc thủ công. Portal quản trị trực quan, hiển thị rõ ràng lý do hồ sơ bị cảnh báo để ra quyết định duyệt/từ chối nhanh chóng (dưới 3 phút/hồ sơ).
* **Tần suất sử dụng:** Hàng ngày (chỉ xử lý các hồ sơ rơi vào trạng thái "Pending Review" do điểm rủi ro cận biên).

### 2.4. Operating Environment (Môi trường vận hành)
* **Client App:** Hoạt động trên các thiết bị di động chạy hệ điều hành:
  * iOS: Phiên bản tối thiểu iOS 14.0 trở lên.
  * Android: Phiên bản tối thiểu Android 8.0 trở lên.
  * Yêu cầu phần cứng: Thiết bị tích hợp Camera trước tối thiểu 5MP, hỗ trợ tự động lấy nét (Auto-focus). Luồng đọc NFC yêu cầu thiết bị có hỗ trợ chip NFC vật lý đang hoạt động.
* **Backend Services:** Triển khai trên môi trường Docker Containers, Kubernetes (K8s) cho phép tự động co giãn (Auto-scaling).
* **Hệ điều hành Server:** Red Hat Enterprise Linux (RHEL) v8.x hoặc tương đương.
* **Cơ sở dữ liệu:** PostgreSQL (lưu trữ thông tin log giao dịch eKYC) kết hợp Redis Cache lưu thông tin session tạm thời. Dữ liệu nhạy cảm (ảnh gốc sinh trắc học) được chuyển tiếp lưu trữ tại phân vùng bảo mật SAN có mã hóa.

### 2.5. Design and Implementation Constraints (Các ràng buộc thiết kế và triển khai)
* **Ràng buộc tuân thủ pháp lý (Thông tư 17/2024/TT-NHNN):** Mọi giao dịch mở tài khoản trực tuyến từ ngày Thông tư có hiệu lực bắt buộc phải có bước đối chiếu sinh trắc học khớp với dữ liệu gốc của CSDL Dân cư Quốc gia (C06 - Bộ Công an). Không chấp nhận mở tài khoản nếu sinh trắc học không khớp hoặc dữ liệu giấy tờ giả mạo.
* **Hạn mức tài khoản eKYC:** Hạn mức ghi nợ tối đa là **100.000.000 VND/tháng** (Một trăm triệu đồng). Để nâng hạn mức, hệ thống phải ràng buộc khách hàng thực hiện xác thực sinh trắc học khớp qua NFC CCCD hoặc đến quầy giao dịch định danh trực tiếp.
* **Ràng buộc an toàn thông tin (Nghị định 13/2023/NĐ-CP):** 
  * Cấm tuyệt đối việc lưu trữ hình ảnh sinh trắc học của khách hàng trên thiết bị di động (Client-side cache) sau khi kết thúc phiên eKYC.
  * Toàn bộ dữ liệu PII truyền tải phải được mã hóa đầu-cuối (End-to-End Encryption). Dữ liệu lưu trữ trong database phải được mã hóa cột bằng thuật toán AES-256.
* **Ràng buộc công nghệ ứng dụng di động:** Phải tích hợp các cơ chế chống dịch ngược (Anti-reverse engineering), chống can thiệp bộ nhớ (Anti-tampering), phát hiện thiết bị bị bẻ khóa (Root/Jailbreak) và phần mềm giả lập.

### 2.6. Assumptions and Dependencies (Giả định và Phụ thuộc)
* **Giả định (Assumptions):** Khách hàng sử dụng ứng dụng trong môi trường có ánh sáng đầy đủ để đảm bảo chất lượng chụp ảnh và quét sinh trắc học khuôn mặt đạt kết quả chính xác nhất.
* **Phụ thuộc (Dependencies):**
  * **API CSDL Dân cư Quốc gia (C06):** Hệ thống eKYC phụ thuộc hoàn toàn vào tính ổn định và tốc độ phản hồi từ cổng API của C06. Nếu cổng kết nối này bị gián đoạn, luồng mở tài khoản sẽ bị ảnh hưởng (hệ thống phải chuyển sang chế độ lưu trữ hàng chờ offline phê duyệt sau).
  * **Hạ tầng viễn thông (SMS Gateway):** Thời gian gửi mã OTP phụ thuộc vào nhà mạng viễn thông của khách hàng.

---

## 3. SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

Các yêu cầu chức năng được chi tiết hóa theo cấu trúc bảng nhằm mô tả chính xác luồng dữ liệu vào (Input), ra (Output) và quy tắc xử lý cho từng module nghiệp vụ.

### 3.1. Module 1: Đăng ký tài khoản & Xác thực ban đầu (Account Registration)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-ONB-01** | Kiểm tra an toàn thiết bị | Ứng dụng di động tự động chạy ngầm kiểm tra tính toàn vẹn của hệ điều hành thiết bị (Rooted/Jailbreak/Emulator) và các phần mềm giả lập vị trí (Fake GPS). <br>Nếu phát hiện thiết bị không an toàn, dừng luồng eKYC ngay lập tức và hiển thị cảnh báo. | - Device Metadata (OS Version, Device Model)<br>- Storage & System integrity indicators | - Security Status: `SECURE` / `UNSECURE`<br>- Trạng thái ứng dụng: Khóa/Đóng ứng dụng nếu `UNSECURE`. |
| **REQ-ONB-02** | Đăng ký Số điện thoại & Gửi OTP | Cho phép khách hàng nhập số điện thoại. Hệ thống kiểm tra định dạng và gọi Notification Service để gửi mã OTP gồm 6 ký tự số qua SMS. Khởi tạo một phiên giao dịch eKYC (Session ID). | - Số điện thoại (chuẩn regex Việt Nam: 10 chữ số, bắt đầu bằng 03, 05, 07, 08, 09). | - eKYC Session ID (UUIDv4)<br>- Trạng thái gửi SMS: `SUCCESS` / `FAILED`<br>- Mã lỗi (nếu thất bại). |
| **REQ-ONB-03** | Xác thực SMS OTP | Khách hàng nhập mã OTP gồm 6 chữ số. Hệ thống đối chiếu mã OTP đã nhập với mã đã gửi trong Session tương ứng. Cho phép nhập sai tối đa 03 lần. | - eKYC Session ID<br>- Mã OTP khách hàng nhập (6 chữ số). | - Trạng thái OTP: `VERIFIED` / `INVALID` / `LOCKED_OUT`<br>- Auth Token tạm thời (JWT) để đi tiếp các màn hình sau. |
| **REQ-ONB-04** | Đăng ký Email & Kiểm tra trùng lặp | Khách hàng nhập email cá nhân. Hệ thống tự động kiểm tra định dạng email và đối chiếu chéo với CSDL xem email hoặc số điện thoại đã đăng ký tài khoản tại ABC Bank trước đó chưa (tránh trùng CIF). | - eKYC Session ID<br>- Auth Token tạm thời<br>- Địa chỉ Email cá nhân. | - Trạng thái kiểm tra: `VALID` (chưa tồn tại) / `DUPLICATED_CIF` (đã tồn tại CIF)<br>- Thông báo lỗi tương ứng trên giao diện (nếu trùng). |

### 3.2. Module 2: Upload & Đọc CCCD/OCR (ID Verification)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-DOC-01** | Hướng dẫn động & Lựa chọn luồng xác thực giấy tờ | Hệ thống kiểm tra xem thiết bị di động của khách hàng có hỗ trợ phần cứng kết nối NFC hay không. <br>- Nếu hỗ trợ: Hiển thị giao diện hướng dẫn quét NFC bằng hình ảnh động (Animation) động.<br>- Nếu không hỗ trợ: Điều hướng tự động sang luồng chụp ảnh CCCD 2 mặt (OCR). | - eKYC Session ID<br>- Hardware capability check (NFC support: `TRUE` / `FALSE`). | - UX Navigation: `NFC_FLOW` / `OCR_FLOW`<br>- Giao diện hướng dẫn tương ứng trên Mobile App. |
| **REQ-DOC-02** | Đọc dữ liệu chip CCCD qua NFC (Ưu tiên) | Khách hàng áp CCCD gắn chip vào vùng NFC của điện thoại. Ứng dụng đọc dữ liệu đã mã hóa trong chip thông qua giao thức PACE/BAC. Thực hiện xác thực chữ ký số gốc từ C06 (Passive Authentication) để đảm bảo thẻ thật. | - eKYC Session ID<br>- Khóa đọc chip (MRZ / mã CAN gồm 6 chữ số do khách hàng nhập).<br>- Tín hiệu NFC truyền tải. | - JSON chứa dữ liệu ký số của Bộ Công an:<br>  + Số CCCD, Họ tên, Ngày sinh, Giới tính, Quốc tịch, Ngày hết hạn, Địa chỉ thường trú.<br>  + Tệp tin ảnh chân dung gốc dạng nhị phân (Binary JPEG - High quality).<br>- Trạng thái xác thực chữ ký số: `VALID_SIGNATURE` / `TAMPERED_DATA`. |
| **REQ-DOC-03** | Chụp ảnh CCCD 2 mặt & Tự động định khung (OCR Fallback) | Trong luồng OCR, ứng dụng tự động nhận diện khung thẻ CCCD (Auto-capture) qua camera, kiểm tra chất lượng ảnh thời gian thực (đủ sáng, không mờ, không lóa, không mất góc) trước khi cho phép submit ảnh chụp lên server. | - Luồng video trực tiếp từ Camera trước/sau.<br>- Yêu cầu chụp Mặt trước / Mặt sau. | - File ảnh Mặt trước CCCD (JPEG)<br>- File ảnh Mặt sau CCCD (JPEG)<br>- Chỉ số chất lượng ảnh: `PASSED` / `REJECTED_LOW_QUALITY`. |
| **REQ-DOC-04** | Trích xuất thông tin OCR & Kiểm tra gian lận ảnh chụp | Server-side nhận ảnh CCCD, trích xuất thông tin văn bản bằng OCR. Đồng thời, chạy thuật toán phát hiện gian lận (Anti-spoofing) để nhận diện các dấu hiệu: chụp từ màn hình thiết bị khác, thẻ photocopy, thẻ bị cắt góc hoặc dán đè thông tin. | - eKYC Session ID<br>- File ảnh Mặt trước & Mặt sau (JPEG). | - JSON chứa thông tin trích xuất:<br>  + Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Nơi cấp.<br>- Chỉ số độ tin cậy OCR (OCR Confidence Score > 95%).<br>- Trạng thái gian lận ảnh: `GENUINE` / `SPOOFED_WARNING` (mã cảnh báo). |

### 3.3. Module 3: Xác thực khuôn mặt & Sinh trắc học (Facial Biometrics)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-BIO-01** | Kiểm tra thực thể sống (Liveness Detection) | Khách hàng quét khuôn mặt qua Camera trước. Hệ thống chạy thuật toán Passive Liveness (không yêu cầu hành động) kết hợp Active Liveness (quay đầu nhẹ, mỉm cười theo chỉ dẫn ngẫu nhiên của ứng dụng) để phát hiện và ngăn chặn các hành vi gian lận (sử dụng ảnh in sẵn, video phát lại, mặt nạ silicon hoặc công nghệ deepfake giả lập thời gian thực). | - Luồng dữ liệu video selfie thời gian thực từ camera trước.<br>- Chỉ dẫn hành động ngẫu nhiên (chỉ áp dụng nếu đi luồng Active Liveness). | - Trạng thái thực thể sống: `PASSED` / `FAILED`<br>- Điểm số Liveness Score (%)<br>- Tệp tin ảnh chân dung được trích xuất từ khung hình tốt nhất (Best frame JPEG). |
| **REQ-BIO-02** | So khớp khuôn mặt (Face Matching) | Hệ thống thực hiện đối chiếu đặc trưng hình học khuôn mặt giữa: <br>- Ảnh chân dung vừa chụp được từ bước Liveness (REQ-BIO-01).<br>- Ảnh chân dung gốc trích xuất từ chip CCCD (nếu đi luồng NFC) hoặc ảnh chân dung trên mặt trước CCCD (nếu đi luồng OCR).<br>Hệ thống tính toán tỷ lệ trùng khớp (Confidence Score). | - Ảnh chân dung chụp thực tế (Best frame JPEG).<br>- Ảnh chân dung gốc trên CCCD (NFC JPEG hoặc OCR Card Portrait JPEG). | - Tỷ lệ trùng khớp khuôn mặt (%) (Confidence Score).<br>- Trạng thái so khớp:<br>  + `MATCH` (Score >= 85%)<br>  + `BORDERLINE` (75% <= Score < 85%)<br>  + `MISMATCH` (Score < 75%) |
| **REQ-BIO-03** | Xác thực đối chiếu CSDL Bộ Công an (C06) | Hệ thống mã hóa thông tin cá nhân và ảnh chân dung chụp thực tế, gửi yêu cầu đối chiếu xác thực sinh trắc học trực tiếp sang cổng dịch vụ của Bộ Công an (CSDL Quốc gia C06) nhằm đảm bảo tính hợp pháp và duy nhất của người đăng ký theo Thông tư 17/2024/TT-NHNN. | - Dữ liệu định danh khách hàng (Họ tên, Số định danh cá nhân).<br>- Ảnh chụp thực tế của khách hàng (Best frame JPEG). | - Kết quả xác thực từ C06:<br>  + Trạng thái thông tin: `VALID` / `INVALID`<br>  + Kết quả khớp sinh trắc học: `MATCHED` / `UNMATCHED`<br>  + Mã giao dịch đối chiếu hệ thống Bộ Công an. |

### 3.4. Module 4: Đánh giá rủi ro & Kích hoạt tài khoản (Auto-provisioning & Activation)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-COR-01** | Rà soát danh sách đen & Chấm điểm rủi ro tự động | Hệ thống tự động đối chiếu thông tin định danh của khách hàng với danh sách đen AML/PEP nội bộ và quốc tế. Đồng thời, Fraud Engine tổng hợp dữ liệu thiết bị, địa chỉ IP, GPS, lịch sử thao tác để xếp hạng mức độ rủi ro (Risk Scoring). | - Thông tin cá nhân khách hàng (Họ tên, Số CCCD).<br>- Thông tin phiên giao dịch (Device ID, IP, GPS, UBA data). | - Trạng thái AML/PEP: `CLEAN` / `BLACKLIST_MATCH`.<br>- Điểm đánh giá rủi ro (Risk Level):<br>  + **GREEN (An toàn)**<br>  + **YELLOW (Cận biên - Nghi vấn)**<br>  + **RED (Rủi ro cao - Gian lận)** |
| **REQ-COR-02** | Xử lý rẽ nhánh tự động (Auto-Routing) | Hệ thống tự động phân loại và điều hướng hồ sơ khách hàng dựa trên kết quả đánh giá rủi ro:<br>1. Nếu `GREEN`: Phê duyệt mở tài khoản tự động (Zero Manual).<br>2. Nếu `YELLOW`: Đẩy vào hàng chờ duyệt thủ công (REQ-EXC-01) hoặc kích hoạt Video KYC.<br>3. Nếu `RED` hoặc `BLACKLIST_MATCH`: Tự động từ chối trực tiếp trên App. | - Risk Level (GREEN / YELLOW / RED)<br>- Trạng thái AML/PEP<br>- Trạng thái Face Match & C06 Verification. | - Trạng thái phê duyệt (Decision): `APPROVED_AUTO` / `PENDING_REVIEW` / `REJECTED_AUTO`.<br>-UX Navigation điều hướng trên ứng dụng. |
| **REQ-COR-03** | Tạo CIF & Mở tài khoản tự động tại Core Banking | Dành cho các hồ sơ ở trạng thái `APPROVED_AUTO` (hoặc đã được Back-office duyệt thành công). <br>Hệ thống eKYC Orchestrator tự động gọi API đẩy toàn bộ thông tin định danh đã xác thực sang Core Banking để khởi tạo hồ sơ CIF khách hàng mới và cấp số tài khoản thanh toán theo dải số kênh số. | - JSON thông tin cá nhân khách hàng đã xác thực.<br>- eKYC Session ID. | - Mã định danh khách hàng (CIF ID)<br>- Số tài khoản thanh toán mới cấp (Account Number)<br>- Trạng thái tạo thành công tại Core Banking: `SUCCESS` / `FAILED`. |
| **REQ-COR-04** | Phát hành thẻ phi vật lý tự động (Virtual Card) | Ngay sau khi mở tài khoản thanh toán thành công, hệ thống điều phối tự động gọi API sang hệ thống Card Core để phát hành một thẻ ghi nợ phi vật lý (Virtual Debit Card) tương ứng với tài khoản vừa tạo để khách hàng sử dụng ngay. | - CIF ID khách hàng<br>- Số tài khoản thanh toán mới tạo. | - Số thẻ phi vật lý (PAN mã hóa)<br>- Ngày hết hạn, mã CVV2 (mã hóa truyền lên App để khách hàng xem bảo mật). |
| **REQ-COR-05** | Đồng bộ & Gửi thông tin kích hoạt (Notification & Welcome Kit) | Hệ thống tự động gửi tin nhắn SMS chứa mật khẩu đăng nhập tạm thời, đồng thời gửi Email chào mừng chứa thông tin số tài khoản và tệp Hợp đồng mở tài khoản điện tử định dạng PDF (đã được ký số bởi chữ ký số doanh nghiệp của ABC Bank) cho khách hàng. | - Địa chỉ Email khách hàng<br>- Số điện thoại khách hàng<br>- Số tài khoản mới tạo. | - Email Welcome Kit gửi thành công.<br>- SMS mật khẩu tạm thời gửi thành công. |

### 3.5. Module 5: Quản lý ngoại lệ & Phê duyệt thủ công (Exception Handling Portal)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Dữ liệu đầu vào (Input) | Dữ liệu đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-EXC-01** | Hàng chờ xử lý hồ sơ nghi vấn (Pending Queue) | Hệ thống tự động đẩy các hồ sơ có kết quả `PENDING_REVIEW` (Risk Level YELLOW) vào hàng chờ xử lý chung trên giao diện Portal Web của Kiểm soát viên Back-office. <br>Hệ thống tự động phân phối hồ sơ cho Kiểm soát viên đang rảnh dựa trên thuật toán Round-Robin hoặc FIFO. | - Các hồ sơ eKYC bị cảnh báo cận biên (Session data, ảnh chụp, các cờ cảnh báo lỗi sinh trắc/OCR). | - Danh sách hồ sơ hiển thị trên Portal Back-office.<br>- Trạng thái khóa hồ sơ khi có Kiểm soát viên tiếp nhận xử lý (để tránh xử lý trùng). |
| **REQ-EXC-02** | Xem xét & Phê duyệt thủ công | Giao diện Portal hiển thị trực quan toàn bộ thông tin của phiên eKYC: So sánh ảnh chân dung chụp liveness và ảnh CCCD kế bên nhau, tô màu đỏ các trường thông tin OCR bị nghi ngờ sai lệch, hiển thị điểm số Face Match và lý do hệ thống gắn cờ cảnh báo. <br>Cho phép Kiểm soát viên nhấn nút: "Phê duyệt" hoặc "Từ chối" mở tài khoản. | - Thao tác tương tác của Kiểm soát viên (Click Approve/Reject).<br>- Lý do từ chối (nếu từ chối). | - Log phê duyệt (Audit Trail lưu User ID, thời gian, hành động).<br>- Lệnh phê duyệt gửi sang CBS (nếu duyệt) hoặc thông báo từ chối gửi lên App của khách hàng. |
| **REQ-EXC-03** | Khởi chạy Video KYC tự động | Trong trường hợp lỗi sinh trắc học hoặc nghi vấn cao nhưng khách hàng chọn luồng Video KYC dự phòng, hệ thống cho phép kích hoạt cuộc gọi video trực tuyến giữa khách hàng và Điện thoại viên ngay trên App. <br>Điện thoại viên thực hiện phỏng vấn ngắn, yêu cầu khách hàng đưa CCCD trước camera, chụp ảnh màn hình xác nhận và duyệt trực tuyến. | - Phiên kết nối Video Stream WebRTC giữa Client App và Portal Operator. | - Tệp tin ghi âm và ghi hình cuộc gọi Video KYC (lưu trữ phục vụ thanh tra).<br>- Ảnh chụp chân dung kèm CCCD của khách hàng (JPEG).<br>- Trạng thái quyết định: Duyệt / Từ chối mở tài khoản. |

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Các yêu cầu phi chức năng thiết lập các tiêu chuẩn chất lượng kỹ thuật bắt buộc để hệ thống eKYC của ABC Bank vận hành an toàn, tin cậy và đạt hiệu suất tối đa.

### 4.1. Security & Data Privacy (Bảo mật & An toàn thông tin)
* **N-SEC-01: Mã hóa truyền tải dữ liệu (Transit Encryption)**
  * Toàn bộ lưu lượng kết nối API giữa Mobile App Client và eKYC Backend Services bắt buộc phải đi qua giao thức bảo mật HTTPS sử dụng phiên bản TLS 1.3 ổn định nhất.
  * Tích hợp cơ chế ghim chứng chỉ số (SSL Pinning) trên Mobile App để ngăn chặn hoàn toàn các cuộc tấn công nghe lén chèn giữa (Man-in-the-Middle - MitM).
* **N-SEC-02: Mã hóa lưu trữ dữ liệu (At-Rest Encryption)**
  * Dữ liệu định danh cá nhân nhạy cảm (PII) như Họ tên, Số định danh CCCD, Ngày sinh, Địa chỉ lưu trữ tại cơ sở dữ liệu phải được mã hóa ở cấp độ cột bằng thuật toán mã hóa đối xứng mạnh AES-256. Khóa mã hóa được quản lý tập trung bằng hệ thống HSM (Hardware Security Module) hoặc Key Management Service (KMS) nội bộ ngân hàng.
  * Tệp ảnh gốc sinh trắc học và ảnh CCCD lưu trữ tại SAN phải được lưu trong phân vùng mã hóa đặc quyền và chỉ có thể truy cập thông qua dịch vụ API được ủy quyền.
* **N-SEC-03: Bảo vệ ứng dụng di động (Client-side Security & Anti-tampering)**
  * Ứng dụng di động ABC Bank phải được áp dụng công nghệ làm nhiễu mã nguồn (Obfuscation) để chống dịch ngược mã nguồn.
  * Chặn hoàn toàn tính năng chụp màn hình (Anti-screenshot) và quay phim màn hình trên ứng dụng trong suốt quá trình khách hàng thực hiện các bước eKYC để tránh lộ lọt thông tin cá nhân.
  * Tự động chấm dứt phiên giao dịch eKYC và xóa sạch dữ liệu cache bộ nhớ đệm nếu phát hiện thiết bị chạy ứng dụng đã bị Root (trên Android), Jailbreak (trên iOS) hoặc đang chạy trên các hệ thống giả lập (Emulators).
* **N-SEC-04: Bảo vệ dữ liệu cá nhân theo Nghị định 13/2023/NĐ-CP**
  * Cấm tuyệt đối việc lưu trữ tạm hình ảnh CCCD, ảnh selfie hoặc thông tin cá nhân của khách hàng trên bộ nhớ lưu trữ vật lý của thiết bị di động (Local Storage) sau khi phiên eKYC kết thúc (cho dù eKYC thành công hay thất bại). Dữ liệu chỉ được giữ tạm trên RAM dưới dạng biến mã hóa và tự động giải phóng bộ nhớ khi tắt app hoặc chuyển màn hình.
  * Log giao dịch hệ thống chỉ ghi nhận các thông tin phi nhạy cảm (Session ID, thời gian, trạng thái bước, mã lỗi) và tuyệt đối không ghi log nội dung thông tin cá nhân khách hàng (Họ tên, SĐT, số CCCD).

### 4.2. Performance & Scalability (Hiệu năng & Khả năng mở rộng)
* **N-PER-01: Thời gian xử lý quy trình (End-to-End Processing Time)**
  * Tổng thời gian thực hiện toàn bộ quy trình eKYC tự động luồng chính (Happy Path) - tính từ thời điểm khách hàng submit bước quét khuôn mặt cuối cùng đến khi nhận kết quả cấp số tài khoản và thẻ phi vật lý hiển thị trên màn hình - phải nhỏ hơn **30 giây** trong điều kiện kết nối mạng di động (4G/5G/Wifi) thông thường tại Việt Nam.
* **N-PER-02: Khả năng đáp ứng tải hệ thống (System Concurrency)**
  * Hệ thống eKYC Backend Services phải hỗ trợ xử lý tải đồng thời tối thiểu **500 TPS** (Transactions Per Second) tại môi trường Production.
  * Hệ thống phải được thiết kế theo kiến trúc Microservices và triển khai trên hạ tầng Kubernetes (K8s) cho phép kích hoạt cơ chế tự động mở rộng tài nguyên (Horizontal Pod Autoscaling - HPA) dựa trên chỉ số CPU/RAM khi tải hệ thống tăng vọt trong các đợt chạy chương trình tiếp thị mở tài khoản tặng quà của ngân hàng.
* **N-PER-03: Độ trễ phản hồi của API dịch vụ (API Latency SLA)**
  * Thời gian phản hồi của dịch vụ OCR trích xuất thông tin ảnh CCCD: nhỏ hơn **1.5 giây**.
  * Thời gian phản hồi của dịch vụ kiểm tra Liveness & Face Matching sinh trắc học: nhỏ hơn **2.0 giây**.
  * Thời gian phản hồi của API kết nối CSDL dân cư quốc gia C06 Bộ Công an: nhỏ hơn **3.0 giây** (không tính độ trễ đường truyền từ cổng dịch vụ công của Bộ Công an).
  * Thời gian phản hồi của dịch vụ kiểm tra danh sách đen AML/PEP/Blacklist: nhỏ hơn **1.0 giây**.

### 4.3. Availability & Reliability (Tính sẵn sàng & Độ tin cậy)
* **N-AV-01: Độ sẵn sàng của hệ thống (System Availability)**
  * Hệ thống eKYC Backend phải đạt độ sẵn sàng hoạt động tối thiểu **99.99%** tính trên quy mô năm (24/7/365). Thời gian ngừng hoạt động ngoài kế hoạch (Downtime) tối đa không quá 52.56 phút/năm.
* **N-AV-02: Phục hồi thảm họa và mất mát dữ liệu (RTO & RPO)**
  * Thời gian khôi phục dịch vụ tối đa (RTO - Recovery Time Objective) khi xảy ra sự cố sập hạ tầng chính tại Data Center (DC) hoạt động: dưới **15 phút** (thông qua cơ chế tự động chuyển vùng Active-Active hoặc Active-Standby sang Disaster Recovery Center - DR).
  * Mức độ mất mát dữ liệu tối đa cho phép (RPO - Recovery Point Objective): bằng **0** đối với tất cả các giao dịch eKYC đã tạo CIF và tài khoản thành công trên Core Banking (dữ liệu được đồng bộ hóa dữ liệu thời gian thực giữa hai DC).

### 4.4. Biometric & Data Accuracy (Độ chính xác sinh trắc học & Dữ liệu)
* **N-ACC-01: Tỷ lệ chấp nhận sai (FAR - False Acceptance Rate)**
  * Tỷ lệ FAR (cho phép kẻ giả mạo hoặc người khác vượt qua xác thực trùng khớp khuôn mặt khách hàng gốc) phải nhỏ hơn **0.0001%** (1 phần triệu - tỉ lệ tiêu chuẩn vàng cho bảo mật giao dịch tài chính ngân hàng).
* **N-ACC-02: Tỷ lệ từ chối sai (FRR - False Rejection Rate)**
  * Tỷ lệ FRR (từ chối khách hàng thực sự hợp lệ do góc chụp, độ sáng hoặc thay đổi ngoại hình nhẹ như tóc, kính) phải nhỏ hơn **1%** để bảo đảm trải nghiệm khách hàng tối ưu và không tạo ra tỷ lệ hồ sơ bị đẩy về luồng thủ công quá lớn.
* **N-ACC-03: Độ chính xác của nhận dạng ký tự OCR**
  * Tỷ lệ trích xuất OCR sai lệch ký tự đối với các thẻ CCCD vật lý không bị hư hỏng, lóa sáng hoặc mất chữ phải nhỏ hơn **1.5%**. Hệ thống OCR phải có khả năng tự động sửa các lỗi chính tả phổ biến về địa danh hành chính Việt Nam dựa trên CSDL danh mục hành chính quốc gia.

---

## 5. VISUAL DIAGRAM (SƠ ĐỒ HỆ THỐNG)

### 5.1. Use Case Diagram - Luồng Thao Tác Hệ Thống eKYC
Dưới đây là sơ đồ Use Case chi tiết của hệ thống eKYC tự động hóa hoàn toàn (Zero Manual Operation) tại ABC Bank, bao gồm các tác nhân chính (Khách hàng, Kiểm soát viên Back-office), các tác nhân phụ (C06, Core Banking, Card Core...) và các trường hợp mở rộng/ngoại lệ trong quá trình xác thực.

```mermaid
graph TD
    %% Actors
    Customer((Khách hàng))
    Backoffice((Kiểm soát viên Back-office))
    
    subgraph ABC_Bank_eKYC_System ["Hệ thống eKYC - ABC Bank (Zero Manual Operation)"]
        %% Main Use Cases
        UC1(["UC-01: Đăng ký & Xác thực ban đầu"])
        UC2(["UC-02: Kiểm tra an toàn thiết bị"])
        UC3(["UC-03: Xác thực Giấy tờ tùy thân"])
        UC3a(["UC-03a: Đọc NFC chip CCCD"])
        UC3b(["UC-03b: Chụp ảnh & OCR CCCD"])
        UC4(["UC-04: Xác thực khuôn mặt sinh trắc học"])
        UC4a(["UC-04a: Kiểm tra thực thể sống Liveness"])
        UC4b(["UC-04b: So khớp khuôn mặt Face Match"])
        UC5(["UC-05: Đối chiếu CSDL Dân cư Quốc gia C06"])
        UC6(["UC-06: Đánh giá điểm rủi ro & AML/PEP"])
        UC7(["UC-07: Tạo CIF & Mở tài khoản tự động"])
        UC8(["UC-08: Phát hành thẻ phi vật lý Virtual Card"])
        
        %% Exception Handling Use Cases
        UC9(["UC-09: Xử lý ngoại lệ hàng chờ Pending Review"])
        UC10(["UC-10: Thực hiện cuộc gọi Video KYC"])
        
        %% Rejection Use Case
        UC_Reject(["UC-Reject: Từ chối đăng ký & Khóa cảnh báo"])
    end
    
    %% External Systems (Secondary Actors)
    C06_System[(CSDL Quốc gia C06)]
    Fraud_Engine[(Fraud & Risk Scoring Engine)]
    Core_Banking[(Core Banking System)]
    Card_Core[(Card Core System)]
    SMS_Gateway[(Notification SMS/Email Service)]

    %% Relationships (Customer Interactions)
    Customer --> UC1
    Customer --> UC3
    Customer --> UC4
    
    %% Inclusion / Extension Rules
    UC1 -.->|"include"| UC2
    
    UC3 -.->|"include"| UC3a
    UC3 -.->|"extend: NFC fail/không hỗ trợ"| UC3b
    
    UC4 -.->|"include"| UC4a
    UC4 -.->|"include"| UC4b
    
    UC4b -.->|"include"| UC5
    
    UC4a -.->|"extend: Liveness fail"| UC_Reject
    UC3b -.->|"extend: OCR Fraud detected"| UC_Reject
    
    UC4b -.->|"extend: Face Match cận biên 75-84%"| UC9
    UC6 -.->|"extend: Risk Score Yellow"| UC9
    UC6 -.->|"extend: Risk Score Red / AML Blacklist"| UC_Reject
    
    UC9 -.->|"include"| UC10
    
    %% Automations
    UC6 -.->|"extend: Risk Score Green"| UC7
    UC7 -.->|"include"| UC8
    
    %% Secondary Actor Integrations
    UC1 -.-> SMS_Gateway
    UC3a -.-> C06_System
    UC5 -.-> C06_System
    UC6 -.-> Fraud_Engine
    UC7 -.-> Core_Banking
    UC8 -.-> Card_Core
    
    %% Back-office Interactions
    Backoffice --> UC9
    Backoffice --> UC10
    UC10 -.->|"video call"| Customer
```
