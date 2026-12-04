# Phân tích Quy trình Hiện trạng (As-Is Process Analysis)

Tài liệu phân tích chi tiết 3 quy trình nghiệp vụ hiện trạng tại HLC trước khi triển khai hệ thống E-Office, làm rõ các bước thực hiện, vai trò tham gia, điểm quyết định và các bottleneck cần được số hóa.

## 1. Quy trình Trình ký Văn bản (As-Is)

### 1.1. Tổng quan luồng hoạt động
- **Điểm bắt đầu:** Người khởi tạo soạn thảo văn bản.
- **Điểm kết thúc:** Văn bản được lưu trữ sau khi hoàn tất phê duyệt.
- **Luồng thực hiện:** Khởi tạo văn bản (Word) $\rightarrow$ In bản cứng $\rightarrow$ Kiểm soát sơ bộ $\rightarrow$ Chuyển tham mưu các phòng ban liên quan (nếu có) $\rightarrow$ Trình phê duyệt theo cấp thẩm quyền $\rightarrow$ Ký tay/Đóng dấu $\rightarrow$ Lưu trữ bản giấy.

### 1.2. Vai trò & Trách nhiệm (Actors)
- **Người khởi tạo:** Soạn thảo nội dung văn bản trên Microsoft Word, in ấn và kẹp vào bìa trình ký để luân chuyển thủ công.
- **Người kiểm soát:** Kiểm tra hình thức, nội dung văn bản trước khi trình duyệt (quy định người kiểm soát hiện chưa đồng nhất giữa các phòng ban).
- **Các phòng ban tham mưu:** Xem xét và cho ý kiến chuyên môn khi nội dung văn bản liên quan đến chức năng của phòng khác (việc xác định phòng tham mưu hiện mang tính linh hoạt).
- **Trưởng/Phó phòng (TP/PP):** Phê duyệt các văn bản hành chính/nghiệp vụ không liên quan đến tài chính.
- **Tài chính/Kế toán $\rightarrow$ CFO $\rightarrow$ CEO:** Thẩm định và phê duyệt tuần tự đối với các hồ sơ, tờ trình có phát sinh yếu tố tài chính.
- **Người được ủy quyền:** Tiếp nhận xử lý thay khi người có thẩm quyền vắng mặt.
- **Văn thư / Lưu trữ nội bộ:** Tiếp nhận văn bản đã ký duyệt để đóng dấu và lưu trữ bản cứng.

### 1.3. Điểm quyết định (Decision Points)
- Văn bản có cần lấy ý kiến tham mưu từ phòng ban khác hay không?
- Nội dung trình ký có liên quan đến tài chính/tiền bạc hay không?
- Văn bản thuộc thẩm quyền phê duyệt của những cấp nào?
- Áp dụng hình thức duyệt tuần tự hay duyệt song song?

### 1.4. Điểm nghẽn & Vấn đề tồn tại (Bottlenecks)
- **Mù thông tin về tiến độ:** Khi hồ sơ đang luân chuyển, chỉ người đi trình ký mới biết hồ sơ đang nằm ở đâu; không thể theo dõi trạng thái tập trung.
- **Rủi ro bảo mật và thất lạc cao:** Hồ sơ giấy đi qua tay nhiều cá nhân/bộ phận nên dễ bị thất lạc, hư hỏng hoặc bị sao chụp, phát tán trái phép.
- **Thiếu dữ liệu đo lường thời gian:** Không ghi nhận được thời gian hồ sơ dừng lại ở từng cấp duyệt để đánh giá hiệu suất xử lý.
- **Dễ sai sót khi áp dụng hạn mức tài chính:** Ngưỡng phê duyệt tài chính có thể điều chỉnh theo từng thời kỳ, việc kiểm tra thủ công dễ dẫn đến trình sai cấp hoặc bỏ sót bước duyệt.

---

## 2. Quy trình Gửi và Xử lý Yêu cầu giữa các Phòng ban (As-Is)

### 2.1. Tổng quan luồng hoạt động
- **Điểm bắt đầu:** Nhân viên phát sinh nhu cầu hỗ trợ từ phòng ban khác.
- **Điểm kết thúc:** Người xử lý phản hồi kết quả lại cho người gửi.
- **Luồng thực hiện:** Phát sinh nhu cầu $\rightarrow$ Tự đánh giá mức ưu tiên $\rightarrow$ Nhắn tin riêng (1-1) qua chat/email cho người quen ở phòng ban khác $\rightarrow$ Người nhận tự xử lý $\rightarrow$ Phản hồi kết quả qua tin nhắn riêng $\rightarrow$ Người gửi nhận kết quả và phản hồi cảm nhận qua chat.

### 2.2. Vai trò & Trách nhiệm (Actors)
- **Người gửi yêu cầu:** Nhân viên bất kỳ tự ước lượng mức độ ưu tiên và chủ động tìm người quen ở bộ phận liên quan để nhắn tin nhờ hỗ trợ, khiến quy trình thiếu tiêu chuẩn.
- **Người nhận / Xử lý:** Cá nhân nhận được tin nhắn trực tiếp tự thực hiện, chuyển miệng cho đồng nghiệp khác hoặc có thể bỏ sót nếu quá tải.

### 2.3. Điểm quyết định & Đặc điểm vận hành (Checklist)
- **Quyết định:** Xác định phòng ban xử lý, chọn cá nhân tiếp nhận và ước lượng mức độ ưu tiên/SLA.
- **Vòng lặp (Rework):** Khi yêu cầu chưa được giải quyết triệt để, người gửi nhắn tin yêu cầu làm lại và tính lại thời gian từ đầu.
- **Thời gian chờ (Waiting time):** Công ty có ban hành bảng quy định SLA theo hạng mục nhưng không có công cụ nhắc hạn tự động; SLA chỉ được mang ra đối chiếu sau khi sự cố phát sinh.
- **Lưu vết (Audit):** Toàn bộ lịch sử trao đổi nằm rải rác trong tin nhắn cá nhân của từng nhân viên, không có kho lưu trữ chung.

### 2.4. Điểm nghẽn & Vấn đề tồn tại (Bottlenecks)
- **Phụ thuộc vào quan hệ cá nhân:** Nhân viên mới hoặc nhân sự chưa quen biết rộng không biết phải liên hệ ai khi cần hỗ trợ nghiệp vụ.
- **Thiếu khả năng giám sát khối lượng công việc:** Quản lý phòng ban không nắm được thực tế nhân viên đang nhận bao nhiêu yêu cầu ngoài luồng; yêu cầu dễ bị chồng chéo.
- **SLA mất tác dụng phòng ngừa:** Do thiếu cảnh báo tự động trước hạn, SLA không giúp cải thiện tốc độ xử lý mà chỉ dùng để quy trách nhiệm sau khi sự cố xảy ra.
- **Không thể đo lường KPI và chất lượng dịch vụ:** Thiếu dữ liệu thống kê số lượng yêu cầu, thời gian hoàn thành và mức độ hài lòng để đánh giá hiệu quả xử lý.

---

## 3. Quy trình Quản lý và Khai thác Tài liệu (As-Is)

### 3.1. Tổng quan luồng hoạt động
- **Luồng lưu trữ:** Tiếp nhận tài liệu $\rightarrow$ Kiểm tra tính đầy đủ $\rightarrow$ Gắn nhãn vật lý $\rightarrow$ Phân loại/gom nhóm $\rightarrow$ Lưu trữ vào kho $\rightarrow$ Ghi nhận vào sổ giấy/Excel.
- **Luồng tìm kiếm & mượn trả:** Tra cứu thông tin trên sổ/Excel $\rightarrow$ Xác định vị trí vật lý $\rightarrow$ Tìm lấy tài liệu tại kho $\rightarrow$ Ghi sổ theo dõi mượn $\rightarrow$ Sử dụng $\rightarrow$ Hoàn trả kho và ghi nhận đã trả.

### 3.2. Vai trò & Trách nhiệm (Actors)
- **Bên nộp tài liệu (Bộ phận/CBNV):** Bàn giao hồ sơ phát sinh cho Văn thư lưu trữ và bổ sung nếu thiếu.
- **Nhân viên Hành chính – Văn thư:** Kiểm tra tính đầy đủ, dán nhãn, phân loại, xếp kho, cập nhật sổ/Excel và quản lý việc mượn – trả bản gốc.
- **Bên mượn tài liệu (Người có nhu cầu tra cứu):** Đề nghị tìm/mượn hồ sơ phục vụ công việc và có trách nhiệm hoàn trả đúng hạn.

### 3.3. Điểm quyết định (Decision Points)
- *Khi lưu trữ:* Hồ sơ đã đầy đủ thành phần chưa? Thuộc nhóm/loại tài liệu nào?
- *Khi tra cứu:* Tài liệu có tồn tại trong sổ/Excel không? Bản gốc đang ở trong kho hay đang có người mượn? Người mượn có đủ thẩm quyền tiếp cận không? 

### 3.4. Điểm nghẽn & Vấn đề tồn tại (Bottlenecks)
- **Sai lệch dữ liệu giữa sổ giấy và Excel:** Việc ghi chép thủ công trên nhiều nguồn tách rời dễ gây sai sót, trùng lặp hoặc không đồng bộ khi vị trí lưu trữ thay đổi.
- **Tốc độ tra cứu chậm:** Phải dò tìm thủ công qua danh mục rồi vào kho tìm bản giấy, phụ thuộc nhiều vào trí nhớ của nhân sự văn thư.
- **Rủi ro thất lạc và khó kiểm soát hạn trả:** Không có hệ thống nhắc hạn tự động khi tài liệu được mượn ra ngoài; khó truy vết nếu quên ghi sổ.
- **Hạn chế về phân quyền bảo mật và tìm kiếm nội dung:** Khó kiểm soát quyền xem đối với tài liệu mật; chỉ tìm được theo tên/mã cơ bản trên Excel mà không hỗ trợ tìm kiếm toàn văn.
