# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

| Vòng (j) | Lệnh gán              | \_data sau vòng                                      |
| -------- | --------------------- | ---------------------------------------------------- |
| 1        | \_data[2] = \_data[1] | ['Đón khách', 'Bến Thành', 'Bến Thành', None]        |
| 2        | \_data[3] = \_data[2] | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành'] |

Vòng làm mất "Sân bay": ngay vòng j = 1, vì ô số 2 bị ghi đè trước khi "Sân bay" được chuyển sang ô số 3. Vòng tiếp theo lại lấy "Bến Thành" đã bị lặp để ghi vào ô số 3

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng đúng phải chạy từ cuối về vị trí cần chèn:

| Vòng (j) | Lệnh gán              | \_data sau vòng                                    |
| -------- | --------------------- | -------------------------------------------------- |
| 3        | \_data[3] = \_data[2] | ['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']   |
| 2        | \_data[2] = \_data[1] | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay'] |

Sau đó gán \_data[1] = "Chợ Lớn" được:

['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']

Có 2 lần dịch tham chiếu vì có 3 - 1 = 2 điểm nằm từ vị trí chèn trở đi

## 3. Vì sao lần chèn thứ hai báo IndexError

Vì sau lần chèn đầu theo mã cũ, \_size tăng từ 3 lên 4, trong khi \_capacity vẫn là 4. Vùng nhớ đã đầy. Lần chèn thứ hai dùng index = -1. Mã cũ không đổi chỉ số âm thành chỉ số hợp lệ, nên vòng lặp bắt đầu từ j = -1 và tiếp tục đến j = 3. Khi chạy đến j = 3, lệnh ghi \_data[4] vượt quá các chỉ số hợp lệ của mảng (0 đến 3), nên phát sinh IndexError. Mã cũ cũng không kiểm tra và mở rộng vùng nhớ trước khi chèn

## 4. Chỉ số âm

Mã hiện tại chỉ xử lý trường hợp index > \_size, không xử lý chỉ số âm. Vì vậy index = -1 bị dùng trực tiếp làm chỉ số Python âm, không đúng vị trí chèn theo yêu cầu

## 5. Số tham chiếu phải dịch; Big-O

| Chèn vào | Số tham chiếu dịch |
| -------- | ------------------ |
| 0        | 6                  |
| 2        | 4                  |
| len      | 0                  |

## 6. Bộ dữ liệu thử

| Dữ liệu                                                         | Kết quả mong đợi          | Sau khi sửa |
| --------------------------------------------------------------- | ------------------------- | ----------- |
| Lộ trình rỗng: [], chèn (0, "A")                                | ['A']                     | Đạt         |
| Mảng đầy: ['A', 'B'] với sức chứa 2, chèn (0, "X") rồi (0, "Y") | ['Y', 'X', 'A', 'B']      | Đạt         |
| Chỉ số âm: ['A', 'B', 'C'], chèn (-1, "X") và (-99, "Y")        | ['Y', 'A', 'B', 'X', 'C'] | Đạt         |
| Chỉ số vượt: ['A', 'B', 'C'], chèn (99, "Z")                    | "Z") ['A', 'B', 'C', 'Z'] | Đạt         |
