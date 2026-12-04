# Mô hình hóa Quy trình Quản lý, Ban hành & Lưu trữ Tài liệu (To-Be)

Tài liệu mô tả quy trình nghiệp vụ tương lai (To-Be) cho phân hệ **Quản lý Tài liệu số** trên hệ thống E-Office, bao gồm hai luồng nghiệp vụ chính:
1. **Quy trình Ban hành & Lưu trữ Tài liệu chung toàn công ty** (do Văn thư kiểm soát và phát hành).
2. **Quy trình Quản lý & Lưu trữ Tài liệu nội bộ phòng ban** (do CBNV và Lãnh đạo phòng ban quản lý).

---

## 1. Quy trình Ban hành & Lưu trữ Tài liệu chung (Văn thư)

### 1.1. Mục tiêu & Outcome
- **Outcome:** Tài liệu chính thức của công ty được số hóa, ban hành và lưu trữ tập trung với đầy đủ siêu dữ liệu quản lý (số hiệu, trích yếu, loại hình, phiên bản, ngày hiệu lực, đơn vị ban hành...) để toàn thể CBNV tra cứu thống nhất và dùng đúng phiên bản hiện hành.

### 1.2. Sơ đồ Quy trình (Mermaid Flowchart)

```mermaid
flowchart TD
    subgraph U1 [Cán bộ nhân viên - CBNV]
        Start((Bắt đầu)) --> S1[1. Gửi văn bản đã ban hành & phụ lục]
        S7[7. Bổ sung & gửi lại tài liệu thiếu]
        S11[11. Truy cập & đọc tài liệu theo phân quyền] --> End((Kết thúc))
    end

    subgraph U2 [Văn thư]
        S2[2. Tiếp nhận tài liệu] --> S5[5. Kiểm tra tính đầy đủ & pháp lý]
        S5 --> D1{Đủ trang, phụ lục & hợp lệ?}
        D1 -- Cần bổ sung --> S6[6. Yêu cầu bổ sung thông tin]
        D1 -- Đạt --> S3[3. Xác định dạng tài liệu]
        S3 --> D2{Dạng tài liệu?}
        D2 -- Bản giấy --> S4[4. Scan tài liệu thành file điện tử]
        D2 -- File điện tử --> S8[8. Upload tài liệu lên hệ thống]
        S4 --> S8
        S8 --> S9[9. Phân loại, gán nhãn & nhập metadata]
        S9 --> S10[10. Ban hành & lưu trữ chính thức]
    end

    %% Luồng kết nối
    S1 --> S2
    S6 --> S7
    S7 --> S5
    S10 --> S11
```

### 1.3. Bảng Mô tả Chi tiết các Bước

| Bước | Bước trước | Tác nhân | Tên bước | Mô tả chi tiết | Bước tiếp theo | Ghi chú |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | N/A | CBNV | **Gửi tài liệu** | Gửi văn bản đã được phê duyệt/ban hành cùng các phụ lục đính kèm cho bộ phận Văn thư để lưu trữ tập trung. | 2 | — |
| **2** | 1 | Văn thư | **Tiếp nhận tài liệu** | Tiếp nhận hồ sơ văn bản từ các đơn vị/CBNV gửi đến. | 3 | — |
| **3** | 2 | Văn thư | **Xác định dạng tài liệu** | Kiểm tra định dạng tài liệu đầu vào:<br>- Bản giấy $ightarrow$ Chuyển Bước 4.<br>- File điện tử đã ký số $ightarrow$ Chuyển Bước 5. | 4 hoặc 5 | — |
| **4** | 3 | Văn thư | **Scan tài liệu** | Thực hiện số hóa (scan/OCR) văn bản bản giấy thành tệp điện tử chuẩn (PDF). | 5 | Áp dụng cho hồ sơ bản cứng. |
| **5** | 3, 4, 7 | Văn thư | **Kiểm tra tài liệu** | Đối chiếu số trang, phụ lục và tính hợp lệ/chữ ký của bản cần lưu:<br>- **Đạt:** Chuyển Bước 8.<br>- **Cần bổ sung:** Chuyển Bước 6. | 6 hoặc 8 | — |
| **6** | 5 | Văn thư | **Yêu cầu bổ sung** | Thông báo cụ thể phần tài liệu hoặc phụ lục còn thiếu để CBNV hoàn thiện. | 7 | Văn thư không tự ý chỉnh sửa nội dung văn bản đã ban hành. |
| **7** | 6 | CBNV | **Bổ sung và gửi lại tài liệu** | Hoàn thiện phần hồ sơ thiếu sót và gửi lại cho Văn thư kiểm tra. | 5 | Quay lại bước kiểm tra. |
| **8** | 5 | Văn thư | **Upload tài liệu** | Tải tệp tài liệu điện tử hợp lệ lên kho tài liệu chung của hệ thống E-Office. | 9 | — |
| **9** | 8 | Văn thư | **Phân loại, gán nhãn** | Chọn nhóm tài liệu, nhập số/ký hiệu văn bản, trích yếu, ngày ban hành, đơn vị ban hành và thiết lập liên kết thay thế văn bản cũ (nếu có). | 10 | Nếu thay thế văn bản cũ, hệ thống tự động chuyển văn bản cũ sang trạng thái *Hết hiệu lực*. |
| **10** | 9 | Văn thư | **Lưu trữ & Ban hành tài liệu** | Lưu chính thức tài liệu, phụ lục và siêu dữ liệu lên hệ thống để phát hành toàn công ty. | 11 | — |
| **11** | 10 | CBNV | **Đọc tài liệu** | CBNV tra cứu, xem và khai thác tài liệu theo danh mục và quyền truy cập được cấp. | Kết thúc | — |

---

## 2. Quy trình Quản lý & Lưu trữ Tài liệu Nội bộ Phòng ban

### 2.1. Sơ đồ Quy trình (Mermaid Flowchart)

```mermaid
flowchart TD
    subgraph P1 [CBNV nội bộ phòng ban]
        AStart((Bắt đầu: Phát sinh tài liệu)) --> B1[1. Đề xuất đăng tải tài liệu nội bộ]
        B5[5. Sử dụng & cập nhật phiên bản tài liệu] --> B6[6. Gửi đề nghị lưu trữ chính thức sau xử lý]
    end

    subgraph P2 [Lãnh đạo phòng ban / Bộ phận chuyên môn]
        B2[2. Xét duyệt & Phân loại, thiết lập phân quyền]
        B2 --> G1{Chấp nhận tài liệu?}
        G1 -- Không chấp nhận --> AEnd1((Kết thúc: Từ chối))
        G1 -- Chấp nhận --> B3[3. Lưu trữ tài liệu trên E-Office & Chia sẻ link]
        B7[7. Kiểm tra & Lưu trữ chính thức vào kho chung] --> AEnd2((Kết thúc: Hoàn tất))
    end

    %% Luồng kết nối
    B1 --> B2
    B3 --> B5
    B6 --> B7
```

### 2.2. Bảng Mô tả Chi tiết các Bước

| Bước | Bước trước | Tác nhân | Tên bước | Mô tả chi tiết | Bước tiếp theo | Ghi chú |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | N/A | CBNV | **Đề xuất đăng tải tài liệu** | CBNV tiếp nhận tài liệu phát sinh (hồ sơ đối tác, biên bản làm việc...) và tải lên hệ thống để đề xuất lưu trữ nội bộ phòng ban. | 2 | Điểm bắt đầu quy trình. |
| **2** | 1 | Lãnh đạo phòng ban | **Phân loại và phân quyền bảo mật** | Xác định loại tài liệu, phòng ban sở hữu, dự án liên quan và thiết lập giới hạn quyền truy cập cho nội bộ phòng ban. | 3 | Mức độ bảo mật là cơ sở kiểm soát truy cập khi tra cứu. |
| **3** | 2 | Lãnh đạo phòng ban | **Lưu trữ trên hệ thống E-Office** | Khai báo đầy đủ siêu dữ liệu và lưu tài liệu tập trung tại một nguồn duy nhất trên hệ thống. | 4 | Loại bỏ tình trạng lưu file rải rác trên máy cá nhân. |
| **4** | 3 | Lãnh đạo phòng ban / CBNV | **Chia sẻ link xem tài liệu** | Chia sẻ đường dẫn truy cập tài liệu cho các cá nhân/phòng ban có liên quan trong phạm vi được phân quyền để phối hợp xử lý. | 5 | Giảm việc gửi file đính kèm qua lại gây phân mảnh phiên bản. |
| **5** | 4 | CBNV liên quan | **Sử dụng & Cập nhật nội dung** | Các bên phối hợp sử dụng và cập nhật trực tiếp phiên bản mới lên hệ thống để mọi người luôn tiếp cận bản mới nhất. | 6 | Hệ thống tự động lưu lịch sử các phiên bản (v1, v2...). |
| **6** | 5 | CBNV | **Gửi đề nghị lưu trữ chính thức** | Sau khi tài liệu hoàn tất quá trình xử lý nghiệp vụ, CBNV gửi đề nghị chốt lưu trữ chính thức. | 7 | — |
| **7** | 6 | Lãnh đạo / Phòng chuyên môn | **Kiểm tra & Lưu trữ vào kho chung** | Rà soát tính đầy đủ của hồ sơ và thông tin khai báo; xác nhận khóa chỉnh sửa và lưu trữ chính thức vào kho chung theo phân quyền. | Kết thúc | Bản điện tử chính thức dùng làm căn cứ tra cứu lâu dài. |
