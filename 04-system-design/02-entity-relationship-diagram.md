# Sơ đồ Thực thể Liên kết (Entity Relationship Diagram - ERD)

Tài liệu mô tả mô hình dữ liệu mức khái niệm và logic (ERD) của hệ thống **E-Office** bằng cú pháp **Mermaid ER Diagram**, bao quát 4 cụm dữ liệu chính:
1. **Quản trị người dùng & Phân quyền** (`PHONG_BAN`, `NGUOI_DUNG`, `NHOM_NGUOI_DUNG`)
2. **Quản lý Tài liệu Văn thư & Phòng ban** (`THU_MUC_*`, `TAI_LIEU_*`, `LOAI_TAI_LIEU_*`, `PHAN_QUYEN_*`, `NHAT_KY_DOC_TAI_LIEU`)
3. **Quản lý Trình ký điện tử** (`TRINH_KY`, `QUY_TRINH_TRINH_KY`, `LICH_SU_PHE_DUYET`)
4. **Quản lý Yêu cầu dịch vụ** (`LOAI_YEU_CAU`, `YEU_CAU`, `LICH_SU_YEU_CAU`)

---

## 1. Sơ đồ ERD Tổng thể (Mermaid)

```mermaid
erDiagram
    %% Cụm 1: Tổ chức & Người dùng
    PHONG_BAN {
        string ma_phong_ban PK
        string ten_phong_ban
        string trang_thai_hoat_dong
    }

    NGUOI_DUNG {
        string ma_nguoi_dung PK
        string ho_va_ten
        string email
        string ma_phong_ban FK
        string ten_dang_nhap
        string mat_khau_ma_hoa
        string trang_thai_tai_khoan
    }

    NHOM_NGUOI_DUNG {
        string ma_nhom PK
        string ten_nhom
        string vai_tro
        string mo_ta
    }

    NGUOI_DUNG_NHOM {
        string ma_nguoi_dung FK
        string ma_nhom FK
    }

    PHONG_BAN ||--o{ NGUOI_DUNG : "trực thuộc"
    NGUOI_DUNG ||--o{ NGUOI_DUNG_NHOM : "tham gia"
    NHOM_NGUOI_DUNG ||--o{ NGUOI_DUNG_NHOM : "bao gồm"

    %% Cụm 2: Tài liệu Văn thư (Tài liệu chung)
    LOAI_TAI_LIEU_VAN_THU {
        string ma_loai_tai_lieu PK
        string ten_loai
        string mo_ta
        datetime ngay_tao
    }

    THU_MUC_VAN_THU {
        string ma_thu_muc PK
        string ten_thu_muc
        string mo_ta
        string nguoi_tao FK
        datetime ngay_tao
    }

    TAI_LIEU_VAN_THU {
        string ma_tai_lieu_van_thu PK
        string ten_tai_lieu
        string ma_loai_tai_lieu FK
        string phien_ban_tai_lieu
        string nguoi_tao FK
        datetime ngay_tao
        string trang_thai
    }

    THU_MUC_TAI_LIEU_VAN_THU {
        string ma_thu_muc FK
        string ma_tai_lieu_van_thu FK
    }

    PHAN_QUYEN_THU_MUC_VAN_THU {
        string ma_thu_muc FK
        string ma_nhom FK
        string muc_quyen
        datetime ngay_cap
    }

    PHAN_QUYEN_TAI_LIEU_VAN_THU {
        string ma_tai_lieu FK
        string ma_nhom FK
        string muc_quyen
        datetime ngay_cap
    }

    LOAI_TAI_LIEU_VAN_THU ||--o{ TAI_LIEU_VAN_THU : "phân loại"
    NGUOI_DUNG ||--o{ TAI_LIEU_VAN_THU : "ban hành"
    THU_MUC_VAN_THU ||--o{ THU_MUC_TAI_LIEU_VAN_THU : "chứa"
    TAI_LIEU_VAN_THU ||--o{ THU_MUC_TAI_LIEU_VAN_THU : "nằm trong"
    THU_MUC_VAN_THU ||--o{ PHAN_QUYEN_THU_MUC_VAN_THU : "được phân quyền"
    NHOM_NGUOI_DUNG ||--o{ PHAN_QUYEN_THU_MUC_VAN_THU : "nhận quyền"
    TAI_LIEU_VAN_THU ||--o{ PHAN_QUYEN_TAI_LIEU_VAN_THU : "được phân quyền"
    NHOM_NGUOI_DUNG ||--o{ PHAN_QUYEN_TAI_LIEU_VAN_THU : "nhận quyền"

    %% Cụm 3: Tài liệu Phòng ban (Tài liệu nội bộ)
    LOAI_TAI_LIEU_PHONG_BAN {
        string ma_loai_tai_lieu PK
        string ten_loai
        string mo_ta
        datetime ngay_tao
    }

    THU_MUC_PHONG_BAN {
        string ma_thu_muc PK
        string ten_thu_muc
        string mo_ta
        string nguoi_tao FK
        datetime ngay_tao
    }

    TAI_LIEU_PHONG_BAN {
        string ma_tai_lieu_phong_ban PK
        string ten_tai_lieu
        string ma_loai_tai_lieu FK
        string phien_ban_tai_lieu
        string nguoi_tao FK
        datetime ngay_tao
        string trang_thai
    }

    THU_MUC_TAI_LIEU_PHONG_BAN {
        string ma_thu_muc FK
        string ma_tai_lieu FK
    }

    PHAN_QUYEN_THU_MUC_PHONG_BAN {
        string ma_phong_ban FK
        string ma_thu_muc FK
        string ma_nhom FK
        string muc_quyen
        datetime ngay_cap
    }

    PHAN_QUYEN_TAI_LIEU_PHONG_BAN {
        string ma_phong_ban FK
        string ma_tai_lieu FK
        string ma_nhom FK
        string muc_quyen
        datetime ngay_cap
    }

    LOAI_TAI_LIEU_PHONG_BAN ||--o{ TAI_LIEU_PHONG_BAN : "phân loại"
    NGUOI_DUNG ||--o{ TAI_LIEU_PHONG_BAN : "tạo"
    THU_MUC_PHONG_BAN ||--o{ THU_MUC_TAI_LIEU_PHONG_BAN : "chứa"
    TAI_LIEU_PHONG_BAN ||--o{ THU_MUC_TAI_LIEU_PHONG_BAN : "nằm trong"
    PHONG_BAN ||--o{ PHAN_QUYEN_THU_MUC_PHONG_BAN : "sở hữu"
    THU_MUC_PHONG_BAN ||--o{ PHAN_QUYEN_THU_MUC_PHONG_BAN : "được phân quyền"
    NHOM_NGUOI_DUNG ||--o{ PHAN_QUYEN_THU_MUC_PHONG_BAN : "nhận quyền"
    PHONG_BAN ||--o{ PHAN_QUYEN_TAI_LIEU_PHONG_BAN : "sở hữu"
    TAI_LIEU_PHONG_BAN ||--o{ PHAN_QUYEN_TAI_LIEU_PHONG_BAN : "được phân quyền"
    NHOM_NGUOI_DUNG ||--o{ PHAN_QUYEN_TAI_LIEU_PHONG_BAN : "nhận quyền"

    %% Nhật ký truy cập tài liệu
    NHAT_KY_DOC_TAI_LIEU {
        string ma_nhat_ky PK
        string ma_tai_lieu_phong_ban FK
        string ma_nguoi_dung FK
        datetime thoi_gian_doc
        string ma_tai_lieu_van_thu FK
    }

    NGUOI_DUNG ||--o{ NHAT_KY_DOC_TAI_LIEU : "thực hiện"
    TAI_LIEU_PHONG_BAN ||--o{ NHAT_KY_DOC_TAI_LIEU : "được ghi log"
    TAI_LIEU_VAN_THU ||--o{ NHAT_KY_DOC_TAI_LIEU : "được ghi log"

    %% Cụm 4: Trình ký điện tử
    TRINH_KY {
        string ma_trinh_ky PK
        string tieu_de
        text noi_dung_trinh
        string trang_thai
        datetime ngay_tao
        datetime ngay_duoc_duyet
        string nguoi_trinh FK
    }

    QUY_TRINH_TRINH_KY {
        string ma_trinh_ky FK
        string vai_tro
        string ma_nguoi_dung FK
    }

    LICH_SU_PHE_DUYET {
        string ma_trinh_ky FK
        string nguoi_thuc_hien FK
        string loai_hanh_dong
        datetime thoi_diem_thuc_hien
        string ket_qua
        text ly_do_noi_dung
    }

    NGUOI_DUNG ||--o{ TRINH_KY : "khởi tạo"
    TRINH_KY ||--o{ QUY_TRINH_TRINH_KY : "cấu hình luồng"
    NGUOI_DUNG ||--o{ QUY_TRINH_TRINH_KY : "tham gia duyệt"
    TRINH_KY ||--o{ LICH_SU_PHE_DUYET : "lưu vết"
    NGUOI_DUNG ||--o{ LICH_SU_PHE_DUYET : "thao tác"

    %% Cụm 5: Yêu cầu dịch vụ
    LOAI_YEU_CAU {
        string ma_loai_yeu_cau PK
        string ten_loai_yeu_cau
        text mo_ta
        int thoi_gian_xu_ly_chuan_gio
        string trang_thai_ap_dung
        string ma_phong_ban FK
    }

    YEU_CAU {
        string ma_yeu_cau PK
        string tieu_de
        text mo_ta
        string ma_loai_yeu_cau FK
        string muc_uu_tien
        string trang_thai
        int so_lan_mo_lai
        datetime ngay_tao
        datetime ngay_hoan_thanh
        datetime han_xu_ly
        string nguoi_tao FK
    }

    LICH_SU_YEU_CAU {
        string ma_lich_su_yeu_cau PK
        string ma_yeu_cau FK
        string loai_hanh_dong
        datetime thoi_diem_thuc_hien
        string nguoi_duoc_giao FK
        string nguoi_thuc_hien FK
        text ghi_chu
    }

    PHONG_BAN ||--o{ LOAI_YEU_CAU : "phụ trách"
    LOAI_YEU_CAU ||--o{ YEU_CAU : "phân loại"
    NGUOI_DUNG ||--o{ YEU_CAU : "tạo"
    YEU_CAU ||--o{ LICH_SU_YEU_CAU : "lưu vết"
    NGUOI_DUNG ||--o{ LICH_SU_YEU_CAU : "được giao / thực hiện"
```

---

## 2. Mô tả Các Thực thể Cốt lõi

1. **Nhóm Quản trị & Phân quyền (`PHONG_BAN`, `NGUOI_DUNG`, `NHOM_NGUOI_DUNG`):** Quản lý cơ cấu tổ chức phòng ban, thông tin định danh tài khoản nhân sự và mô hình phân quyền theo nhóm/vai trò (RBAC).
2. **Nhóm Kho Tài liệu (`TAI_LIEU_VAN_THU`, `TAI_LIEU_PHONG_BAN`, `THU_MUC_*`, `PHAN_QUYEN_*`):** Tách bạch rõ kho văn bản chính thức toàn công ty (do Văn thư quản lý) và kho tài liệu làm việc nội bộ của từng phòng ban, đi kèm bảng phân quyền chi tiết tới từng thư mục/tài liệu và bảng `NHAT_KY_DOC_TAI_LIEU` phục vụ Audit Log.
3. **Nhóm Trình ký (`TRINH_KY`, `QUY_TRINH_TRINH_KY`, `LICH_SU_PHE_DUYET`):** Lưu trữ thông tin hồ sơ trình ký, cấu hình danh sách người kiểm soát/tham mưu/phê duyệt theo từng bước và toàn bộ lịch sử thao tác, lý do phê duyệt/từ chối.
4. **Nhóm Yêu cầu dịch vụ (`LOAI_YEU_CAU`, `YEU_CAU`, `LICH_SU_YEU_CAU`):** Lưu danh mục loại yêu cầu gắn với phòng ban chuyên môn và ngưỡng SLA chuẩn (tính theo giờ), theo dõi hạn xử lý (`han_xu_ly`), số lần mở lại (`so_lan_mo_lai`) và lịch sử luân chuyển/xử lý.
