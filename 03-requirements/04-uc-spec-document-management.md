# Đặc tả Use Case — Phân hệ Quản lý Tài liệu

Tài liệu đặc tả chi tiết các Use Case cốt lõi thuộc phân hệ **Quản lý Tài liệu số** trên hệ thống E-Office, bao gồm:
- **UC-DOC-01:** Đăng tải tài liệu nội bộ (CBNV)
- **UC-DOC-02:** Đăng tải tài liệu chung (Văn thư)
- **UC-DOC-03:** Xem chi tiết tài liệu

---

## 1. UC-DOC-01: Đăng tải tài liệu (Nội bộ phòng ban)

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-DOC-01` |
| **Use Case Name** | Đăng tải tài liệu (Nội bộ phòng ban) |
| **Actor** | Cán bộ nhân viên (CBNV) |
| **Description** | Cho phép CBNV đăng tải tài liệu lên kho E-Office để lưu trữ tài liệu số một cách tập trung.<br>*Statement of value:* Tài liệu được quản lý tại một nơi duy nhất, có phân loại rõ ràng, dễ tra cứu, giảm thất lạc và tiết kiệm thời gian gửi qua lại. |
| **Priority** | Cao |
| **Trigger** | Người dùng nhấn nút **"Đăng tải tài liệu"**. |
| **Pre-condition** | 1. Người dùng đã đăng nhập thành công vào hệ thống.<br>2. Tài khoản được cấp quyền đăng tải tài liệu.<br>3. Người dùng có quyền ghi (truy cập) vào ít nhất một thư mục. |
| **Post-condition** | 1. Tài liệu được lưu vào thư mục đã chọn cùng đầy đủ siêu dữ liệu (tên, danh mục, nhãn phân loại, mô tả).<br>2. Tài liệu hiển thị trong danh sách tài liệu của thư mục đã chọn.<br>3. Hệ thống ghi nhận nhật ký đăng tải (người đăng, thời gian). |

### Luồng sự kiện chính (Basic Path)
1. Người dùng nhấn nút **"Đăng tải tài liệu"**.
2. Hệ thống hiển thị biểu mẫu (form) đăng tải tài liệu.
3. Người dùng chọn tệp từ thiết bị; hệ thống kiểm tra định dạng/dung lượng và hiển thị tên tệp đã chọn.
4. Người dùng nhập thông tin: tên tài liệu, danh mục, mô tả. Hệ thống kiểm tra tên tài liệu không trùng trong cùng danh mục *(theo BR-02)*.
5. Người dùng gán nhãn phân loại cho tài liệu.
6. Người dùng chọn thư mục lưu trữ tài liệu.
7. Người dùng nhấn **"Đăng tải"**.
8. Hệ thống lưu tài liệu vào thư mục đã chọn.
9. Hệ thống hiển thị thông báo *"Đăng tải thành công"* và cập nhật tài liệu vào danh sách.

### Luồng thay thế (Alternative Path)
- **4a. Tên tài liệu trùng trong cùng danh mục:**
  - `4a1.` Hệ thống thông báo *"Tên tài liệu đã tồn tại"* và đưa ra 2 lựa chọn: **"Đổi tên"** hoặc **"Lưu thành phiên bản mới"**.
  - `4a2.` Nếu chọn *"Đổi tên"*: người dùng nhập tên mới, hệ thống kiểm tra lại. Nếu hợp lệ, tiếp tục bước 5.
  - `4a3.` Nếu chọn *"Lưu thành phiên bản mới"*: hệ thống tự động gắn tài liệu là phiên bản kế tiếp của tài liệu cũ (ví dụ: `v2`). Tiếp tục bước 5.
- **5a. Không có nhãn phân loại phù hợp:**
  - `5a1.` Người dùng chọn **"Tạo nhãn mới"** và nhập tên nhãn *(nếu có quyền theo BR-04)*.
  - `5a2.` Hệ thống lưu nhãn mới và tự động gán cho tài liệu. Tiếp tục bước 6.
- **6a. Chưa có thư mục phù hợp:**
  - `6a1.` Người dùng chọn **"Tạo thư mục mới"** và nhập tên thư mục *(nếu có quyền theo BR-04)*.
  - `6a2.` Hệ thống tạo thư mục mới và chọn làm nơi lưu trữ. Tiếp tục bước 7.

### Luồng ngoại lệ (Exception Path)
- **7a. Thiếu thông tin bắt buộc:**
  - `7a1.` Hệ thống đánh dấu đỏ các trường còn thiếu và hiển thị *"Vui lòng nhập đầy đủ thông tin bắt buộc"*.
  - `7a2.` Nếu người dùng bổ sung đầy đủ thì quay lại bước 7; nếu không, Use Case không hoàn thành.
- **7b. Không có quyền ghi vào thư mục đã chọn:**
  - `7b1.` Hệ thống thông báo *"Bạn không có quyền lưu vào thư mục này"*.
  - `7b2.` Người dùng chọn thư mục khác và quay lại bước 6; nếu hủy, Use Case kết thúc.
- **Ca. Người dùng nhấn "Cancel" (tại bất kỳ bước nào từ 3 đến 7):**
  - `Ca1.` Hệ thống hiển thị hộp thoại xác nhận *"Bạn có chắc muốn hủy? Dữ liệu đã nhập sẽ không được lưu"*.
  - `Ca2.` Nếu chọn *"Đồng ý"*: đóng form, không lưu dữ liệu, kết thúc Use Case.
  - `Ca3.` Nếu chọn *"Không"*: quay lại đúng bước đang thao tác.

### Quy tắc nghiệp vụ (Business Rules)
- **BR-01:** Các trường bắt buộc nhập gồm: Tệp tài liệu, Tên tài liệu, Danh mục, Nhãn phân loại, Thư mục lưu. Trường Mô tả không bắt buộc.
- **BR-02:** Tên tài liệu không được trùng lặp trong cùng một danh mục, trừ trường hợp lưu thành phiên bản mới của tài liệu hiện có.
- **BR-03:** Người dùng chỉ được phép lưu tài liệu vào các thư mục mà mình được phân quyền ghi.
- **BR-04:** Mỗi tài liệu được gán tối đa $N$ nhãn phân loại. Chỉ tài khoản được phân quyền mới có thể tạo nhãn hoặc thư mục mới.

---

## 2. UC-DOC-02: Đăng tải tài liệu chung (Văn thư)

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-DOC-02` |
| **Use Case Name** | Đăng tải tài liệu chung |
| **Actor** | Hành chính – Văn thư |
| **Description** | Cho phép Văn thư đăng tải các tài liệu chung đã được ký và đóng dấu điện tử lên kho E-Office để toàn công ty tra cứu và sử dụng.<br>*Statement of value:* Văn bản chính thức của doanh nghiệp được lưu tại một nguồn duy nhất, đảm bảo CBNV luôn sử dụng đúng phiên bản còn hiệu lực. |
| **Priority** | Cao |
| **Trigger** | Văn thư nhấn nút **"Đăng tải tài liệu chung"**. |
| **Pre-condition** | 1. Văn thư đã đăng nhập thành công.<br>2. Tài khoản có quyền đăng tải tài liệu chung.<br>3. Tệp tài liệu cần đăng tải đã được ký và đóng dấu điện tử hợp lệ. |
| **Post-condition** | **Thành công:**<br>1. Tài liệu được lưu vào thư mục tài liệu chung cùng đầy đủ thông tin (số hiệu, trích yếu, loại văn bản, ngày ban hành, đơn vị ban hành, nhãn phân loại).<br>2. Tài liệu hiển thị trong danh sách tài liệu chung toàn công ty.<br>3. Nếu thay thế văn bản cũ: văn bản cũ tự động chuyển sang trạng thái **"Hết hiệu lực"** và thiết lập liên kết hai chiều với văn bản mới.<br>4. Hệ thống ghi nhận nhật ký đăng tải (người đăng, thời gian).<br>**Không thành công:** Không có tài liệu nào được lưu. |

### Luồng sự kiện chính (Basic Path)
1. Văn thư nhấn nút **"Đăng tải tài liệu chung"**.
2. Hệ thống hiển thị biểu mẫu đăng tải tài liệu chung.
3. Văn thư chọn tệp tài liệu đã ký số và đóng dấu điện tử từ thiết bị. Hệ thống hiển thị tên tệp đã chọn.
4. Hệ thống kiểm tra xác thực chữ ký và dấu điện tử trên tệp *(theo BR-02)*.
5. Văn thư nhập siêu dữ liệu văn bản: Số hiệu, Trích yếu, Loại văn bản, Ngày ban hành, Đơn vị ban hành. Hệ thống kiểm tra số hiệu không trùng lặp *(theo BR-03)*.
6. Văn thư gán nhãn phân loại cho tài liệu.
7. Văn thư chọn thư mục tài liệu chung để lưu trữ.
8. Văn thư nhấn **"Đăng tải"**.
9. Hệ thống lưu tài liệu vào thư mục đã chọn.
10. Hệ thống thông báo *"Đăng tải thành công"* và hiển thị tài liệu trong danh sách chung.

### Luồng thay thế (Alternative Path)
- **5a. Tài liệu mới thay thế một văn bản đã ban hành trước đó:**
  - `5a1.` Văn thư chọn tùy chọn **"Thay thế văn bản cũ"**.
  - `5a2.` Hệ thống hiển thị danh sách văn bản hiện hành để lựa chọn; Văn thư chọn văn bản bị thay thế.
  - `5a3.` Hệ thống ghi nhận quan hệ thay thế; văn bản cũ sẽ tự động chuyển trạng thái *"Hết hiệu lực"* ngay khi đăng tải thành công *(theo BR-04)*. Tiếp tục bước 6.
- **5b. Số hiệu văn bản đã tồn tại trên hệ thống:**
  - `5b1.` Hệ thống thông báo *"Số hiệu văn bản đã tồn tại"* và đưa ra 2 lựa chọn: **"Nhập lại số hiệu"** hoặc **"Thay thế văn bản cũ"**.
  - `5b2.` Nếu chọn *"Nhập lại số hiệu"*: Văn thư nhập số hiệu khác, hệ thống kiểm tra lại. Nếu hợp lệ, tiếp tục bước 6.
  - `5b3.` Nếu chọn *"Thay thế văn bản cũ"*: thực hiện tương tự bước `5a2` và `5a3`. Tiếp tục bước 6.

### Luồng ngoại lệ (Exception Path)
- **4a. Tài liệu chưa được ký số hoặc đóng dấu điện tử:**
  - `4a1.` Hệ thống cảnh báo *"Tài liệu chưa có chữ ký hoặc dấu điện tử, không thể đăng tải"* và từ chối nhận tệp.
  - `4a2.` Văn thư chọn tệp hợp lệ khác để quay lại bước 4; nếu không, kết thúc Use Case.
- **8a. Thiếu thông tin bắt buộc:** Hệ thống đánh dấu trường thiếu, yêu cầu bổ sung để quay lại bước 8.
- **8b. Không có quyền ghi vào thư mục đã chọn:** Hệ thống báo lỗi phân quyền, yêu cầu chọn thư mục khác (quay lại bước 7).
- **Ca. Văn thư nhấn "Cancel" (tại bước 3 đến 8):** Hiển thị hộp thoại xác nhận hủy bỏ thao tác tương tự `UC-DOC-01`.

### Quy tắc nghiệp vụ (Business Rules)
- **BR-01:** Các trường bắt buộc nhập: Tệp tài liệu, Số hiệu, Trích yếu, Loại văn bản, Ngày ban hành, Đơn vị ban hành, Nhãn phân loại, Thư mục lưu.
- **BR-02:** Chỉ cho phép đăng tải tài liệu chung đã được ký và đóng dấu điện tử hợp lệ.
- **BR-03:** Số hiệu văn bản là duy nhất trên toàn hệ thống, trừ trường hợp đăng tải để thay thế văn bản cũ.
- **BR-04:** Khi văn bản được thay thế, văn bản cũ chuyển sang trạng thái **"Hết hiệu lực"** nhưng vẫn được lưu trữ trên hệ thống để phục vụ tra cứu lịch sử.
- **BR-05:** Tài liệu chung sau khi đăng tải sẽ hiển thị cho toàn bộ CBNV trong công ty tra cứu.
- **BR-06:** Chỉ tài khoản có vai trò **Văn thư** mới được cấp quyền đăng tải tài liệu chung.

---

## 3. UC-DOC-03: Xem chi tiết tài liệu

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Use Case ID** | `UC-DOC-03` |
| **Use Case Name** | Xem chi tiết tài liệu |
| **Actor** | Cán bộ nhân viên (CBNV) |
| **Description** | Cho phép CBNV xem thông tin chi tiết của một tài liệu, lịch sử các phiên bản và danh sách các tài liệu có liên kết nghiệp vụ để hiểu đúng bối cảnh và sử dụng đúng văn bản.<br>*Statement of value:* Giúp CBNV nắm bắt đầy đủ quan hệ văn bản (căn cứ, thay thế, liên quan), không bỏ sót tài liệu đọc kèm và tránh dùng nhầm văn bản đã hết hiệu lực. |
| **Priority** | Cao |
| **Trigger** | CBNV nhấp chọn một tài liệu từ danh sách thư mục hoặc kết quả tìm kiếm. |
| **Pre-condition** | 1. CBNV đã đăng nhập thành công.<br>2. CBNV đang đứng tại màn hình danh sách tài liệu hoặc kết quả tìm kiếm. |
| **Post-condition** | **Thành công:** Hệ thống hiển thị trang chi tiết gồm thông tin siêu dữ liệu, lịch sử phiên bản và danh sách tài liệu liên quan kèm loại liên kết.<br>**Không thành công:** Hệ thống từ chối hiển thị nội dung tài liệu. |

### Luồng sự kiện chính (Basic Path)
1. CBNV chọn một tài liệu trong danh sách hoặc kết quả tìm kiếm.
2. Hệ thống kiểm tra quyền xem của CBNV đối với tài liệu *(theo BR-01)*.
3. Hệ thống hiển thị trang chi tiết bao gồm: Thông tin tài liệu *(BR-02)*, Lịch sử các phiên bản *(BR-03)* và Danh sách tài liệu liên quan kèm loại liên kết *(BR-04)*.
4. CBNV xem nội dung tài liệu, các phiên bản và các liên kết nghiệp vụ.
5. CBNV đóng trang chi tiết, kết thúc Use Case.

### Luồng thay thế (Alternative Path)
- **3a. Tài liệu chưa có liên kết với tài liệu nào:** Hiển thị thông báo *"Tài liệu này chưa có liên kết với tài liệu nào"* tại khu vực tài liệu liên quan và tiếp tục bước 4.
- **3b. Có tài liệu liên quan mà CBNV không có quyền xem:** Hệ thống vẫn hiển thị dòng liên kết để đảm bảo tính toàn vẹn bối cảnh nhưng ẩn tên và nội dung, gắn nhãn *"Không có quyền xem"* *(theo BR-05)*.
- **3c. Tài liệu chung đã hết hiệu lực:** Hệ thống hiển thị nhãn trạng thái **"Hết hiệu lực"** nổi bật và ghim văn bản thay thế lên đầu danh sách tài liệu liên quan *(theo BR-06)*.
- **4a. CBNV xem phiên bản cũ của tài liệu:** Chọn một phiên bản cũ trong lịch sử; hệ thống hiển thị nội dung kèm nhãn *"Phiên bản cũ"* và nút quay lại *"Phiên bản hiện hành"*.
- **4b. CBNV nhấp xem một tài liệu liên quan:** Hệ thống kích hoạt lại luồng kiểm tra quyền và hiển thị chi tiết cho tài liệu được chọn.
- **4c. CBNV xem lược đồ liên kết tài liệu (Extend Use Case):** Chọn **"Xem lược đồ liên kết"** để mở giao diện trực quan hóa mạng lưới quan hệ giữa các văn bản.

### Luồng ngoại lệ (Exception Path)
- **2a. CBNV không có quyền xem tài liệu:** Hệ thống hiển thị thông báo *"Bạn không có quyền xem tài liệu này"*, ghi nhận log truy cập bị từ chối và kết thúc Use Case.

### Quy tắc nghiệp vụ (Business Rules)
- **BR-01 (Quyền xem):** Tài liệu nội bộ chỉ hiển thị cho CBNV thuộc phòng ban sở hữu hoặc đối tượng được chia sẻ; Tài liệu chung hiển thị cho toàn bộ CBNV.
- **BR-02 (Thông tin hiển thị):** Tài liệu nội bộ hiển thị *tên, danh mục, nhãn, mô tả, thư mục, người đăng, ngày đăng, phiên bản hiện hành*. Tài liệu chung hiển thị *số hiệu, trích yếu, loại văn bản, ngày ban hành, đơn vị ban hành, nhãn, thư mục, trạng thái hiệu lực*.
- **BR-03 (Quản lý phiên bản):** Phiên bản mới nhất là phiên bản hiện hành và hiển thị mặc định; các phiên bản cũ chỉ ở chế độ chỉ đọc (Read-only).
- **BR-04 (Liên kết hai chiều):** Liên kết hiển thị đồng bộ ở cả hai chiều (ví dụ: A hiển thị *"thay thế B"* và B hiển thị *"bị thay thế bởi A"*).
- **BR-05 (Bảo mật liên kết):** Tài liệu liên quan nằm ngoài phạm vi phân quyền của người xem chỉ hiển thị loại liên kết, ẩn tên và chi tiết.
- **BR-06 (Văn bản hết hiệu lực):** Văn bản hết hiệu lực vẫn cho phép tra cứu nhưng phải cảnh báo rõ trạng thái và trỏ tới văn bản thay thế.
- **BR-07 (Chế độ chỉ đọc):** Màn hình xem chi tiết không cho phép chỉnh sửa thông tin, phiên bản hay liên kết.
