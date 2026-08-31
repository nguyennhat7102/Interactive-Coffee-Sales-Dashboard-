# Bảng Điều Khiển Doanh Số Bán Cà Phê Tương Tác (Interactive Coffee Sales Dashboard)

## Mục tiêu dự án

Xây dựng một Bảng điều khiển doanh số bán cà phê tương tác chuyên nghiệp từ đầu đến cuối bằng Microsoft Excel, bao gồm quy trình xử lý dữ liệu hoàn chỉnh:

- Thu thập và liên kết dữ liệu (Data Gathering & Transformation)
- Định dạng dữ liệu chuẩn hóa
- Phân tích bằng Pivot Table & Pivot Chart
- Thiết kế Dashboard tương tác hoàn chỉnh

## Dữ liệu đầu vào

File Excel chứa dữ liệu bán hạt cà phê, tổ chức thành 3 bảng/sheet:

### Bảng Orders (Đơn hàng)
Bảng nhật ký giao dịch trung tâm, hiện có sẵn: `Order ID`, `Order Date`, `Customer ID`, `Product ID`, `Quantity`. Các cột từ F đến M (thông tin khách hàng và sản phẩm) đang trống, cần liên kết từ 2 bảng còn lại.

### Bảng Customers (Khách hàng)
Khóa chính: `Customer ID`. Các trường: Tên khách hàng, Email, Số điện thoại, Address, City, Country, Postcode, Loyalty Card.

### Bảng Products (Sản phẩm)
Khóa chính: `Product ID`. Các trường: Coffee Type, Roast Type, Size, Unit Price, Đơn giá trên 100g, Lợi nhuận.

---

## Giai đoạn 1: Thu thập và Biến đổi Dữ liệu (Data Transformation & Gathering)

### Tra cứu thông tin khách hàng

- Dùng `XLOOKUP` theo `Customer ID` để điền **Customer Name** và **Country** từ bảng Customers sang bảng Orders.
- **Xử lý giá trị trống (Email):** khi Email trống trong bảng Customers, `XLOOKUP` trả về `0`. Yêu cầu lồng hàm `IF`: nếu kết quả `XLOOKUP` = 0 → trả về chuỗi rỗng `""`, ngược lại trả về địa chỉ email.

### Tra cứu thông tin sản phẩm (tính động cao)

- Dùng kết hợp `INDEX` + `MATCH` hai chiều (2D Match) thay vì `XLOOKUP`, tạo một công thức động duy nhất tại ô đầu tiên, kéo ngang và kéo dọc để tự động điền 4 cột: **Coffee Type**, **Roast Type**, **Size**, **Unit Price**.
- **Khóa vùng (Cell Locking):**
  - Cố định cột mã sản phẩm: `$D2` (Product ID).
  - Cố định dòng tiêu đề bảng: `I$1` (cột tiêu đề).

### Tính toán doanh thu (Sales)

- Cột công thức đơn giản: `Unit Price × Quantity`.

### Chuyển đổi viết tắt sang tên đầy đủ

- **Coffee Type Name** (dùng `IF` lồng nhau):
  - `ROB` → Robusta
  - `EXE` → Excelsa
  - `ARA` → Arabica
  - `LIB` → Liberica
- **Roast Type Name** (dùng `IF` lồng nhau):
  - `M` → Medium
  - `L` → Light
  - `D` → Dark
- **Loyalty Card:** dùng `XLOOKUP` theo `Customer ID` để xác định `Yes` / `No`.

---

## Giai đoạn 2: Chuẩn hóa và Định dạng Dữ liệu (Data Cleaning & Formatting)

- **Định dạng ngày tháng (Order Date):** chuyển sang định dạng tùy chỉnh `DD-MMM-YYYY` (ví dụ: `05-Sep-2021`) để tránh nhầm lẫn giữa định dạng Châu Âu và Mỹ.
- **Định dạng kích thước gói (Size):** thêm đơn vị bằng Custom Formatting dạng `0.0 "kg"`, giữ nguyên giá trị số để tính toán nhưng hiển thị kèm chữ "kg".
- **Định dạng tiền tệ:** `Unit Price` và `Sales` hiển thị dạng USD ($), không lấy chữ số thập phân.
- **Kiểm tra dữ liệu trùng lặp:** dùng `Remove Duplicates` để loại bỏ các dòng đơn hàng trùng lặp.
- **Chuyển đổi sang Excel Table:**
  - Dùng phím tắt `Ctrl + T`, đặt tên bảng là `orders_table`.
  - **Bắt buộc:** giúp dữ liệu tự động mở rộng khi có cột/dòng mới, để Pivot Table tự động cập nhật khi bấm `Refresh`.

---

## Giai đoạn 3: Phân tích Dữ liệu bằng Pivot Table & Pivot Chart

> **Yêu cầu kỹ thuật cốt lõi:** khi tạo các Pivot Table tiếp theo, phải **Copy-Paste** từ Pivot Table đầu tiên, không tạo mới từ đầu — đảm bảo dùng chung một Pivot Cache, hỗ trợ liên kết đồng bộ các Slicer trên toàn Dashboard.

### Biểu đồ 1: Tổng doanh số theo thời gian (Total Sales over Time)

**Pivot Table:**
- Kéo **Order Date** vào vùng Rows, nhóm (Group) theo Years và Months.
- Định dạng dạng Tabular, ẩn toàn bộ Subtotals và Grand Totals.
- Đưa **Coffee Type Name** vào Columns, **Sales** vào Values.

**Pivot Chart:** Line Chart.

**Định dạng nâng cao:**
- Ẩn toàn bộ nút trường trên biểu đồ.
- Nền màu tím nhạt, chữ màu tím đậm.
- Tiêu đề trục đứng: "USD".
- Tiêu đề biểu đồ: "Total Sales over Time".
- Màu riêng cho 4 đường: Liberica (Vàng), Excelsa (Nâu), Arabica (Xanh dương), Robusta (Đỏ).

### Biểu đồ 2: Doanh số theo Quốc gia (Sales by Country)

**Pivot Table:** tổng doanh số theo từng quốc gia.

**Sắp xếp:** tăng dần theo doanh số, để quốc gia doanh số lớn nhất (Mỹ) nằm trên cùng.

**Pivot Chart:** Horizontal Bar Chart.

**Định dạng nâng cao:**
- Ẩn các nút trường, xóa Legend.
- 3 tông màu xanh lá cây đậm nhạt khác nhau cho 3 quốc gia.
- Data Labels đặt Outside End, định dạng USD.

### Biểu đồ 3: Top 5 Khách hàng hàng đầu (Top 5 Customers)

**Pivot Table:** dùng Value Filter để lọc Top 5 khách hàng có tổng doanh số cao nhất.

**Sắp xếp:** tăng dần theo tổng doanh số.

**Pivot Chart:** Horizontal Bar Chart, tiêu đề "Top 5 Customers".

---

## Giai đoạn 4: Thiết kế & Tạo tính tương tác cho Dashboard

### Tạo trang Dashboard chuyên nghiệp

- Tạo sheet mới tên `Dashboard`.
- Thu nhỏ chiều rộng cột A về 1, chiều cao hàng 1 về 5 (tạo khoảng đệm lề).
- Chèn Shape khối màu tím đậm (RGB: 60, 20, 100) làm thanh tiêu đề, nội dung "Coffee Sales Dashboard", chữ trắng, căn giữa, phóng to.

### Tích hợp Timeline

- Chèn Timeline dựa trên **Order Date**.
- Thiết kế Timeline Style riêng (Purple Timeline Style):
  - Font: Calibri Body.
  - Viền và nền màu tím đậm, chữ trắng.
  - Khoảng thời gian được chọn: viền trắng nổi bật, nền tím sáng.
  - Vùng không chọn: màu xám nhạt.

### Tích hợp Slicers

- Chèn 3 Slicer: **Roast Type Name**, **Size**, **Loyalty Card**.
- Bố cục:
  - Roast Type Name: 3 cột, 1 hàng.
  - Size: 2 cột, 2 hàng.
- Thiết kế Slicer Style riêng (Purple Slicer Style): nền tím đậm, chữ trắng, viền trắng khi click chọn.

### Kết nối đồng bộ (Report Connections)

- Cấu hình kết nối báo cáo cho Timeline và cả 3 Slicer.
- Khi thay đổi bộ lọc, cả 3 biểu đồ trên Dashboard đồng loạt cập nhật theo thời gian thực.

### Tinh chỉnh giao diện (Touch up)

- Tắt hiển thị Gridlines.
- *(Tùy chọn nâng cao)* Tắt Formula Bar, thanh cuộn ngang/dọc, tên sheet, tiêu đề hàng/cột — để tối ưu không gian hiển thị.
