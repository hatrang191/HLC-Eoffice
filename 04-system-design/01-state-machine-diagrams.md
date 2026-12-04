# Sơ đồ Chuyển đổi Trạng thái (State Machine Diagrams)

Tài liệu mô tả vòng đời và các điều kiện chuyển đổi trạng thái của hai đối tượng nghiệp vụ cốt lõi trên hệ thống E-Office bằng cú pháp **Mermaid State Diagram**:
1. **Hồ sơ Trình ký (Approval Document)**
2. **Yêu cầu Dịch vụ (Service Request)**

---

## 1. Vòng đời Trạng thái Hồ sơ Trình ký

```mermaid
stateDiagram-v2
    [*] --> ChoKiemDuyet : CBNV khởi tạo trình ký

    state "Chờ kiểm duyệt" as ChoKiemDuyet
    state "Đã được chấp nhận" as DaChapNhan
    state "Chờ tham mưu" as ChoThamMuu
    state "Chờ ký duyệt" as ChoKyDuyet
    state "Đã được chấp thuận" as DaChapThuan
    state "Từ chối" as TuChoi

    ChoKiemDuyet : Trưởng phòng kiểm soát hồ sơ trình ký
    ChoThamMuu : Lấy ý kiến các phòng ban liên quan
    ChoKyDuyet : Chờ phê duyệt / ký số qua các cấp

    ChoKiemDuyet --> TuChoi : Từ chối / Không đạt yêu cầu
    ChoKiemDuyet --> DaChapNhan : Được chấp nhận kiểm soát

    DaChapNhan --> ChoThamMuu : Yêu cầu tham mưu liên phòng ban
    DaChapNhan --> ChoKyDuyet : Không yêu cầu tham mưu

    ChoThamMuu --> ChoKyDuyet : Các phòng ban xác nhận đã tham mưu

    ChoKyDuyet --> TuChoi : Cấp thẩm quyền từ chối
    ChoKyDuyet --> DaChapThuan : Đủ các cấp ký duyệt

    TuChoi --> [*]
    DaChapThuan --> [*]
```

### Bảng Giải thích Trạng thái Trình ký

| Trạng thái | Ý nghĩa nghiệp vụ | Tác nhân xử lý tiếp theo |
| :--- | :--- | :--- |
| **Chờ kiểm duyệt** | Hồ sơ vừa được CBNV khởi tạo, đang chờ Quản lý trung gian (Trưởng phòng) kiểm soát tính đầy đủ và hợp lệ. | Quản lý trung gian |
| **Đã được chấp nhận** | Hồ sơ vượt qua bước kiểm soát sơ bộ, sẵn sàng định tuyến sang bước tham mưu hoặc trình ký chính thức. | Hệ thống điều phối |
| **Chờ tham mưu** | Hồ sơ đang được gửi tới các phòng ban chuyên môn liên quan để lấy ý kiến đóng góp trước khi ký duyệt. | Phòng ban tham mưu |
| **Chờ ký duyệt** | Hồ sơ đang nằm trong hàng đợi phê duyệt/ký số của cấp có thẩm quyền (Cấp trung hoặc Cấp cao). | Quản lý trung gian / Quản lý cấp cao |
| **Đã được chấp thuận** | Hồ sơ đã được phê duyệt đầy đủ các cấp theo thẩm quyền, sẵn sàng ban hành và lưu trữ chính thức. | Trạng thái kết thúc (Thành công) |
| **Từ chối** | Hồ sơ bị trả lại hoặc từ chối ở bước kiểm soát hoặc bước phê duyệt (kèm lý do). | Trạng thái kết thúc (Từ chối) |

---

## 2. Vòng đời Trạng thái Yêu cầu Dịch vụ

```mermaid
stateDiagram-v2
    [*] --> ChoKiemDuyet : Yêu cầu được gửi (Cần duyệt)
    [*] --> TiepNhan : Yêu cầu được gửi (Không cần duyệt)

    state "Chờ kiểm duyệt" as ChoKiemDuyet
    state "Trả lại yêu cầu" as TraLai
    state "Tiếp nhận" as TiepNhan
    state "Đang xử lý" as DangXuLy
    state "Hoàn thành" as HoanThanh

    ChoKiemDuyet : Trưởng phòng kiểm duyệt yêu cầu
    DangXuLy : Nhân sự được phân công xử lý theo SLA

    ChoKiemDuyet --> TraLai : Không đạt / Từ chối duyệt
    ChoKiemDuyet --> TiepNhan : Đạt yêu cầu phê duyệt

    TiepNhan --> DangXuLy : Đầu mối phân công & nhân sự tiếp nhận
    DangXuLy --> HoanThanh : Phản hồi kết quả xử lý
    HoanThanh --> DangXuLy : Người gửi mở lại yêu cầu (trong hạn X ngày)

    TraLai --> [*]
    HoanThanh --> [*]
```

### Bảng Giải thích Trạng thái Yêu cầu

| Trạng thái | Ý nghĩa nghiệp vụ | Ghi chú SLA |
| :--- | :--- | :--- |
| **Chờ kiểm duyệt** | Yêu cầu thuộc danh mục cần phê duyệt, đang chờ Trưởng phòng của người gửi xem xét. | Chưa bắt đầu tính SLA xử lý. |
| **Trả lại yêu cầu** | Trưởng phòng từ chối phê duyệt yêu cầu (đóng vĩnh viễn kèm lý do). | Kết thúc quy trình. |
| **Tiếp nhận** | Yêu cầu đã được chuyển tới hàng đợi của phòng ban chuyên môn, chờ Đầu mối phụ trách phân công. | Chờ điều phối nhân sự. |
| **Đang xử lý** | Nhân sự chịu trách nhiệm chính đã nhận việc và đang giải quyết yêu cầu. | **Đồng hồ SLA đang chạy.** |
| **Hoàn thành** | Người xử lý đã trả kết quả công việc cho người gửi (cho phép mở lại trong vòng $X$ ngày nếu chưa đạt). | **Dừng đồng hồ SLA** và ghi nhận kết quả Đạt/Trễ hạn. |
