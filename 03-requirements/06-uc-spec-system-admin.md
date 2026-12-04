# Đặc tả Use Case — Phân hệ Quản trị Hệ thống

Tài liệu đặc tả chi tiết các Use Case thuộc phân hệ **Quản trị Hệ thống** (dành cho tác nhân **Admin IT**):
- **UC-SYS-01:** Thiết lập phân quyền (RBAC)
- **UC-SYS-02:** Tạo tài khoản người dùng
- **UC-SYS-03:** Cập nhật thông tin tài khoản
- **UC-SYS-04:** Cập nhật trạng thái tài khoản (Khóa / Mở khóa)
- **UC-SYS-05:** Xem lịch sử truy cập tài liệu (Audit Log)
- **UC-SYS-06:** Thiết lập luồng nghiệp vụ yêu cầu & SLA

---

## 1. UC-SYS-01: Thiết lập phân quyền

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-SYS-01` |
| **Use Case Name** | Thiết lập phân quyền |
| **Actor** | Admin IT |
| **Description** | Cho phép Admin IT thiết lập ma trận quyền hạn cho từng vai trò (chức năng được dùng, hành động được phép, phạm vi dữ liệu) và gán người dùng vào vai trò tương ứng. |
| **Priority** | Cao |
| **Trigger** | Admin IT chọn mục **"Phân quyền"** trong menu Quản trị hệ thống. |
| **Pre-condition** | Admin IT đã đăng nhập; danh mục phòng ban và tài khoản người dùng đã tồn tại trên hệ thống. |
| **Post-condition** | Quyền của vai trò được lưu; người dùng thuộc vai trò áp dụng quyền mới từ lần tải lại trang hoặc đăng nhập kế tiếp; mọi thay đổi được ghi log. |

### Luồng sự kiện
- **Basic Path:**
  1. Admin IT chọn mục **"Phân quyền"**.
  2. Hệ thống hiển thị danh sách 5 vai trò mặc định (*Admin IT, Lãnh đạo, Trưởng phòng, Văn thư, CBNV*), các vai trò tùy chỉnh và số lượng người dùng thuộc từng vai trò.
  3. Admin IT chọn một vai trò cần cấu hình.
  4. Hệ thống hiển thị bảng phân quyền: mỗi dòng là một chức năng theo phân hệ (*Tài liệu, Hồ sơ, Yêu cầu, Trình ký, Quản trị*); mỗi cột là một hành động (*Xem, Thêm, Sửa, Xóa, Tải về, In, Duyệt/Ký, Xuất dữ liệu, Xem lịch sử truy cập*); kèm phạm vi dữ liệu (*Toàn công ty / Phòng ban của mình / Chỉ của mình*).
  5. Admin IT tích chọn/bỏ chọn các quyền hành động và phạm vi dữ liệu.
  6. Admin IT mở tab **"Người dùng của vai trò"** để thêm hoặc gỡ bỏ người dùng khỏi vai trò.
  7. Admin IT nhấn **"Lưu"**.
  8. Hệ thống kiểm tra tính hợp lệ *(theo BR-02, BR-05)*.
  9. Hệ thống lưu cấu hình và ghi nhật ký thay đổi (người thực hiện, nội dung thay đổi, thời điểm).
  10. Hệ thống hiển thị thông báo lưu thành công.
- **Alternative Path:**
  - `3a. Tạo vai trò mới:` Nhấn *"Thêm vai trò"*, nhập tên và mô tả, tiếp tục bước 5.
  - `3b. Nhân bản vai trò:` Chọn vai trò mẫu, nhấn *"Nhân bản"*, nhập tên mới; hệ thống sao chép toàn bộ ma trận quyền sang vai trò mới, tiếp tục bước 5.
  - `5a. Tích chọn cả phân hệ:` Hệ thống chọn nhanh tất cả hành động trong phân hệ đó.
  - `6a. Tìm kiếm người dùng:` Lọc danh sách nhân sự theo tên hoặc phòng ban để gán vai trò nhanh.
- **Exception Path:**
  - `7a. Hủy thao tác:` Đóng form, không lưu thay đổi.
  - `8a. Vi phạm quy tắc (BR-02, BR-05):` Hệ thống báo lỗi chi tiết, giữ nguyên dữ liệu đã chọn và quay lại bước 5.
  - `9a. Lỗi lưu CSDL:` Thông báo *"Lưu phân quyền không thành công, vui lòng thử lại"*, giữ nguyên dữ liệu đã nhập.
- **Business Rules & NFR:**
  - **BR-01:** Phân quyền theo vai trò (RBAC), không gán quyền lẻ trực tiếp cho từng cá nhân. Nếu người dùng thuộc nhiều vai trò thì ở mỗi chức năng áp dụng mức quyền cao nhất.
  - **BR-02:** Hệ thống phải duy trì ít nhất 01 tài khoản Admin IT đang hoạt động; không được gỡ bỏ quyền Quản trị của Admin IT cuối cùng.
  - **BR-03:** Quyền theo vai trò quyết định quyền truy cập chức năng; quyền chi tiết trên từng thư mục tài liệu do Văn thư hoặc Lãnh đạo phòng ban thiết lập.
  - **BR-04:** Người dùng không có quyền xem chức năng hoặc tài liệu nào thì mục đó sẽ bị ẩn hoàn toàn trên giao diện và kết quả tìm kiếm.
  - **BR-05:** Không được xóa vai trò đang có người dùng trực thuộc; phải chuyển người dùng sang vai trò khác trước.
  - **BR-06:** Quyền *"Xuất dữ liệu"* và *"Xem lịch sử truy cập"* là quyền độc lập, không tự động đi kèm quyền *"Xem"*.
  - **BR-07:** Mọi thay đổi phân quyền phải được ghi log bất biến.
  - **NFR:** Chỉ Admin IT được truy cập; log phân quyền không thể sửa/xóa; quyền mới có hiệu lực trong vòng **01 phút** sau khi lưu.

---

## 2. UC-SYS-02 & UC-SYS-03: Tạo và Cập nhật Thông tin Tài khoản

### 2.1. UC-SYS-02: Tạo tài khoản
- **Actor:** Admin IT | **Priority:** Cao
- **Trigger:** Chọn thao tác **"Tạo tài khoản"** tại menu Quản lý tài khoản.
- **Basic Path:**
  1. Admin IT chọn **"Tạo tài khoản"**.
  2. Hệ thống hiển thị biểu mẫu nhập thông tin tài khoản (Họ tên, Email, Phòng ban, Tên đăng nhập...).
  3. Admin IT nhập đầy đủ thông tin tài khoản.
  4. Admin IT nhấn **"Lưu"**.
  5. Hệ thống kiểm tra tính hợp lệ và tính duy nhất của dữ liệu (email/tên đăng nhập không trùng).
  6. Hệ thống lưu tài khoản mới vào CSDL.
  7. Hệ thống thông báo tạo tài khoản thành công.
- **Alternative / Exception Path:** Nhấn *"Hủy"* quay về danh sách; nếu thông tin không hợp lệ hoặc lỗi lưu CSDL, hệ thống hiển thị cảnh báo chi tiết và giữ nguyên dữ liệu đã nhập.
- **Business Rules:** Quyền sử dụng chức năng được gán thông qua `UC-SYS-01` (Thiết lập phân quyền).

### 2.2. UC-SYS-03: Cập nhật thông tin tài khoản
- **Actor:** Admin IT | **Priority:** Cao
- **Trigger:** Chọn thao tác **"Cập nhật thông tin"** tại một tài khoản trong danh sách.
- **Basic Path:**
  1. Admin IT chọn tài khoản cần sửa và nhấn **"Cập nhật thông tin"**.
  2. Hệ thống hiển thị thông tin hiện tại của tài khoản.
  3. Admin IT chỉnh sửa các trường thông tin được phép thay đổi.
  4. Admin IT nhấn **"Lưu"**.
  5. Hệ thống kiểm tra quy tắc hợp lệ dữ liệu.
  6. Hệ thống lưu thông tin cập nhật (đảm bảo tính toàn vẹn giao dịch, không cập nhật một phần nếu lỗi).
  7. Hệ thống thông báo cập nhật thành công.

---

## 3. UC-SYS-04: Cập nhật trạng thái tài khoản (Khóa / Mở khóa)

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-SYS-04` |
| **Use Case Name** | Cập nhật trạng thái tài khoản |
| **Actor** | Admin IT |
| **Description** | Cho phép Admin IT khóa hoặc mở khóa tài khoản người dùng để kiểm soát quyền truy cập hệ thống khi nhân sự nghỉ việc hoặc thay đổi trạng thái công tác. |
| **Priority** | Cao |
| **Trigger** | Admin IT chọn thao tác **"Cập nhật trạng thái"** tại một tài khoản. |
| **Basic Path** | 1. Hệ thống hiển thị tài khoản, trạng thái hiện tại và trạng thái có thể chuyển đổi.<br>2. Admin IT chọn trạng thái mới (*Hoạt động* / *Bị khóa*) và nhập lý do thay đổi.<br>3. Admin IT nhấn **"Lưu"**.<br>4. Hệ thống kiểm tra quy tắc chuyển trạng thái *(BR-01, BR-02, BR-04)*.<br>5. Hệ thống hiển thị hộp thoại yêu cầu xác nhận.<br>6. Admin IT xác nhận.<br>7. Hệ thống lưu trạng thái mới, áp dụng khóa/mở khóa và ghi log.<br>8. Hệ thống thông báo cập nhật thành công. |
| **Exception Path** | - `4a. Thiếu lý do:` Hệ thống bắt buộc nhập lý do thay đổi trạng thái.<br>- `4b. Khóa Admin IT cuối cùng:` Hệ thống từ chối thao tác và cảnh báo phải duy trì ít nhất 01 Admin IT hoạt động.<br>- `7a. Lỗi lưu:` Giữ nguyên trạng thái cũ và báo lỗi. |
| **Business Rules & NFR** | - **BR-01:** Cho phép chuyển đổi hai chiều giữa *Hoạt động* $\leftrightarrow$ *Bị khóa*.<br>- **BR-02:** Bắt buộc nhập lý do khi thay đổi trạng thái.<br>- **BR-03:** Tài khoản bị khóa không thể đăng nhập mới và mọi phiên đăng nhập hiện hành phải bị chấm dứt.<br>- **BR-04:** Không được khóa tài khoản Admin IT hoạt động cuối cùng.<br>- **BR-05:** Khóa tài khoản không làm mất dữ liệu và lịch sử thao tác trước đó của người dùng.<br>- **BR-06:** Ghi log đầy đủ người thực hiện, thời điểm, trạng thái cũ/mới và lý do.<br>- **NFR:** Hiệu lực khóa tài khoản và chấm dứt phiên đăng nhập phải được thực thi trong vòng **01 phút** sau khi lưu. |

---

## 4. UC-SYS-05: Xem lịch sử truy cập tài liệu (Audit Log)

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-SYS-05` |
| **Use Case Name** | Xem lịch sử truy cập tài liệu |
| **Actor** | Admin IT |
| **Description** | Cho phép Admin IT tra cứu nhật ký chi tiết ai đã xem, tải về, in, đăng tải, sửa, xóa tài liệu nào và vào thời điểm nào (bao gồm cả các lượt truy cập bị từ chối do thiếu quyền). |
| **Priority** | Trung bình |
| **Trigger** | Admin IT chọn mục **"Lịch sử truy cập tài liệu"** trong menu Quản trị hệ thống. |
| **Basic Path** | 1. Admin IT chọn **"Lịch sử truy cập tài liệu"**.<br>2. Hệ thống hiển thị bộ lọc và danh sách mặc định 7 ngày gần nhất, sắp xếp mới nhất trước.<br>3. Admin IT thiết lập tiêu chí lọc: Khoảng thời gian, Người dùng, Phòng ban, Tên/Mã tài liệu, Hành động (*Xem, Tải về, In, Đăng tải, Sửa, Xóa*), Kết quả (*Thành công / Bị từ chối*).<br>4. Admin IT nhấn **"Tìm kiếm"**.<br>5. Hệ thống kiểm tra bộ lọc hợp lệ *(BR-03)*.<br>6. Hệ thống hiển thị bảng nhật ký gồm: Thời gian, Người dùng, Phòng ban, Tên tài liệu, Phiên bản, Hành động, Kết quả, Địa chỉ IP.<br>7. Admin IT chọn một dòng để xem thông tin chi tiết lượt truy cập.<br>8. Hệ thống hiển thị chi tiết log. |
| **Alternative Path** | - `3a. Mở từ trang chi tiết tài liệu:` Tự động điền thông tin tài liệu đó vào bộ lọc.<br>- `6a. Xuất Excel:` Nếu có quyền *"Xuất dữ liệu"*, xuất danh sách đang lọc ra tệp Excel và ghi nhận log thao tác xuất dữ liệu. |
| **Exception Path** | - `5a. Bộ lọc thời gian không hợp lệ:` Báo lỗi nếu ngày bắt đầu sau ngày kết thúc hoặc khoảng tìm kiếm vượt quá 12 tháng.<br>- `6b. Không có dữ liệu:` Hiển thị thông báo *"Không tìm thấy lịch sử truy cập phù hợp"*. |
| **Business Rules & NFR** | - **BR-01:** Dữ liệu log chỉ được xem và xuất, không ai có quyền chỉnh sửa hoặc xóa.<br>- **BR-02:** Ghi log mọi thao tác trên tài liệu và cả lượt bị từ chối truy cập; chỉ lưu thông tin hành vi truy cập, không lưu nội dung tệp.<br>- **BR-03:** Ngày bắt đầu $\le$ ngày kết thúc; mỗi lần truy vấn tối đa **12 tháng**.<br>- **BR-04:** Các tác vụ tự động ghi nhận người thực hiện là *"Hệ thống"*.<br>- **BR-05:** Hành động xuất file Excel cũng được ghi nhận vào nhật ký hệ thống.<br>- **NFR:** Thời gian phản hồi $\le$ **5 giây** với 100.000 bản ghi log; phân trang 50 dòng/trang; lưu trữ log tối thiểu **2 năm**. |

---

## 5. UC-SYS-06: Thiết lập luồng nghiệp vụ yêu cầu

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-SYS-06` |
| **Use Case Name** | Thiết lập luồng nghiệp vụ yêu cầu |
| **Actor** | Admin IT |
| **Description** | Cho phép Admin IT cấu hình quy tắc định tuyến cho từng loại yêu cầu: có cần kiểm duyệt không, Đầu mối phụ trách tiếp nhận và thời hạn xử lý chuẩn (SLA). |
| **Priority** | Cao |
| **Trigger** | Admin IT chọn mục **"Luồng nghiệp vụ yêu cầu"** trong menu Quản trị hệ thống. |
| **Basic Path** | 1. Admin IT chọn **"Luồng nghiệp vụ yêu cầu"**.<br>2. Hệ thống hiển thị danh sách loại yêu cầu hiện có.<br>3. Admin IT chọn một loại yêu cầu cần cấu hình.<br>4. Hệ thống mở form cấu hình luồng.<br>5. Admin IT chọn trạng thái **"Cần phê duyệt"**: *Có / Không* (nếu Có, mặc định người kiểm duyệt là Trưởng phòng của người tạo).<br>6. Admin IT chọn Phòng ban tiếp nhận xử lý và chỉ định 01 **Đầu mối phụ trách** của phòng ban đó.<br>7. Admin IT nhập **Thời hạn xử lý (SLA)** tính theo số giờ/ngày làm việc.<br>8. Admin IT nhấn **"Lưu"**.<br>9. Hệ thống kiểm tra hợp lệ *(BR-02)*, lưu cấu hình và ghi log thay đổi.<br>10. Hệ thống thông báo lưu thành công. |
| **Alternative Path** | - `3a. Thêm loại yêu cầu mới:` Nhấn *"Thêm loại yêu cầu"*, nhập tên và mô tả, tiếp tục bước 5.<br>- `3b. Ngừng sử dụng loại yêu cầu:` Đánh dấu ngừng áp dụng; loại yêu cầu này sẽ ẩn khỏi form tạo mới của CBNV nhưng vẫn giữ dữ liệu lịch sử. |
| **Business Rules & NFR** | - **BR-01:** Loại yêu cầu cấu hình *Cần phê duyệt* bắt buộc qua Trưởng phòng của người tạo trước khi chuyển tới Đầu mối phụ trách.<br>- **BR-02:** Trường bắt buộc: Loại yêu cầu, Cần phê duyệt, Phòng ban tiếp nhận, Đầu mối phụ trách, Thời hạn xử lý.<br>- **BR-03:** Thay đổi cấu hình chỉ áp dụng cho các yêu cầu khởi tạo mới sau thời điểm lưu; các yêu cầu đang xử lý giữ nguyên luồng cũ.<br>- **BR-04:** Người tạo yêu cầu không được tự kiểm duyệt yêu cầu của chính mình.<br>- **BR-05:** Loại yêu cầu đã phát sinh dữ liệu giao dịch thì không được xóa vĩnh viễn, chỉ được chuyển sang trạng thái *Ngừng sử dụng*.<br>- **BR-06:** Hệ thống tự động gửi cảnh báo cho Đầu mối phụ trách khi yêu cầu quá thời hạn SLA.<br>- **BR-07:** Mọi thay đổi cấu hình luồng đều được ghi nhận vào nhật ký hệ thống.<br>- **NFR:** Cấu hình có hiệu lực ngay lập tức sau khi lưu. |
