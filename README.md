# Hệ thống Văn phòng Điện tử (E-Office) — Tài liệu Phân tích Nghiệp vụ (BA)

Bộ tài liệu phân tích nghiệp vụ (Business Analysis Documentation) phục vụ dự án chuyển đổi số quản lý tài liệu, quy trình trình ký và quản lý yêu cầu nội bộ cho **Công ty Bất động sản Hai Lúa Corp (HLC)**.

## Cấu trúc thư mục

```text
e-office-ba-docs/
├── README.md                                           # Tổng quan dự án và hướng dẫn cấu trúc tài liệu
├── 01-business-analysis/                               # Phân tích bối cảnh, hiện trạng & kiến thức nghiệp vụ
│   ├── 01-baccm-analysis.md                            # Khung phân tích cốt lõi BACCM (Bản cập nhật mới nhất)
│   ├── 02-project-initiation-and-domain.md             # Scope, Business Case, FURPS, Stakeholders, Risks & Pháp lý
│   └── 03-as-is-process-analysis.md                    # Phân tích quy trình hiện trạng (As-Is) & Điểm nghẽn
├── 02-process-modeling/                                # Mô hình hóa quy trình tương lai (To-Be) kèm sơ đồ Mermaid
│   ├── 01-tobe-approval-process.md                     # Quy trình Trình ký & Phê duyệt (To-Be)
│   ├── 02-tobe-service-request-process.md              # Quy trình Quản lý & Xử lý Yêu cầu nội bộ (To-Be)
│   └── 03-tobe-document-management-process.md          # Quy trình Quản lý, Ban hành & Lưu trữ Tài liệu (To-Be)
├── 03-requirements/                                    # Yêu cầu chức năng, User Stories & Đặc tả Use Case
│   ├── 01-function-feature-mapping.md                  # Bảng ánh xạ Chức năng – Tính năng (Function–Feature Mapping)
│   ├── 02-user-stories-backlog.md                      # Danh sách User Stories theo Role & Epic (Bản chuẩn hóa)
│   ├── 03-use-case-diagram.md                          # Sơ đồ Use Case tổng quan (Mermaid) & Phân rã tác nhân
│   ├── 04-uc-spec-document-management.md               # Đặc tả Use Case phân hệ Quản lý Tài liệu
│   ├── 05-uc-spec-approval-and-request.md              # Đặc tả Use Case phân hệ Trình ký & Yêu cầu dịch vụ
│   └── 06-uc-spec-system-admin.md                      # Đặc tả Use Case phân hệ Quản trị Hệ thống & Phân quyền
└── 04-system-design/                                   # Thiết kế luồng trạng thái & Cơ sở dữ liệu mức khái niệm
    ├── 01-state-machine-diagrams.md                    # Sơ đồ chuyển đổi trạng thái (State Machine) Trình ký & Yêu cầu
    └── 02-entity-relationship-diagram.md               # Sơ đồ thực thể liên kết (ERD) cơ sở dữ liệu E-Office
```

## Tóm tắt phạm vi nghiệp vụ

1. **Quản lý và khai thác tập trung toàn bộ tài liệu:** Số hóa, phân loại, gán nhãn, quản lý phiên bản, hiệu lực và phân quyền truy cập tài liệu nội bộ phòng ban cũng như văn bản chung toàn công ty.
2. **Số hóa và kiểm soát quy trình trình ký:** Thiết lập luồng trình ký điện tử đa cấp (từ khởi tạo, kiểm soát, tham mưu liên phòng ban đến phê duyệt cấp trung/cấp cao và ký số VNPT).
3. **Quản lý và theo dõi yêu cầu nội bộ (Service Request):** Chuẩn hóa cổng tiếp nhận yêu cầu liên phòng ban theo danh mục, định tuyến tự động đến đầu mối phụ trách và giám sát tiến độ bằng SLA.
4. **Quản trị hệ thống & Báo cáo:** Quản lý tài khoản, phân quyền theo vai trò (RBAC), cấu hình luồng nghiệp vụ, ghi nhận nhật ký truy cập (Audit Log) và dashboard thống kê hiệu suất.

---
*Lưu ý: Toàn bộ sơ đồ quy trình (BPMN/Flowchart), Use Case Diagram, Activity Diagram, State Machine Diagram và ERD trong bộ tài liệu này đều được chuẩn hóa bằng cú pháp **Mermaid** để hiển thị trực tiếp trên GitHub.*
