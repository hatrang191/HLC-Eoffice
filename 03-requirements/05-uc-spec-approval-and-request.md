# Đặc tả Use Case — Phân hệ Trình ký & Yêu cầu Dịch vụ

Tài liệu đặc tả chi tiết các Use Case thuộc phân hệ **Trình ký điện tử** và **Quản lý Yêu cầu dịch vụ**, kèm theo sơ đồ hoạt động (Activity Diagram) bằng Mermaid cho luồng tạo yêu cầu:
- **UC-APP-01:** Trình ký tài liệu
- **UC-REQ-01:** Tạo yêu cầu dịch vụ
- **UC-REQ-02:** Phân công yêu cầu
- **UC-REQ-03:** Phản hồi yêu cầu

---

## 1. UC-APP-01: Trình ký tài liệu

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-APP-01` |
| **Use Case Name** | Trình ký tài liệu |
| **Actor** | CBNV (Người trình), Quản lý trung gian, Quản lý cấp cao, Phòng ban tham mưu |
| **Description** | Cho phép CBNV khởi tạo hồ sơ trình ký tài liệu trên hệ thống E-Office, lựa chọn tài liệu cần ký, thiết lập thông tin và luồng phê duyệt, sau đó luân chuyển đến các cấp có thẩm quyền xem xét và ký số. |
| **Priority** | Cao |
| **Trigger** | CBNV nhấn nút **"Trình ký"** hoặc **"Khởi tạo trình ký"** trên hệ thống. |
| **Pre-condition** | 1. Người dùng đã đăng nhập thành công vào hệ thống E-Office.<br>2. Tài khoản được cấp quyền khởi tạo trình ký.<br>3. Tài liệu trình ký đã tồn tại trên hệ thống hoặc người dùng có quyền tải tệp lên.<br>4. Người dùng xác định được loại văn bản và thông tin luồng phê duyệt cần thiết. |
| **Post-condition** | 1. Hồ sơ trình ký được tạo và lưu thành công với mã định danh duy nhất.<br>2. Tài liệu và siêu dữ liệu trình ký được ghi nhận đầy đủ.<br>3. Trạng thái hồ sơ cập nhật thành **"Chờ kiểm duyệt"** / **"Chờ phê duyệt"**.<br>4. Hệ thống gửi thông báo tới các cá nhân/bộ phận có trách nhiệm xử lý tiếp theo. |

### Luồng sự kiện chính (Basic Path)
1. CBNV chọn chức năng **"Khởi tạo trình ký"**.
2. Hệ thống hiển thị biểu mẫu khởi tạo hồ sơ trình ký (bao gồm phần cấu hình thông tin và thiết lập luồng trình ký).
3. CBNV nhập thông tin hồ sơ, đính kèm tài liệu cần ký, xác định loại văn bản, bộ phận tham mưu (nếu có) và cấp thẩm quyền phê duyệt theo quy định.
4. Nếu hồ sơ cần lấy ý kiến liên phòng ban, hệ thống chuyển hồ sơ tới **Bộ phận tham mưu** xem xét và nhập ý kiến tham mưu.
5. **Quản lý trung gian (Bộ phận kiểm soát)** kiểm tra tính đầy đủ, hợp lệ của hồ sơ và xác định hồ sơ đạt yêu cầu hay không.
6. Nếu đạt yêu cầu và cần tham mưu bổ sung, hệ thống chuyển tiếp hồ sơ tới bộ phận tham mưu liên quan.
7. Hồ sơ được chuyển lên **Quản lý cấp cao** (hoặc cấp thẩm quyền cuối cùng) xem xét và ra quyết định phê duyệt/ký số hoặc từ chối.
8. Hệ thống cập nhật trạng thái hồ sơ và gửi thông báo kết quả đến CBNV trình ký cùng các bên liên quan.
9. Đối với hồ sơ đã được phê duyệt, CBNV/Văn thư thực hiện ban hành văn bản hoặc lưu trữ chính thức trên hệ thống.

### Luồng thay thế (Alternative Path)
- **3a. Hồ sơ không cần tham mưu trước:** Hệ thống chuyển thẳng hồ sơ tới bước kiểm soát trình ký (Bước 5).
- **5a. Hồ sơ kiểm soát không đạt yêu cầu:** Quản lý trung gian trả lại hồ sơ kèm lý do; kết thúc lượt trình ký hiện tại để CBNV chỉnh sửa.
- **5b. Hồ sơ không cần tham mưu bổ sung:** Chuyển thẳng lên cấp có thẩm quyền phê duyệt (Bước 7).
- **7a. Hồ sơ thuộc thẩm quyền Quản lý phòng ban (cấp trung):** Quản lý trung gian trực tiếp thực hiện phê duyệt/ký số hoàn tất mà không cần chuyển lên Quản lý cấp cao.
- **8a. Hồ sơ bị từ chối:** Người trình ký xem chi tiết lý do từ chối trên hệ thống để điều chỉnh hoặc hủy bỏ đề xuất.

### Luồng ngoại lệ (Exception Path)
- **3b. Lỗi tệp đính kèm:** Chưa chọn tài liệu hoặc tệp sai định dạng/quá dung lượng; hệ thống báo lỗi và yêu cầu chọn lại.
- **3c. Thiếu thông tin bắt buộc:** Hệ thống đánh dấu các trường thông tin còn thiếu và yêu cầu bổ sung trước khi gửi.
- **3d. Chưa cấu hình luồng duyệt:** Không xác định được loại văn bản hoặc người phê duyệt; hệ thống cảnh báo và yêu cầu cập nhật lại thông tin luồng.

### Quy tắc nghiệp vụ (Business Rules)
- **BR-01:** Tài liệu trình ký phải thuộc định dạng hỗ trợ (PDF, DOCX...) và nằm trong giới hạn dung lượng quy định.
- **BR-02:** Tất cả các trường thông tin bắt buộc phải được điền đầy đủ trước khi gửi trình ký.
- **BR-03:** Sau khi hồ sơ đã gửi trình ký, người trình không được phép tự ý chỉnh sửa hoặc thay thế nội dung tệp đính kèm.
- **BR-04:** Mọi thao tác gửi, tiếp nhận, tham mưu, phê duyệt, từ chối hoặc ủy quyền đều phải được ghi nhận vào lịch sử xử lý (Audit Log).
- **BR-05:** Thao tác ký số điện tử phải tuân thủ quy chuẩn chữ ký số và tích hợp đồng bộ với hệ thống chứng thực **VNPT CA**.

---

## 2. UC-REQ-01: Tạo yêu cầu dịch vụ

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-REQ-01` |
| **Use Case Name** | Tạo yêu cầu dịch vụ |
| **Actor** | Cán bộ nhân viên (CBNV) |
| **Description** | Cho phép tất cả CBNV tạo yêu cầu dịch vụ/hỗ trợ nội bộ để gửi tới đúng phòng ban chuyên môn phụ trách. |
| **Priority** | Cao |
| **Trigger** | CBNV chọn chức năng **"Yêu cầu dịch vụ"** và nhấn nút **"Tạo yêu cầu"**. |
| **Pre-condition** | Người dùng đã đăng nhập thành công bằng tài khoản CBNV. |
| **Post-condition** | Yêu cầu được lưu vào CSDL với mã yêu cầu duy nhất và định tuyến tới đúng người xử lý tiếp theo (Người kiểm duyệt hoặc Đầu mối phụ trách). |

### Sơ đồ Hoạt động — Tạo yêu cầu dịch vụ (Mermaid Activity Diagram)

```mermaid
flowchart TD
    subgraph C1 [CBNV]
        Start((Bắt đầu)) --> A1[Nhấn nút 'Tạo yêu cầu']
        A2[Điền thông tin: Loại yêu cầu, Mức ưu tiên, Mô tả]
        A2 --> D1{Đính kèm tệp?}
        D1 -- Có --> A3[Chọn tệp đính kèm]
        D1 -- Không --> D3{Gửi hay Hủy?}
        A5[Bổ sung trường thiếu]
    end

    subgraph C2 [Web App - Front-end]
        F1[Hiển thị form tạo yêu cầu]
        F2[Kiểm tra định dạng & dung lượng tệp]
        F2 --> D2{Tệp hợp lệ?}
        D2 -- Có --> F3[Hiển thị tệp đã chọn]
        D2 -- Không --> F4[Báo lỗi, bỏ qua tệp]
        F5[Không lưu yêu cầu, quay về màn hình chính] --> EndCancel((Kết thúc: Hủy))
        F6[Kiểm tra dữ liệu bắt buộc]
        F6 --> D4{Đầy đủ thông tin?}
        D4 -- Không --> F7[Báo lỗi tại trường thiếu, giữ dữ liệu]
        F8[Báo gửi không thành công, giữ dữ liệu]
        F9[Hiển thị thông báo gửi thành công kèm Mã yêu cầu] --> EndOK((Kết thúc: Thành công))
    end

    subgraph C3 [Back-end]
        B1[Lưu yêu cầu vào CSDL & Sinh mã yêu cầu]
        B1 --> D5{Lưu thành công?}
        D5 -- Không --> F8
        D5 -- Có --> B2[Xác định luồng xử lý theo Loại yêu cầu]
        B2 --> D6{Yêu cầu cần phê duyệt?}
        D6 -- Có --> B3[Chuyển tới Quản lý trung gian - Trạng thái: Chờ duyệt]
        D6 -- Không --> B4[Chuyển tới Đầu mối phụ trách - Trạng thái: Chờ phân công]
    end

    %% Luồng kết nối
    A1 --> F1 --> A2
    A3 --> F2
    F3 --> D3
    F4 --> D1
    D3 -- Hủy --> F5
    D3 -- Gửi --> F6
    D4 -- Có --> B1
    F7 --> A5 --> D3
    F8 --> D3
    B3 --> F9
    B4 --> F9
```

### Luồng sự kiện & Ngoại lệ
- **Basic Path:** CBNV mở form $ightarrow$ Chọn Loại yêu cầu, Mức độ ưu tiên, nhập Mô tả (không đính kèm tệp) $ightarrow$ Nhấn *"Gửi yêu cầu"* $ightarrow$ Hệ thống kiểm tra hợp lệ *(BR-02)* $ightarrow$ Sinh mã yêu cầu và lưu CSDL $ightarrow$ Xác định loại yêu cầu cần phê duyệt *(BR-01)*, chuyển tới Người kiểm duyệt với trạng thái **"Chờ duyệt"** $ightarrow$ Hiển thị thông báo thành công kèm mã yêu cầu.
- **Alternative Path:**
  - `5a.` *Đính kèm tệp/hình ảnh:* Hệ thống kiểm tra định dạng/dung lượng hợp lệ và hiển thị tệp trước khi gửi.
  - `8a.` *Yêu cầu không cần phê duyệt:* Hệ thống chuyển thẳng tới **Đầu mối phụ trách** của phòng chuyên môn với trạng thái **"Chờ phân công"**.
- **Exception Path:**
  - `3a.` *Hủy thao tác:* Đóng form, không lưu dữ liệu.
  - `4a3.` *Tệp không hợp lệ:* Báo lỗi định dạng/dung lượng, không đính kèm tệp.
  - `6a.` *Thiếu trường bắt buộc:* Đánh dấu trường lỗi, giữ nguyên dữ liệu đã nhập.
  - `9a.` *Lỗi lưu CSDL:* Thông báo *"Gửi yêu cầu không thành công, vui lòng thử lại"*, giữ nguyên dữ liệu đã nhập.
- **Business Rules:**
  - **BR-01:** Mỗi loại yêu cầu được cấu hình sẵn trạng thái *Cần phê duyệt (Có/Không)*. Loại cần phê duyệt phải qua Trưởng phòng của người tạo trước khi tới Đầu mối phụ trách.
  - **BR-02:** Các trường bắt buộc nhập gồm: Loại yêu cầu, Mức độ ưu tiên, Mô tả yêu cầu.

---

## 3. UC-REQ-02: Phân công yêu cầu

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-REQ-02` |
| **Use Case Name** | Phân công yêu cầu |
| **Actor** | Đầu mối phụ trách |
| **Description** | Cho phép Đầu mối phụ trách của phòng ban chuyên môn chỉ định 01 nhân sự chịu trách nhiệm chính xử lý yêu cầu được gửi đến phòng ban mình. |
| **Priority** | Trung bình |
| **Trigger** | Đầu mối phụ trách nhấn nút **"Phân công"** tại một yêu cầu đang chờ. |
| **Pre-condition** | Yêu cầu đang ở trạng thái **"Chờ phân công"**. |
| **Post-condition** | Yêu cầu được cập nhật trạng thái sang **"Chờ xử lý"** (hoặc *"Đang xử lý"* sau khi nhân sự xác nhận tiếp nhận) và chuyển tới đúng nhân sự được giao. |

### Luồng sự kiện
- **Basic Path:**
  1. Đầu mối phụ trách mở giao diện quản lý Yêu cầu dịch vụ.
  2. Hệ thống hiển thị danh sách các yêu cầu thuộc phạm vi phòng ban phụ trách.
  3. Hệ thống kích hoạt nút thao tác **"Phân công"** đối với các yêu cầu ở trạng thái *"Chờ phân công"*.
  4. Đầu mối phụ trách chọn thao tác **"Phân công"**.
  5. Hệ thống mở cửa sổ (popup) hiển thị danh sách nhân sự đang ở trạng thái *"Đang hoạt động"* thuộc phòng ban được cấu hình theo loại yêu cầu.
  6. Đầu mối chọn 01 nhân sự thực hiện chính.
  7. Đầu mối nhấn xác nhận phân công.
  8. Hệ thống cập nhật trạng thái yêu cầu sang **"Chờ xử lý"**, gửi thông báo cho nhân sự được giao và ghi nhận lịch sử điều phối.
- **Exception Path:**
  - `4a.` Đầu mối nhấn **"Cancel"**: Hệ thống đóng cửa sổ popup, không lưu thay đổi.

---

## 4. UC-REQ-03: Phản hồi yêu cầu

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-REQ-03` |
| **Use Case Name** | Phản hồi yêu cầu |
| **Actor** | Người xử lý yêu cầu (CBNV được phân công) |
| **Description** | Cho phép nhân sự phụ trách cập nhật kết quả giải quyết công việc và phản hồi lại cho người gửi yêu cầu. |
| **Priority** | Cao |
| **Trigger** | Người xử lý nhấn nút **"Phản hồi"** tại chi tiết yêu cầu được giao. |
| **Pre-condition** | Yêu cầu đang ở trạng thái **"Chờ xử lý"** / **"Đang xử lý"**. |
| **Post-condition** | Yêu cầu được cập nhật trạng thái **"Đã phản hồi"** / **"Hoàn thành"**, dừng đồng hồ tính SLA và gửi kết quả thông báo tới người tạo yêu cầu. |

### Luồng sự kiện
- **Basic Path:**
  1. Người xử lý mở giao diện Yêu cầu dịch vụ.
  2. Hệ thống hiển thị danh sách các yêu cầu được giao phụ trách.
  3. Hệ thống kích hoạt thao tác **"Phản hồi"** đối với các yêu cầu đang xử lý.
  4. Người xử lý chọn thao tác **"Phản hồi"**.
  5. Hệ thống mở giao diện chi tiết yêu cầu kèm khu vực nhập kết quả xử lý.
  6. Người xử lý nhập nội dung kết quả giải quyết và đính kèm tài liệu minh chứng (nếu có).
  7. Người xử lý nhấn **"Gửi kết quả"**.
  8. Hệ thống cập nhật trạng thái sang **"Đã phản hồi"** (Hoàn thành), chốt thời gian thực hiện so với SLA và gửi thông báo kết quả cho CBNV yêu cầu.
- **Exception Path:**
  - `6a.` Người xử lý nhấn **"Cancel"**: Đóng cửa sổ thao tác, giữ nguyên trạng thái trước đó của yêu cầu.
