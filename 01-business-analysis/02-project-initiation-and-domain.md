# Khởi tạo Dự án & Kiến thức Nghiệp vụ (Project Initiation & Domain Knowledge)

Tài liệu tổng hợp các thông tin nền tảng trong giai đoạn khởi tạo dự án E-Office, bao gồm: Phạm vi (Scope), Business Case, Phân loại yêu cầu theo mô hình FURPS, Danh sách Stakeholders, Rủi ro và Kiến thức nghiệp vụ đặc thù ngành Bất động sản.

## 1. Phạm vi Dự án (Scope) & Business Case

### 1.1. Scope (Phạm vi)
Hệ thống E-Office tập trung giải quyết 3 mảng nghiệp vụ cốt lõi:
- Quản lý và khai thác tài liệu nội bộ & văn bản chung.
- Số hóa quy trình trình ký và phê duyệt văn bản.
- Quản lý, điều phối và theo dõi yêu cầu hỗ trợ nội bộ giữa các phòng ban.

### 1.2. Business Case (Mục tiêu kinh doanh)
1. Quản lý và khai thác tập trung toàn bộ tài liệu doanh nghiệp.
2. Số hóa và kiểm soát chặt chẽ quy trình trình ký đa cấp.
3. Chuẩn hóa quy trình quản lý và theo dõi tiến độ xử lý yêu cầu nội bộ.
4. Thiết lập hệ thống quản trị tập trung, phân quyền bảo mật và truy vết toàn diện.

---

## 2. Phân loại Thông tin Yêu cầu (FURPS Classification)

| Nhóm yêu cầu | Thông tin đã xác nhận (Known) | Thông tin cần làm rõ thêm (To-be Clarified) |
| :--- | :--- | :--- |
| **F – Functional** *(Chức năng)* | - Quản lý tài liệu, phiên bản, hiệu lực; phân loại, gán nhãn; ghi nhận người đã đọc.<br>- Trình ký tuần tự/song song; hỗ trợ ủy quyền; trả lại người soạn khi từ chối.<br>- Quản lý yêu cầu nội bộ theo SLA; đánh giá người xử lý; cho phép mở lại yêu cầu sau khi hoàn thành. | - Quy tắc nghiệp vụ chi tiết theo từng loại tài liệu.<br>- Ma trận luồng duyệt theo ngưỡng tài chính/cấp bậc.<br>- Danh mục loại yêu cầu chuẩn và cấu hình trạng thái xử lý. |
| **U – Usability** *(Tính khả dụng)* | - Toàn bộ CBNV sử dụng (quy mô hiện tại ~1.000 người, dự kiến tăng lên 1.500 người).<br>- Nghiệp vụ phân hóa theo phòng ban và loại tài liệu (Business Rules). | - Danh mục thiết bị sử dụng thực tế (Web/Mobile).<br>- Yêu cầu chi tiết về UI/UX, bộ nhận diện thương hiệu.<br>- Số lượng phòng ban và chi nhánh/sàn giao dịch cụ thể. |
| **R – Reliability** *(Độ tin cậy & Bảo mật)* | - Admin IT quản lý phân quyền theo vai trò; Ban lãnh đạo/Quản trị viên có quyền giám sát tổng thể.<br>- Lưu trữ lịch sử phiên bản, trạng thái hiệu lực và nhật ký truy cập.<br>- Thời hạn lưu trữ tài liệu từ 10–20 năm tùy loại chứng từ. | - Ma trận phân quyền chi tiết cho từng vai trò.<br>- Tiêu chuẩn phân loại tài liệu theo cấp độ bảo mật (Mật, Nội bộ, Công khai). |
| **P – Performance** *(Hiệu năng)* | - Đáp ứng quy mô 1.000–1.500 người dùng.<br>- Hỗ trợ số hóa và lưu trữ toàn bộ kho tài liệu lịch sử của doanh nghiệp. | - Số lượng người dùng truy cập đồng thời (CCU).<br>- Tổng dung lượng dữ liệu/giao dịch ước tính và giới hạn dung lượng mỗi tệp tải lên. |
| **S – Supportability** *(Khả năng hỗ trợ)* | - Admin IT vận hành quản trị hệ thống và phân quyền. | - Yêu cầu cụ thể về quy trình cài đặt, triển khai, xử lý sự cố (Incident) và bảo trì định kỳ. |

---

## 3. Phân tích Các bên liên quan (Stakeholders)

### 3.1. Đội ngũ thực hiện dự án (Project Team)
- **Project Manager (PM):** Chịu trách nhiệm cao nhất về tiến độ, chất lượng và ngân sách dự án.
- **Business Analyst (BA):** Cầu nối giữa yêu cầu nghiệp vụ của doanh nghiệp BĐS và đội ngũ kỹ thuật; chịu trách nhiệm phân tích, mô hình hóa và đặc tả yêu cầu.
- **Solution Architect (SA) / Tech Lead:** Thiết kế kiến trúc tổng thể, giải pháp tích hợp và bảo mật hệ thống.
- **UI/UX Designer:** Thiết kế giao diện và trải nghiệm người dùng trên nền tảng Web và Mobile App.
- **Software Engineer (FE/BE):** Phát triển các tính năng phần mềm theo tài liệu đặc tả.
- **QA/QC Engineer:** Kiểm thử chất lượng, đảm bảo hệ thống vận hành chính xác theo đặc tả trước khi bàn giao.
- **DevOps Engineer:** Quản lý hạ tầng máy chủ, CI/CD và triển khai hệ thống lên môi trường thực tế.
- **Implementation Specialist / Trainer:** Đào tạo, hướng dẫn và chuyển giao hệ thống cho người dùng cuối.

### 3.2. Người dùng & Bộ phận nghiệp vụ (End-Users & SMEs)
- **Người dùng cuối (End-users):** Toàn thể CBNV, Khối Hành chính – Văn thư, Khối Công nghệ (Admin IT), Khối Tài chính – Kế toán, Khối Kinh doanh (Sales), Ban Quản lý dự án.
- **Chuyên gia nghiệp vụ (SMEs):**
  - *Bộ phận Văn thư – Hành chính:* Cung cấp nghiệp vụ công văn đến/đi, quy tắc đánh số, phân loại và lưu trữ hồ sơ.
  - *Ban Giám đốc & Lãnh đạo phòng ban:* Cung cấp quy chế quản lý nội bộ, luồng phê duyệt đa cấp và cơ chế ủy quyền.
  - *Ban Quản lý dự án BĐS:* Cung cấp nhu cầu thao tác di động (Mobile App) để duyệt đề xuất vật tư, kỹ thuật tại công trường.
  - *Bộ phận Pháp chế:* Cung cấp quy chuẩn pháp lý của văn bản, mẫu tờ trình và quy trình ban hành quyết định nội bộ.

### 3.3. Tổ chức chuyên môn & Tiêu chuẩn tuân thủ
- **Chứng chỉ ISO/IEC 27001:** Tiêu chuẩn quốc tế về Hệ thống quản lý an toàn thông tin.
- **Dịch vụ chứng thực chữ ký số (CA/CeCA - VNPT):** Đảm bảo hợp đồng và văn bản ký điện tử có giá trị pháp lý đầy đủ.
- **Tuân thủ Nghị định 13/2023/NĐ-CP & Nghị định 85/2016/NĐ-CP:** Bảo vệ dữ liệu cá nhân (khách hàng BĐS, nhân sự) và bảo đảm an toàn hệ thống thông tin theo cấp độ.

---

## 4. Nhận diện Rủi ro Dự án (Risks)

| STT | Rủi ro nhận diện | Mức độ ảnh hưởng | Hướng kiểm soát đề xuất |
| :--- | :--- | :--- | :--- |
| 1 | Hệ thống chưa đáp ứng đầy đủ các quy định về an toàn thông tin và lưu trữ của Nhà nước. | Cao | Rà soát tuân thủ khung pháp lý ngay từ giai đoạn thiết kế kiến trúc và tích hợp chữ ký số chuẩn. |
| 2 | Người dùng ngại thay đổi, từ chối chuyển đổi từ thói quen làm việc thủ công sang hệ thống mới. | Cao | Thiết kế UI/UX thân thiện, tổ chức đào tạo theo từng nhóm vai trò và ban hành quy chế bắt buộc áp dụng. |
| 3 | Khối lượng tài liệu giấy tồn đọng quá lớn, gây quá tải thời gian số hóa dữ liệu đầu vào. | Trung bình | Phân kỳ số hóa theo mức độ ưu tiên (văn bản còn hiệu lực trước) và tích hợp công cụ nhận diện ký tự (OCR). |
| 4 | Phát sinh nhu cầu ký lùi ngày (backdate) trong một số thủ tục hành chính thực tế. | Trung bình | Làm rõ quy định pháp lý với Pháp chế; hệ thống ghi nhận song song ngày văn bản và timestamp ký số thực tế. |
| 5 | Nhân sự kinh doanh và lãnh đạo thường xuyên di chuyển, làm việc tại công trường/đi công tác. | Cao | Đảm bảo hệ thống hoạt động ổn định trên đa thiết bị (Responsive Web / Mobile App) với cơ chế thông báo tức thời. |

---

## 5. Kiến thức Nghiệp vụ Đặc thù (Domain Knowledge)

### 5.1. Phân loại các nhóm văn bản trong doanh nghiệp BĐS
- **Văn bản nội bộ:** Văn bản ban hành và sử dụng trong nội bộ tổ chức để truyền đạt thông tin, chỉ đạo, hướng dẫn hoặc điều hành công việc.
- **Văn bản định chế:** Văn bản quy định về cơ cấu tổ chức, nguyên tắc, chính sách, quy chế và chuẩn mực vận hành (ví dụ: Quy chế tài chính, Quy trình mua hàng).
- **Văn bản trình ký:** Văn bản được lập để trình cấp có thẩm quyền xem xét, cho ý kiến và phê duyệt trước khi ban hành hoặc thực thi (Tờ trình, Đề xuất...).
- **Tài liệu không liên quan tài chính:** Tài liệu phê duyệt không làm phát sinh hoặc thay đổi nghĩa vụ, quyền lợi tài chính (ví dụ: Thông báo nhân sự, Đề xuất cấp phát thiết bị có sẵn).
- **Tài liệu liên quan tài chính:** Tài liệu phê duyệt làm phát sinh, thay đổi hoặc cam kết các khoản thu/chi hoặc nghĩa vụ tài chính (ví dụ: Tờ trình mua sắm, Đề nghị thanh toán, Hợp đồng).
- **Công văn đến / Công văn đi:** Văn bản trao đổi hành chính chính thức giữa doanh nghiệp với cơ quan nhà nước, đối tác và khách hàng bên ngoài.

### 5.2. Nguyên tắc nghiệp vụ cốt lõi
- **Nguyên tắc Maker – Checker:** Trong quy trình trình ký luôn tách bạch giữa người khởi tạo hồ sơ (Maker) và người kiểm soát tính hợp lệ/đầy đủ (Checker) trước khi trình lên cấp phê duyệt cuối cùng.
- **Tính trọn vẹn của bộ hồ sơ trình ký:** Một hồ sơ trình ký (như hồ sơ mua hàng) không chỉ gồm tờ trình mà còn đính kèm các tài liệu căn cứ (báo giá, dự thảo hợp đồng, nguồn ngân sách) và cần được các phòng ban liên quan (Pháp chế, Tài chính...) tham mưu trước khi lãnh đạo ra quyết định.

### 5.3. Khung pháp lý & Quy định tuân thủ
- **Luật Giao dịch điện tử số 20/2023/QH15:** Công nhận giá trị pháp lý của thông điệp dữ liệu và chữ ký điện tử tương đương chữ ký tay và con dấu.
- **Luật Lưu trữ số 33/2024/QH15** *(Hiệu lực từ 01/07/2025)*: Quy định về quản lý tài liệu lưu trữ điện tử, đảm bảo tính toàn vẹn, xác thực và khả năng truy cập dài hạn.
- **Nghị định số 30/2020/NĐ-CP về công tác văn thư:** Chuẩn hóa thể thức, kỹ thuật trình bày văn bản điện tử, quy tắc cấp số văn bản và gắn chữ ký số trên tệp PDF.
- **Luật Kế toán 2015:** Quy định thời hạn lưu trữ tối thiểu 10 năm đối với chứng từ kế toán, tờ trình và hồ sơ thanh toán tài chính.
- **Luật An ninh mạng 2018 & Nghị định 13/2023/NĐ-CP:** Yêu cầu kiểm soát truy cập chặt chẽ, bảo vệ dữ liệu cá nhân và ghi nhận nhật ký hệ thống phục vụ truy vết.
