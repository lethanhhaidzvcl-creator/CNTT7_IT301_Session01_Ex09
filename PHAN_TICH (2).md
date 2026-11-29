# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | Chuỗi `str` | Số nguyên từ 0 đến 23 | Thừa khoảng trắng: vẫn đọc được giờ; sai định dạng hoặc ngoài khoảng: `None`. |
| `count_by_hour(times)` | Danh sách chuỗi `list[str]` | Tuple gồm list 24 số nguyên và số dòng lỗi (0 nếu tất cả hợp lệ) | Dòng sai tăng biến đếm lỗi; giờ bằng 0 vẫn được đếm; danh sách rỗng hoặc toàn lỗi cho 24 ô bằng 0. |
| `peak_hour_message(times)` | Danh sách chuỗi `list[str]` | Chuỗi thông báo giờ cao điểm, số đơn và số dòng lỗi | Bằng nhau chọn giờ sớm hơn; giờ một chữ số thêm 0 ở đầu; không có đơn hợp lệ thì thông báo chưa có đơn hàng hợp lệ; dòng lỗi được bỏ qua và thống kê. |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày có 24 giờ, từ 0 đến 23. Mỗi đơn hợp lệ chỉ thuộc một khung giờ. Khởi tạo `counts = [0] * 24`, sau đó tăng `counts[hour]` khi gặp một đơn hợp lệ. Không cần lưu lại thời điểm từng đơn vì kết quả chỉ phụ thuộc số đơn của mỗi giờ.

| Giờ | Số đơn |
|---|---|
| 09 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

Các ô còn lại bằng 0. Có 8 đơn hợp lệ và 3 dòng lỗi (`24:10`, `07:60`, `9:05`). Giờ cao điểm là 20:00 - 20:59.

## 3. Các bước kiểm tra trong parse_hour

1. Dùng `strip()` để bỏ khoảng trắng hai đầu.
2. Kiểm tra độ dài đúng 5 ký tự.
3. Kiểm tra dấu `:` ở vị trí chỉ số 2.
4. Kiểm tra hai ký tự giờ và hai ký tự phút đều là chữ số ASCII từ 0 đến 9.
5. Chuyển giờ và phút sang số nguyên bằng `int()`.
6. Kiểm tra giờ thuộc 0..23, phút thuộc 0..59. Nếu sai trả về `None`, nếu đúng trả về giờ.

Kiểm tra độ dài trước giúp tránh truy cập chỉ số không tồn tại. Kiểm tra dấu phân cách và chữ số trước khi chuyển kiểu giúp loại dữ liệu sai cấu trúc và tránh lỗi `ValueError` khi gọi `int()`.

## 4. Mã giả của peak_hour_message

```text
HÀM peak_hour_message(times):
    counts, invalid = count_by_hour(times)
    peak_hour = 0
    CHO hour từ 1 đến 23:
        NẾU counts[hour] > counts[peak_hour]:
            peak_hour = hour
    NẾU counts[peak_hour] == 0:
        TRẢ VỀ thông báo chưa có đơn hợp lệ và số dòng lỗi
    TRẢ VỀ thông báo giờ cao điểm (HH:00 - HH:59), số đơn và số dòng lỗi
```

Duyệt giờ theo thứ tự tăng dần và chỉ cập nhật khi số đơn lớn hơn (không dùng >=), vì vậy nếu bằng nhau thì giữ giờ sớm hơn. Khi hiển thị dùng định dạng `02d` để có hai chữ số.

## 5. Độ phức tạp

Gọi n là số dòng dữ liệu, giả sử mỗi dòng có độ dài giới hạn như định dạng thời điểm trong đề.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n + 24) = O(n) | O(1) |

Nếu chuỗi đầu vào có độ dài không giới hạn, `strip()` có thể tốn O(m) thời gian và bộ nhớ với m là độ dài chuỗi; khi đó tổng thời gian phụ thuộc tổng độ dài các dòng. Bảng trên dùng giả định chuỗi ngắn của bài toán.

So với cách lưu tất cả các giờ rồi sắp xếp: cách đó cần O(n) bộ nhớ để lưu giờ và O(n log n) thời gian trong trường hợp xấu nhất khi dùng sắp xếp so sánh thông thường. Cách 24 ô đếm chỉ cần một lượt qua dữ liệu và một lượt qua 24 ô, nên thời gian O(n), bộ nhớ phụ O(1).

## 6. Thêm khung giờ vắng nhất

Tận dụng list `counts` đã có, không duyệt lại danh sách đơn hàng. Khởi tạo `quiet_hour = None`, duyệt từ 0 đến 23, bỏ qua ô bằng 0. Nếu chưa có giờ vắng nhất hoặc số đơn tại giờ hiện tại nhỏ hơn số đơn của giờ vắng nhất thì cập nhật. Nếu bằng nhau, giữ giờ sớm hơn. Nếu không có ô dương thì thông báo chưa có đơn hợp lệ.

Với dữ liệu chạy thử, giờ vắng nhất là 09:00 - 09:59 (1 đơn). Chỉ thêm một lượt duyệt 24 ô và một biến, nên độ phức tạp vẫn là O(n) thời gian và O(1) bộ nhớ phụ. Đây là đề xuất mở rộng thiết kế, không cần thay đổi ba hàm bắt buộc.
