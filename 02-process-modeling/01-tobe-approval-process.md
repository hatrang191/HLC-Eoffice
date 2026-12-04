# Mô hình hóa Quy trình Trình ký & Phê duyệt (To-Be)

Tài liệu mô tả quy trình nghiệp vụ tương lai (To-Be) cho phân hệ **Trình ký điện tử** trên hệ thống E-Office, bao gồm sơ đồ luồng nghiệp vụ chuẩn (BPMN Swimlane) và bảng mô tả chi tiết từng bước thực hiện.

## 1. Mục tiêu & Phạm vi Quy trình
- **Điểm bắt đầu:** Cán bộ nhân viên (CBNV) phát sinh nhu cầu trình ký và khởi tạo hồ sơ trên hệ thống E-Office.
- **Điểm kết thúc:** Hồ sơ được phê duyệt hoàn tất (ban hành/lưu trữ chính thức) hoặc bị từ chối kèm lý do thông báo cho người trình.
- **Giá trị cải tiến:** Loại bỏ luân chuyển giấy tờ vật lý, hỗ trợ tham mưu liên phòng ban trực tuyến, phân cấp thẩm quyền rõ ràng (Cấp trung / Cấp cao), hỗ trợ ủy quyền phê duyệt và theo dõi trạng thái minh bạch xuyên suốt.

---

## 2. Sơ đồ Quy trình Trình ký (Mermaid Flowchart)

```mermaid
flowchart TD
    %% Định nghĩa các làn (Swimlanes) theo vai trò
    subgraph S1 [Người trình - CBNV]
        Start((Bắt đầu: Có nhu cầu trình)) --> B1[1. Khởi tạo trình ký & đính kèm tài liệu]
        B1 --> B2[2. Xác định loại văn bản & thẩm quyền phê duyệt]
        B2 --> G1{Cần tham mưu trước?}
        B13[13. Xem lý do từ chối] --> EndReject((Kết thúc: Từ chối))
        B14[14. Ban hành hoặc lưu trữ tài liệu] --> EndApprove((Kết thúc: Hoàn tất))
    end

    subgraph S2 [Phòng ban tham mưu]
        B6[6. Xem xét & đưa ý kiến tham mưu]
    end

    subgraph S3 [Quản lý trung gian - Lãnh đạo phòng ban]
        B4[4. Tiếp nhận & Kiểm soát trình ký]
        B4 --> G2{Hồ sơ đạt yêu cầu?}
        G2 -- Không đạt --> B7[7. Trả lại trình ký kèm lý do]
        G2 -- Đạt --> G3{Cần tham mưu bổ sung?}
        G3 -- Có --> B6
        G3 -- Không --> G4{Kiểm tra thẩm quyền}
        G4 -- Trong thẩm quyền --> B8[8. Phê duyệt cấp trung]
        B8 --> G5{Quyết định cấp trung?}
        G5 -- Phê duyệt --> B14
        G5 -- Từ chối --> B13
    end

    subgraph S4 [Quản lý cấp cao]
        B10[10. Tiếp nhận & Kiểm soát trình ký]
        B10 --> B12[12. Ra quyết định cấp cao]
        B12 --> G6{Quyết định cấp cao?}
        G6 -- Phê duyệt --> B14
        G6 -- Từ chối --> B13
    end

    %% Luồng kết nối liên làn
    G1 -- Có --> B6
    G1 -- Không --> B4
    B6 --> B4
    B7 --> B1
    G4 -- Vượt thẩm quyền --> B10
```

---

## 3. Bảng Mô tả Chi tiết các Bước Nghiệp vụ

*(Ghi chú: Các bước tự động điều phối và gửi thông báo được hệ thống thực hiện ngầm giữa các tác nhân)*

| Bước | Bước trước | Tác nhân (Actor) | Tên bước | Mô tả chi tiết hoạt động | Bước tiếp theo | Ghi chú nghiệp vụ |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | N/A | Cán bộ nhân viên | **Khởi tạo trình ký** | CBNV khởi tạo tờ trình/đề xuất trên E-Office, nhập thông tin hồ sơ và đính kèm các tài liệu căn cứ liên quan. | 2 | Điểm bắt đầu quy trình. |
| **2** | 1 | Cán bộ nhân viên | **Xác định loại văn bản & thẩm quyền phê duyệt** | CBNV chọn loại văn bản để hệ thống thiết lập luồng xử lý và cấp thẩm quyền phê duyệt tương ứng. | 3 | Loại văn bản quyết định luồng đi và cấp duyệt cuối cùng. |
| **3** | 2 | Hệ thống | **Chuyển trình ký đến Quản lý trung gian** | Hệ thống tự động đẩy hồ sơ trình ký vào hàng đợi xử lý của Quản lý trung gian (hoặc phòng tham mưu nếu cần lấy ý kiến trước). | 4 | Tự động ghi nhận lịch sử chuyển bước. |
| **4** | 3 | Quản lý trung gian | **Tiếp nhận trình ký** | Quản lý trung gian mở danh sách hồ sơ chờ xử lý và xem chi tiết tờ trình cùng tài liệu đính kèm. | 5 | — |
| **5** | 4 | Quản lý trung gian | **Kiểm soát trình ký** | Kiểm tra tính đầy đủ, hợp lệ về thể thức và nội dung hồ sơ:<br>- **Đạt yêu cầu:** Chuyển sang bước 8.<br>- **Không đạt yêu cầu:** Chuyển sang bước 7.<br>- **Cần tham mưu liên phòng ban:** Chuyển sang bước 6. | 6 / 7 / 8 | Đảm bảo nguyên tắc Maker – Checker trước khi ra quyết định. |
| **6** | 5 | Phòng ban tham mưu | **Tham mưu liên phòng ban (nếu cần)** | Bộ phận chuyên môn liên quan tiếp nhận hồ sơ, xem xét và phản hồi ý kiến tham mưu trên hệ thống trước khi lãnh đạo quyết định. | 8 (hoặc 4) | Chỉ áp dụng đối với văn bản cần lấy ý kiến liên phòng ban. |
| **7** | 5 / 6 | Quản lý trung gian | **Trả lại trình ký** | Xác nhận hồ sơ chưa đạt yêu cầu, trả lại kèm lý do cụ thể để CBNV chỉnh sửa và trình lại. | 1 | Quay lại bước khởi tạo/chỉnh sửa. |
| **8** | 5 / 6 | Quản lý trung gian | **Ra quyết định (Cấp trung)** | Quản lý trung gian phê duyệt hoặc từ chối tờ trình:<br>- **Phê duyệt (trong thẩm quyền):** Hoàn tất quy trình (Bước 14).<br>- **Phê duyệt (vượt thẩm quyền):** Chuyển tiếp lên Quản lý cấp cao (Bước 9).<br>- **Từ chối:** Chuyển sang Bước 13. | 9 / 13 / 14 | Người phê duyệt vắng mặt có thể **ủy quyền** cho người khác xử lý thay mà không làm thay đổi luồng chính. |
| **9** | 8 | Hệ thống | **Chuyển trình ký lên Quản lý cấp cao** | Hệ thống tự động chuyển hồ sơ đã được cấp trung thông qua vào danh sách chờ duyệt của Quản lý cấp cao. | 10 | — |
| **10** | 9 | Quản lý cấp cao | **Tiếp nhận trình ký** | Quản lý cấp cao mở danh sách hồ sơ cần xử lý trên Web hoặc Mobile App. | 11 | — |
| **11** | 10 | Quản lý cấp cao | **Kiểm soát trình ký** | Xem xét nội dung tờ trình, tài liệu đính kèm, ý kiến tham mưu và kết quả kiểm soát ở cấp trung. | 12 | — |
| **12** | 11 | Quản lý cấp cao | **Ra quyết định (Cấp cao)** | Quản lý cấp cao thực hiện ký duyệt hoặc từ chối:<br>- **Phê duyệt:** Chuyển sang Bước 14.<br>- **Từ chối:** Chuyển sang Bước 13. | 13 / 14 | Hỗ trợ ký số tích hợp chứng thư số VNPT. |
| **13** | 8 / 12 | Hệ thống | **Thông báo từ chối** | Hệ thống cập nhật trạng thái **"Từ chối"**, gửi thông báo kèm lý do từ chối đến người trình ký. | Kết thúc | Kết thúc quy trình (hồ sơ bị từ chối). |
| **14** | 8 / 12 | Hệ thống & CBNV | **Cập nhật hoàn tất & Ban hành/Lưu trữ** | Hệ thống cập nhật trạng thái **"Đã được chấp thuận"**, ghi nhận lịch sử phê duyệt; CBNV/Văn thư thực hiện ban hành hoặc lưu trữ chính thức. | Kết thúc | Kết thúc quy trình (hồ sơ được thông qua). |
| **—** | Xuyên suốt (1 $
ightarrow$ 14) | Cán bộ nhân viên | **Theo dõi trạng thái trình ký** | Trong suốt quá trình xử lý, CBNV có thể tra cứu trực quan hồ sơ đang ở bước nào, ai đang giữ và xem toàn bộ lịch sử phản hồi. | — | Hoạt động giám sát xuyên suốt, không phải bước tuần tự. |
