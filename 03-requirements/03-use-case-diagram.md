# Sơ đồ Use Case Tổng quan (Use Case Diagram)

Tài liệu mô tả kiến trúc chức năng tổng thể của hệ thống **Web App E-Office** thông qua sơ đồ Use Case mức 1 (Mermaid) và bảng phân rã tác nhân (Actors) cùng các hệ thống tích hợp bên ngoài.

## 1. Sơ đồ Use Case Mức 1 (Mermaid)

```mermaid
flowchart LR
    %% Tác nhân bên trái (Primary Actors)
    CBNV([👤 CBNV])
    QL([👤 Quản lý - Cấp trung & Cấp cao])
    AdminIT([👤 Admin IT])

    %% Ranh giới hệ thống (System Boundary)
    subgraph EOffice [Hệ thống Web App E-Office]
        UC1((Quản trị Tài liệu số))
        UC2((Yêu cầu dịch vụ))
        UC3((Trình ký điện tử))
        UC4((Báo cáo & Thống kê))
        UC5((Trung tâm Thông báo))
        UC6((Quản trị hệ thống E-Office))
    end

    %% Tác nhân bên phải (Secondary Actors & External Systems)
    NguoiXuLy([👤 Người xử lý yêu cầu])
    DauMoi([👤 Đầu mối phụ trách])
    VanThu([👤 Hành chính - Văn thư])

    subgraph VNPT [Hệ thống ngoài: VNPT CA]
        ExtSign((Ký số bằng chứng thư số))
    end

    subgraph EmailServer [Hệ thống ngoài: Email Server]
        ExtMail((Gửi email thông báo))
    end

    %% Kết nối tác nhân với Use Case
    CBNV --- UC1
    CBNV --- UC2
    CBNV --- UC3
    CBNV --- UC5

    VanThu --- UC1

    QL --- UC2
    QL --- UC3
    QL --- UC4
    QL --- UC5

    AdminIT --- UC5
    AdminIT --- UC6

    UC2 --- NguoiXuLy
    UC2 --- DauMoi

    UC3 --- ExtSign
    UC5 --- ExtMail
```

---

## 2. Danh sách Tác nhân & Vai trò Tương tác

| Tác nhân (Actor) | Loại tác nhân | Nhóm chức năng tương tác chính |
| :--- | :--- | :--- |
| **Cán bộ nhân viên (CBNV)** | Tác nhân chính (Primary) | Đăng tải/tra cứu tài liệu nội bộ, tạo yêu cầu dịch vụ, khởi tạo trình ký, theo dõi tiến độ và nhận thông báo. |
| **Hành chính – Văn thư** | Tác nhân chính (Primary) | Đăng tải, ban hành, phân loại, gán nhãn và quản lý hiệu lực kho tài liệu chung toàn công ty. |
| **Quản lý (Cấp trung & Cấp cao)** | Tác nhân chính (Primary) | Kiểm soát, tham mưu, phê duyệt/từ chối trình ký, ủy quyền duyệt, kiểm duyệt yêu cầu và xem báo cáo hiệu suất. |
| **Đầu mối phụ trách** | Tác nhân nghiệp vụ | Tiếp nhận hàng đợi yêu cầu của phòng ban chuyên môn và phân công nhân sự chịu trách nhiệm xử lý chính. |
| **Người xử lý yêu cầu** | Tác nhân nghiệp vụ | Tiếp nhận yêu cầu được giao, thực hiện xử lý theo SLA và phản hồi kết quả cho người gửi. |
| **Admin IT** | Tác nhân quản trị | Quản lý tài khoản người dùng, thiết lập phân quyền theo vai trò (RBAC), cấu hình luồng nghiệp vụ/SLA và tra cứu nhật ký truy cập (Audit Log). |
| **Hệ thống VNPT CA** | Hệ thống ngoài (External) | Cung cấp hạ tầng xác thực và ký số điện tử hợp pháp trên các văn bản trình ký. |
| **Email Server** | Hệ thống ngoài (External) | Gửi email thông báo tự động khi có hồ sơ chờ duyệt, yêu cầu mới hoặc cảnh báo sắp/đã quá hạn SLA. |
