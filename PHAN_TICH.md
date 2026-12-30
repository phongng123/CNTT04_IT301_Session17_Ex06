# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
|1 |Miền Đông + Miền Tây |['05:30', '06:00', '09:15', '13:00', '22:00'] |

## 2. Các giá trị k theo số bến
|Số bến | giá trị k |
|1 | không có |
|2 | không có |
|3 |1 |
|4 |1, 2 |
## 3. Lỗi làm đổi lịch gốc
result = schedules[0] không tạo list mới mà chỉ tham chiếu đến list đầu tiên. Khi chỉ có một bến vòng lặp không chạy nên result vẫn trỏ đến only nên board.append("21:00") làm lịch gốc cũng thay đổi. Từ hai bến trở lên merge() trả về list mới nên không còn tham chiếu trực tiếp đến lịch gốc
## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng
Dòng result = schedules[0] gây IndexError khi schedules rỗng nên đổi thành result = [] để xử lý được cả trường hợp không có bến một bến hoặc nhiều bến
## 5. Các lần gọi merge sau khi sửa
- Lần 1: merge([], mien_dong) → ['05:30', '09:15', '22:00']
- Lần 2: merge(result, mien_tay) → ['05:30', '06:00', '09:15', '13:00', '22:00']
- Lần 3: merge(result, an_suong) → ['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00']
## 6. Số phép so sánh của trộn lần lượt
- Với k = 3, m = 50: tối đa 248 phép so sánh
- Với k = 30, m = 50: tối đa 23.171 phép so sánh
- Dữ liệu ba bến ban đầu: lần 1 có 0 phép, lần 2 có 4 phép, lần 3 có 7 phép, tổng 11 phép so sánh
## 7. So với nối rồi Merge sort
- Nối tất cả list rồi dùng Merge sort có độ phức tạp O(km\log(km))
- Cách này có thể tốt hơn khi có nhiều bến vì sắp xếp toàn bộ dữ liệu một lần, nhưng phải sắp xếp lại cả những list đã có thứ tự
## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
|Không bến: [] |[] |Chờ chạy |
|Một bến: [["08:00", "20:00"]] |['08:00', '20:00'] |Chờ chạy |
|Hai bến: [["05:30", "09:15"], ["06:00", "13:00"]] |['05:30', '06:00', '09:15', '13:00'] |Chờ chạy |
|Có bến rỗng ở giữa: [["05:30", "09:15"], [], ["07:00", "10:30"]] |['05:30', '07:00', '09:15', '10:30'] |Chờ chạy |