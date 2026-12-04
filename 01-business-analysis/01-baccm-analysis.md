# Phân tích Mô hình Cốt lõi Phân tích Nghiệp vụ (BACCM)

Tài liệu tổng hợp 6 khái niệm cốt lõi theo chuẩn **BABOK® (Business Analysis Core Concept Model - BACCM)** cho dự án chuyển đổi số hệ thống E-Office tại Công ty Bất động sản HLC *(Bản chuẩn hóa ngày 23/09)*.

## 1. Context (Bối cảnh)
- **Lĩnh vực hoạt động:** Công ty Bất động sản HLC với quy mô nhân sự hiện tại khoảng 1.000 người (dự kiến mở rộng lên 1.500 người) và nhiều chi nhánh/điểm giao dịch.
- **Phạm vi nghiệp vụ:** Quản lý tài liệu, yêu cầu nội bộ và quy trình trình ký tại doanh nghiệp.
- **Hiện trạng vận hành:** Nhân sự đang làm việc thủ công trên giấy dán nhãn, sổ tay cá nhân, file Excel rời rạc và trao đổi công việc qua email/chat tự do, thiếu tính đồng bộ và khả năng kiểm soát tập trung.

## 2. Stakeholder (Các bên liên quan)
- **Cán bộ nhân viên (CBNV) HLC:** Người trực tiếp sử dụng hệ thống hàng ngày để tra cứu tài liệu, khởi tạo trình ký, gửi và xử lý yêu cầu nội bộ.
- **Ban Lãnh đạo & Quản lý các cấp:** Trưởng/Phó phòng, Quản lý dự án, Ban Giám đốc (CFO, CEO) thực hiện kiểm soát, phê duyệt hồ sơ và giám sát hiệu suất vận hành.
- **Khối Hành chính – Văn thư & Pháp chế:** Chịu trách nhiệm tiếp nhận, phân loại, lưu trữ văn bản, kiểm soát tính pháp lý và hiệu lực tài liệu.
- **Khối Công nghệ (Admin IT) & Công ty phần mềm:** Đội ngũ phát triển, triển khai, vận hành và quản trị phân quyền hệ thống E-Office.
- **Cơ quan nhà nước & Đối tác bên ngoài:** Đơn vị ban hành hành lang pháp lý (Luật Giao dịch điện tử, Luật Lưu trữ...) và các bên giao dịch liên quan đến hồ sơ bất động sản.

## 3. Needs (Nhu cầu & Vấn đề cần giải quyết)

### 3.1. Vấn đề hiện tại (Pain Points)
1. **Quản lý giấy tờ, tài liệu, hợp đồng:**
   - Mất an toàn thông tin và thất lạc tài liệu do nhân viên/phòng ban mang hồ sơ về nhà, công ty không kiểm soát được vị trí lưu giữ.
   - Gặp nhiều khó khăn và tốn thời gian khi tìm kiếm, tra cứu tài liệu do lưu trữ bản giấy phân tán tại kho, trụ sở và các điểm giao dịch.
   - Chi phí in ấn, sao chụp và lưu trữ vật lý lớn.
2. **Quy trình trình ký:**
   - Bất tiện khi không thể phê duyệt và ký từ xa do quy trình phụ thuộc hoàn toàn vào bản giấy (đặc biệt khi lãnh đạo đi công tác hoặc nhân viên kinh doanh làm việc tại dự án).
   - Hồ sơ di chuyển vật lý giữa nhiều người dẫn đến nguy cơ rò rỉ thông tin và thất lạc.
   - Không theo dõi được tiến độ xử lý theo thời gian thực; chỉ người trình ký mới biết hồ sơ đang nằm ở đâu.
   - Lịch sử phê duyệt bị phân mảnh trong sổ ghi chép riêng lẻ, không có dữ liệu tập trung để truy vết.
3. **Quản lý yêu cầu nội bộ:**
   - Yêu cầu được gửi tự phát qua email và tin nhắn cá nhân (1-1), gây khó khăn trong việc theo dõi phản hồi và dễ bị bỏ sót.
   - Mỗi khối/phòng ban tự theo dõi riêng bằng sổ giấy hoặc Excel nên không có dữ liệu thống nhất để đo lường KPI và hiệu suất phối hợp.
   - Thiếu cơ chế phân loại mức độ ưu tiên và cảnh báo SLA tập trung, dẫn đến tình trạng tồn đọng công việc.
   - Ban lãnh đạo thiếu dữ liệu đánh giá chất lượng phục vụ và phản hồi giữa các phòng ban.

### 3.2. Cơ hội thúc đẩy (Opportunities)
- Đội ngũ nhân sự ngày càng quen thuộc với việc trao đổi và xử lý công việc trên nền tảng số.
- Áp lực cạnh tranh trong ngành bất động sản đòi hỏi doanh nghiệp tối ưu chi phí vận hành và tăng tốc độ xử lý hồ sơ dự án.
- **Luật Giao dịch điện tử 2023** tạo hành lang pháp lý vững chắc cho thông điệp dữ liệu và chữ ký điện tử.
- Xu hướng ứng dụng AI và dữ liệu lớn (Big Data) đòi hỏi doanh nghiệp phải chuẩn hóa kho tri thức và nền tảng dữ liệu tập trung ngay từ bây giờ.
- Các quy định về bảo vệ và quản trị dữ liệu cá nhân ngày càng chặt chẽ, thúc đẩy nhu cầu kiểm soát truy cập hệ thống.

## 4. Change (Sự thay đổi)
1. **Cách thức lưu trữ tài liệu, hồ sơ:** Chuyển từ lưu trữ bản cứng phân tán sang kho lưu trữ điện tử tập trung, có cấu trúc thư mục và nhãn phân loại rõ ràng.
2. **Quy trình trình ký và phê duyệt:** Số hóa luồng trình ký linh hoạt theo loại văn bản và thẩm quyền, hỗ trợ duyệt/ký từ xa.
3. **Cơ chế kiểm soát lịch sử xử lý:** Tự động hóa việc ghi nhận nhật ký thao tác (Audit Log), đảm bảo minh bạch và dễ dàng truy vết.
4. **Cách tiếp nhận và xử lý yêu cầu nội bộ:** Chuẩn hóa một cổng tiếp nhận yêu cầu duy nhất với quy trình điều phối, xử lý và nghiệm thu thống nhất.
5. **Cơ chế đo lường hiệu suất và KPI:** Chuyển từ đánh giá cảm tính sang đo lường định lượng dựa trên dữ liệu thời gian xử lý thực tế và cam kết SLA.
6. **Thói quen và văn hóa làm việc:** Hình thành tác phong làm việc tuân thủ quy trình chuẩn, gắn trách nhiệm cá nhân minh bạch trên hệ thống.

## 5. Solution (Giải pháp đề xuất)
1. **Hệ thống quản lý tài liệu tập trung:** Hỗ trợ số hóa (tích hợp OCR cho tài liệu giấy), phân loại, gán nhãn, tìm kiếm theo từ khóa/bộ lọc, quản lý phiên bản và trạng thái hiệu lực.
2. **Phân hệ trình ký điện tử:** Cấu hình luồng phê duyệt tự động theo loại hồ sơ, hỗ trợ tham mưu liên phòng ban, phê duyệt đa cấp/ủy quyền từ xa và tự động lưu vết toàn bộ lịch sử thao tác.
3. **Phân hệ quản lý yêu cầu dịch vụ (Service Request):** Cho phép khởi tạo yêu cầu theo danh mục chuẩn, định tuyến tự động tới đầu mối phòng ban phụ trách, gán người xử lý, theo dõi mức độ ưu tiên, deadline/SLA và cảnh báo tự động.
4. **Hệ thống báo cáo & Dashboard quản trị:** Tổng hợp dữ liệu trực quan về số lượng yêu cầu, thời gian xử lý, tỷ lệ đạt SLA, hồ sơ tồn đọng và hiệu suất theo từng phòng ban/cá nhân.
5. **Quản trị phân quyền & Triển khai vận hành:** Xây dựng cơ chế phân quyền theo vai trò (RBAC), hệ thống thông báo nhắc việc tự động kết hợp đào tạo người dùng.

## 6. Value (Giá trị mang lại)

### 6.1. Giá trị hữu hình
- Rút ngắn đáng kể thời gian tìm kiếm tài liệu, luân chuyển và phê duyệt hồ sơ.
- Giảm chi phí vận hành vật lý (giấy tờ, in ấn, không gian kho bãi và nhân sự quản lý lưu trữ thủ công).
- Giảm thiểu rủi ro tài chính do thất lạc hoặc hư hỏng hợp đồng, chứng từ có giá trị lớn.
- Nâng cao năng suất lao động nhờ khả năng xử lý công việc từ xa mọi lúc, mọi nơi.

### 6.2. Giá trị vô hình
- Tăng cường tính minh bạch, khả năng kiểm soát tiến độ và an toàn bảo mật thông tin nội bộ.
- Tạo sự công bằng và động lực làm việc nhờ ghi nhận chính xác đóng góp và trách nhiệm xử lý của từng cá nhân.
- Nâng cao hình ảnh chuyên nghiệp, hiện đại của doanh nghiệp bất động sản tiên phong chuyển đổi số.
- Xây dựng nền tảng dữ liệu số có cấu trúc, sẵn sàng phục vụ việc huấn luyện và khai thác các mô hình AI nội bộ trong tương lai.
