# Kỹ Năng Phân Tích Dữ Liệu Bán Hàng Cà Phê

## 1. Kỹ năng hợp nhất dữ liệu (XLOOKUP, INDEX MATCH 2D)

**Yêu cầu của doanh nghiệp:**
> "Chúng ta có dữ liệu bán hàng nhưng thông tin khách hàng và thông tin sản phẩm lại nằm ở các file/hệ thống khác nhau. Làm sao để tôi có một bức tranh toàn diện về từng đơn hàng để phân tích?"

**Câu hỏi thực tế bạn phải trả lời:**

- **Làm sao để đồng nhất dữ liệu?**
  Bạn phải liên kết mã đơn hàng với thông tin chi tiết của khách hàng (Tên, Quốc gia, Email) và sản phẩm (Loại hạt, Kiểu rang, Kích cỡ, Giá bán) để tạo ra một "Nguồn sự thật duy nhất" (Single Source of Truth) không sai lệch.

- **Làm sao để xử lý dữ liệu lỗi/khuyết thiếu?**
  Doanh nghiệp yêu cầu báo cáo phải sạch sẽ. Bạn phải giải quyết các vấn đề như:
  - Khách hàng không có email thì hiển thị thế nào để không bị lỗi hệ thống? (Sử dụng hàm logic `IF` lồng `XLOOKUP` để thay thế số 0 bằng khoảng trắng)
  - Chuyển đổi các mã viết tắt khó hiểu (ROB, EXE, M, D) thành tên gọi chuẩn hóa hiển thị trên báo cáo (Robusta, Excelsa, Medium, Dark)

---

## 2. Biểu đồ xu hướng doanh số theo thời gian và loại sản phẩm (Line Chart: Total Sales over Time)

**Yêu cầu của doanh nghiệp:**
> "Tôi muốn biết tình hình sức khỏe tài chính và danh mục sản phẩm của chúng ta."

**Câu hỏi thực tế bạn phải trả lời:**

- **Xu hướng doanh thu tổng thể đang tăng hay giảm?**
  Doanh số tăng trưởng qua các tháng/năm như thế nào? Có tính chu kỳ hay mùa vụ không?

- **Dòng sản phẩm nào đang là "gà đẻ trứng vàng"?**
  Trong 4 loại hạt cà phê (Arabica, Excelsa, Liberica, Robusta), loại nào đang mang lại doanh thu cao nhất, loại nào đang tăng trưởng tốt nhất, và loại nào đang bán yếu đi qua từng thời kỳ để quyết định tăng/giảm sản lượng nhập hàng?

---

## 3. Biểu đồ doanh số theo Quốc gia (Sales by Country)

**Yêu cầu của doanh nghiệp:**
> "Thị trường nào đang hoạt động hiệu quả nhất?"

**Câu hỏi thực tế bạn phải trả lời:**

- **Thị trường nào đóng góp doanh thu lớn nhất?**
  Cơ cấu doanh thu giữa 3 thị trường Mỹ (US), Ireland, và Vương quốc Anh (UK) chênh lệch như thế nào?

- **Đâu là nơi cần ưu tiên phân bổ nguồn lực?**
  Quốc gia nào có doanh số thấp nhất để bộ phận Marketing cần đẩy mạnh chiến dịch, hoặc quốc gia nào bán chạy nhất để bộ phận Logistics ưu tiên lưu kho hạt cà phê tại đó?

---

## 4. Biểu đồ Top 5 Khách hàng hàng đầu (Top 5 Customers)

**Yêu cầu của doanh nghiệp:**
> "Chúng ta có bị phụ thuộc vào một vài khách hàng lớn không?"

**Câu hỏi thực tế bạn phải trả lời:**

- **Ai là khách hàng VIP (Key Accounts) của chúng ta?**
  5 khách hàng đóng góp nhiều tiền nhất là những ai?

- **Mức độ rủi ro doanh thu ra sao?**
  Doanh số từ nhóm Top 5 này có chiếm tỷ trọng quá lớn trong tổng doanh thu không? Nếu một trong số họ ngừng mua, doanh nghiệp sẽ thiệt hại bao nhiêu? Từ đó, bộ phận chăm sóc khách hàng sẽ có chính sách ưu đãi/tặng quà phù hợp để giữ chân họ.

---

## 5. Bộ lọc tương tác (Slicers & Timeline)

**Yêu cầu của doanh nghiệp:**
> "Tôi muốn tự mình đào sâu dữ liệu (drill-down) theo các giả thuyết kinh doanh mà không cần phải nhờ đến dân kỹ thuật viết code lại từ đầu."

**Câu hỏi thực tế bạn giúp họ tự trả lời:**

- **Chương trình Thẻ thành viên (Loyalty Program) có thực sự hiệu quả?**
  *(Bộ lọc Loyalty Card = Yes/No)*
  Khách hàng có thẻ thành viên có xu hướng chi tiêu nhiều hơn, mua các gói hạt lớn hơn hay chọn loại cà phê đắt tiền hơn nhóm không có thẻ không? Chi phí vận hành chương trình thẻ này có xứng đáng với doanh thu họ mang lại không?

- **Hành vi tiêu dùng theo kích cỡ gói hạt là gì?**
  *(Bộ lọc Size = 0.2kg, 0.5kg, 1kg, 2.5kg)*
  Khách hàng mua sỉ (gói 2.5kg) đóng góp bao nhiêu phần trăm doanh thu so với khách lẻ? Kích thước gói hạt nào đang được ưa chuộng nhất?

- **Khẩu vị (gu) của khách hàng ở từng khu vực có khác nhau không?**
  *(Kết hợp bộ lọc Roast Type và biểu đồ Country)*
  Có phải khách hàng ở Mỹ chuộng kiểu rang đậm (Dark Roast) hơn khách hàng ở Anh hay không? Từ đó giúp bộ phận phát triển sản phẩm điều chỉnh chiến lược rang xay cho từng quốc gia.