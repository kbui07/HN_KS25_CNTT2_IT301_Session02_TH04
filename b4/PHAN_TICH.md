
# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| 1. Xem bảng theo thứ tự | Lựa chọn 1 | In danh sách theo thứ tự ban đầu | Bảng rỗng: Chưa có nhân viên nào. |
| 1. Xem bảng xếp hạng | Lựa chọn 2 | In danh sách doanh số giảm dần | Bảng rỗng: Chưa có nhân viên nào. |
| 2. Cộng doanh số | Mã nhân viên, số doanh số | Cộng doanh số và in thông tin mới | Không có nhân viên hoặc doanh số không phải số nguyên dương |
| 2. Xóa nhân viên | Mã nhân viên | Xóa nhân viên và thông báo số nhân viên còn lại | Không có nhân viên: báo lỗi |
| 3. Cao nhất, thấp nhất | Không có | In nhân viên có doanh số cao nhất và thấp nhất | Bảng rỗng: Chưa có nhân viên nào. |
| 4. Đếm KPI | Ngưỡng KPI | In số nhân viên có doanh số lớn hơn hoặc bằng ngưỡng | Ngưỡng không hợp lệ: Lỗi: Ngưỡng KPI phải là số nguyên dương |
| 4. Trung bình | Không có | In doanh số trung bình với một chữ số thập phân | Bảng rỗng: Chưa có nhân viên nào. |
| Menu phụ | Lựa chọn 1 hoặc 2 | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ. |
| Menu chính | Lựa chọn 1 đến 5 | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

### Chức năng 1: Xem bảng doanh số

1. Kiểm tra bảng có nhân viên hay không.
2. Hiển thị menu phụ.
3. Nếu chọn 1, in danh sách theo thứ tự ban đầu.
4. Nếu chọn 2, tạo danh sách xếp hạng theo doanh số giảm dần.
5. In danh sách kết quả.

### Chức năng 2: Cập nhật nhân viên

1. Hiển thị menu phụ.
2. Nếu chọn 1:
   - Nhập mã nhân viên.
   - Nhập doanh số đơn mới.
   - Tìm nhân viên theo mã.
   - Kiểm tra doanh số là số nguyên dương.
   - Cộng doanh số và in kết quả.
3. Nếu chọn 2:
   - Nhập mã nhân viên.
   - Tìm nhân viên.
   - Nếu có thì xóa khỏi bảng và thông báo kết quả.
   - Nếu không có thì báo lỗi.

### Chức năng 3: Cao nhất và thấp nhất

1. Kiểm tra bảng có nhân viên hay không.
2. Khởi tạo nhân viên đầu tiên là cao nhất và thấp nhất.
3. Duyệt các nhân viên còn lại.
4. Nếu doanh số lớn hơn cao nhất thì cập nhật cao nhất.
5. Nếu doanh số nhỏ hơn thấp nhất thì cập nhật thấp nhất.
6. In hai kết quả.

### Chức năng 4: Thống kê

1. Kiểm tra bảng có nhân viên hay không.
2. Hiển thị menu thống kê.
3. Nếu chọn 1, nhập ngưỡng KPI và đếm nhân viên có doanh số lớn hơn hoặc bằng ngưỡng.
4. Nếu chọn 2, tính tổng doanh số chia cho số nhân viên.
5. In kết quả.

### Chức năng 5: Thoát

In thông báo chốt bảng doanh số và kết thúc chương trình.

## 3. Xếp hạng: sort() hay sorted()

### sort()

- Sắp xếp trực tiếp trên danh sách ban đầu.
- Làm thay đổi thứ tự các phần tử trong bảng.
- Không tạo danh sách kết quả mới.
- Không phù hợp vì bảng gốc cần giữ thứ tự để chấm công.

### sorted()

- Tạo một danh sách mới đã được sắp xếp.
- Không làm thay đổi thứ tự bảng ban đầu.
- Cần thêm bộ nhớ để lưu danh sách kết quả.
- Giữ nguyên thứ tự tương đối của các phần tử có cùng khóa sắp xếp.

### Lựa chọn

Sử dụng `sorted()` với khóa là doanh số giảm dần.

Lý do:
- Bảng gốc không bị thay đổi.
- Nhân viên có doanh số bằng nhau vẫn giữ thứ tự xuất hiện ban đầu.
- Dễ dàng in bảng xếp hạng độc lập với bảng gốc.

Độ phức tạp thời gian trung bình và xấu nhất của việc sắp xếp là O(n log n).

## 4. Cao nhất và thấp nhất trong một lượt

Gọi n là số nhân viên.

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |

### Cách một lượt duyệt

- Khởi tạo hai biến best và worst bằng nhân viên đầu tiên.
- Duyệt lần lượt các nhân viên còn lại.
- Nếu doanh số lớn hơn best thì cập nhật best.
- Nếu doanh số nhỏ hơn worst thì cập nhật worst.
- Kết thúc vòng lặp, trả về hai nhân viên.

Khi doanh số bằng nhau, chương trình không cập nhật nên giữ lại người đứng trước trong bảng.

### Kết luận

Cách một lượt duyệt có thời gian O(n), chỉ cần một số biến nên bộ nhớ phụ O(1).

Cách sắp xếp phải xử lý toàn bộ danh sách theo thứ tự doanh số, tốn O(n log n) thời gian và thêm bộ nhớ để tạo danh sách mới.

Vì vậy, tìm đồng thời cao nhất và thấp nhất bằng một lượt duyệt phù hợp hơn với yêu cầu khi bảng có hàng trăm nghìn nhân viên.
