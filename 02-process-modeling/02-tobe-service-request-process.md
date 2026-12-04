# Mô hình hóa Quy trình Quản lý Yêu cầu Nội bộ (To-Be)

Tài liệu mô tả quy trình nghiệp vụ tương lai (To-Be) cho phân hệ **Yêu cầu dịch vụ (Service Request)** trên hệ thống E-Office, chuẩn hóa luồng tiếp nhận, kiểm duyệt, phân công, xử lý theo SLA và nghiệm thu đánh giá.

## 1. Mục tiêu & Cải tiến Nghiệp vụ
- **Điểm bắt đầu:** Người gửi yêu cầu khởi tạo yêu cầu/đề xuất trên cổng tập trung E-Office.
- **Điểm kết thúc:** Yêu cầu được xử lý hoàn tất và đóng (hoặc bị từ chối phê duyệt ngay từ đầu).
- **Giá trị cải tiến:**
  - Thay thế hoàn toàn việc nhắn tin riêng (1-1) bằng cổng tiếp nhận tập trung, tự động định tuyến theo **Loại yêu cầu**.
  - Áp dụng đồng hồ **SLA** xuyên suốt kèm cơ chế cảnh báo sớm cho người xử lý và cảnh báo vượt cấp (escalation) cho quản lý khi quá hạn.
  - Gắn trách nhiệm cá nhân minh bạch (mỗi yêu cầu chỉ có **01 người chịu trách nhiệm chính**) và lưu vết đầy đủ phục vụ đánh giá KPI.

---

## 2. Sơ đồ Quy trình Quản lý Yêu cầu (Mermaid Flowchart)

```mermaid
flowchart TD
    subgraph L1 [Người gửi yêu cầu - CBNV]
        Start((Bắt đầu)) --> B1[1. Tạo yêu cầu theo danh mục & mức ưu tiên]
        B7[7. Nhận thông báo & Đánh giá kết quả] --> G2{Cần mở lại yêu cầu?}
        G2 -- Không --> EndOK((Kết thúc: Hoàn tất))
        G2 -- Có - Trong hạn X ngày --> B8[8. Nộp yêu cầu mở lại kèm lý do]
    end

    subgraph L2 [Người kiểm duyệt - Trưởng phòng người gửi]
        B2[2. Kiểm duyệt yêu cầu]
        B2 --> G1{Phê duyệt yêu cầu?}
        G1 -- Không --> EndReject((Kết thúc: Đóng vĩnh viễn))
    end

    subgraph L3 [Đầu mối phụ trách phòng chuyên môn]
        B3[3. Gán 01 người phụ trách xử lý chính]
    end

    subgraph L4 [Người phụ trách xử lý yêu cầu]
        B4[4. Tiếp nhận yêu cầu - Trạng thái: Đang xử lý]
        B4 --> B5[5. Xử lý yêu cầu & Theo dõi cảnh báo SLA]
        B5 --> B6[6. Phản hồi kết quả & Đính kèm tài liệu]
    end

    %% Kết nối luồng
    B1 -- Loại yêu cầu cần duyệt --> B2
    B1 -- Loại yêu cầu không cần duyệt --> B3
    G1 -- Có --> B3
    B3 --> B4
    B6 --> B7
    B8 -- Tính lại SLA --> B4
```

---

## 3. Bảng Mô tả Chi tiết các Bước Nghiệp vụ

| Bước | Bước trước | Tác nhân (Actor) | Tên bước | Mô tả chi tiết hoạt động | Bước tiếp theo | Ghi chú & Quy tắc SLA |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | N/A | Người gửi yêu cầu | **Tạo yêu cầu** | Chọn **Loại yêu cầu** từ danh mục chuẩn (IT, Hành chính, Pháp lý, Dịch vụ...), nhập tiêu đề, mô tả chi tiết, chọn mức độ ưu tiên và đính kèm tệp (nếu cần). | 2 hoặc 3 | Hệ thống tự động định tuyến dựa trên cấu hình của Loại yêu cầu. Người gửi theo dõi được trạng thái bất cứ lúc nào. |
| **2** | 1 | Người kiểm duyệt | **Kiểm duyệt yêu cầu** | Áp dụng với các loại yêu cầu cấu hình *Cần phê duyệt* (Trưởng phòng của người gửi xem xét):<br>- **Có (Duyệt):** Chấp nhận và chuyển sang phòng chuyên môn (Bước 3).<br>- **Không (Từ chối):** Đóng yêu cầu vĩnh viễn kèm lý do, kết thúc quy trình. | 3 hoặc Kết thúc | Người tạo yêu cầu không được tự kiểm duyệt yêu cầu của chính mình. |
| **3** | 1 hoặc 2 | Đầu mối phụ trách | **Gán người phụ trách xử lý** | Đầu mối phòng ban chuyên môn xem hàng đợi yêu cầu gửi tới phòng mình và chỉ định **01 nhân sự chịu trách nhiệm chính** xử lý. | 4 | Quy định bắt buộc 01 đầu mối chịu trách nhiệm chính; các cá nhân khác chỉ hỗ trợ ngoài luồng. |
| **4** | 3 hoặc 8 | Người phụ trách xử lý | **Tiếp nhận yêu cầu** | Người được phân công xác nhận tiếp nhận; trạng thái yêu cầu chuyển sang **"Đang xử lý"** và hiển thị cho người gửi. | 5 | **Thời điểm tiếp nhận = Mốc bắt đầu tính đồng hồ SLA.** |
| **5** | 4 | Người phụ trách xử lý | **Xử lý yêu cầu** | Thực hiện nghiệp vụ giải quyết yêu cầu:<br>- *Gần hết hạn SLA:* Hệ thống gửi cảnh báo sớm trực tiếp cho người xử lý.<br>- *Quá hạn SLA chưa xong:* Hệ thống gửi cảnh báo vượt cấp cho Quản lý phòng ban để đôn đốc.<br>- *Hoàn thành:* Chuyển sang Bước 6. | 6 | Cảnh báo sớm đi thẳng tới người xử lý; chỉ gửi cho Quản lý khi thực sự vi phạm SLA. |
| **6** | 5 | Người phụ trách xử lý | **Phản hồi kết quả xử lý** | Trả kết quả công việc cho người gửi (nội dung phản hồi, tệp đính kèm nếu có) và cập nhật trạng thái **"Hoàn thành"**. | 7 | **Thời điểm hoàn thành = Mốc dừng SLA.** Hệ thống tự động tính thời gian xử lý thực tế và đánh giá Đạt/Trễ SLA. |
| **7** | 6 | Người gửi yêu cầu | **Nhận thông báo và đánh giá** | Nhận thông báo yêu cầu đã xử lý xong, kiểm tra kết quả và thực hiện đánh giá mức độ hài lòng. | 8 hoặc Kết thúc | Ghi nhận chỉ số hài lòng phục vụ báo cáo chất lượng dịch vụ nội bộ. |
| **8** | 7 | Người gửi yêu cầu | **Nộp yêu cầu mở lại (nếu có)** | Trong vòng **X ngày** kể từ khi yêu cầu đóng, nếu kết quả chưa đạt yêu cầu, người gửi có thể mở lại kèm lý do chính đáng. | 4 | Khi mở lại, yêu cầu quay về trạng thái xử lý và **đồng hồ SLA được tính lại**. |
