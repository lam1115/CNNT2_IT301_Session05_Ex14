# Phân tích và thiết kế: hoạt động mới nhất trước

## 1. Input / Output

| Hàm                         | Đầu vào (kiểu dữ liệu)                                                   | Trả về khi hợp lệ                                                       | Trả về trong các bẫy                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `latest_first_v1(events)`   | `events`: list chứa các sự kiện theo thứ tự cũ đến mới                   | List mới chứa các sự kiện theo thứ tự mới đến cũ                        | List rỗng trả `[]`; một sự kiện trả list chứa chính sự kiện đó                                                                                  |
| `latest_first_v2(events)`   | `events`: list chứa các sự kiện theo thứ tự cũ đến mới                   | List mới chứa các sự kiện theo thứ tự mới đến cũ                        | Xử lý tương tự giải pháp 1; không sửa list đầu vào                                                                                              |
| `recent_message(events, k)` | `events`: list sự kiện; `k`: số nguyên dương chỉ số sự kiện cần hiển thị | Chuỗi thông báo gồm số sự kiện thực tế và nội dung các sự kiện mới nhất | List rỗng trả `"Chưa có hoạt động nào."`; `k <= 0` trả `"Số sự kiện cần hiện phải lớn hơn 0."`; nếu `k` lớn hơn số sự kiện thì hiển thị toàn bộ |

## 2. Giải pháp 1: Chèn vào đầu danh sách

### Ý tưởng

Tạo một list mới rỗng, duyệt lần lượt từng sự kiện trong nhật ký gốc và chèn sự kiện đó vào vị trí đầu tiên bằng `insert(0, event)`.

Mỗi lần chèn vào đầu list, các phần tử đã có phải dịch sang phải một vị trí. Khi số lượng sự kiện tăng, số lần dịch chuyển cũng tăng theo.

Độ phức tạp thời gian: **O(n²)**.

### Minh họa trên ví dụ

Nhật ký ban đầu:

`["Đặt GrabBike", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Nhận ưu đãi"]`

Duyệt từng sự kiện và chèn vào đầu list:

- Bước 1: `["Đặt GrabBike"]`
- Bước 2: `["Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 3: `["Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 4: `["Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 5: `["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`

Kết quả đúng thứ tự mới nhất trước nhưng phải dịch chuyển nhiều phần tử.

### Mã giả

```text
Tạo list result rỗng

Với mỗi event trong events:
    Chèn event vào vị trí đầu tiên của result

Trả về result
```

## 3. Giải pháp 2: Sao chép và đổi chỗ hai đầu

### Ý tưởng

Tạo một list mới và sao chép lần lượt các sự kiện từ nhật ký gốc bằng `append()`. Sau đó sử dụng hai biến `left` và `right` để xác định vị trí đầu và cuối list.

Mỗi vòng lặp đổi chỗ hai phần tử ở hai đầu, sau đó tăng `left` và giảm `right`. Quá trình kết thúc khi hai vị trí gặp nhau hoặc vượt qua nhau.

Cách này không cần dịch chuyển hàng loạt phần tử khi chèn. Mỗi phần tử chỉ được sao chép một lần và tối đa tham gia một lần đổi chỗ.

Độ phức tạp thời gian: **O(n)**.

### Minh họa trên ví dụ

Nhật ký ban đầu:

`["Đặt GrabBike", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Nhận ưu đãi"]`

Sau khi sao chép:

`["Đặt GrabBike", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Nhận ưu đãi"]`

Tiến hành đổi chỗ:

- Lần 1: Đổi vị trí đầu và cuối.

`["Nhận ưu đãi", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Đặt GrabBike"]`

- Lần 2: Đổi vị trí thứ hai và vị trí gần cuối.

`["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`

- Kết thúc: Phần tử ở giữa giữ nguyên.

Kết quả:

`["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`

### Mã giả

```text
Tạo list result rỗng

Với mỗi event trong events:
    Thêm event vào cuối result

left = 0
right = độ dài result - 1

Trong khi left < right:
    Đổi chỗ result[left] và result[right]
    Tăng left lên 1
    Giảm right đi 1

Trả về result
```

## 4. Đo thời gian và số thao tác

Sử dụng `timeit` để đo thời gian thực hiện hai giải pháp với các kích thước dữ liệu khác nhau.

### Công thức đếm thao tác

**Giải pháp 1:**

Mỗi lần chèn vào đầu list phải dịch chuyển toàn bộ phần tử đã có.

Tổng số tham chiếu phải dịch chuyển:

\[
0+1+2+\ldots +(n-1)=\frac{n(n-1)}{2}
\]

**Giải pháp 2:**

Số lần đổi chỗ:

\[
\left\lfloor\frac{n}{2}\right\rfloor
\]

Mỗi lần đổi chỗ ghi lại hai tham chiếu. Vì vậy, số tham chiếu được ghi khi đổi chỗ là:

\[
2\left\lfloor\frac{n}{2}\right\rfloor
\]

Ngoài ra, quá trình sao chép bằng `append()` thực hiện thêm n lần.

### Kết quả đo tham khảo

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | GP1: tham chiếu dịch | GP2: tham chiếu ghi khi đổi chỗ |
| ---------: | -----------------: | -----------------: | -------------------: | ------------------------------: |
|     25.000 |           0,074606 |           0,001488 |          312.487.500 |                          24.000 |
|     50.000 |           0,256193 |           0,002744 |        1.249.975.000 |                          50.000 |
|    100.000 |           1,053976 |           0,005632 |        4.999.950.000 |                         100.000 |

Phiên bản Python và máy đo tham khảo: Python 3.13.5, môi trường Linux x86_64.

_Lưu ý: Đây là số đo tham khảo trong môi trường thực thi của lần đo. Khi chạy trên máy khác, thời gian có thể thay đổi. Số thao tác được tính theo công thức, không phụ thuộc vào máy đo._

## 5. So sánh

| Tiêu chí             | Giải pháp 1                                                  | Giải pháp 2                                              |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| Thời gian (Big-O)    | O(n²) do phải dịch chuyển phần tử khi chèn vào đầu           | O(n) do sao chép và đổi chỗ                              |
| Bộ nhớ phụ (Big-O)   | O(n) do tạo list mới                                         | O(n) do tạo list mới                                     |
| Kết quả đo           | Thời gian tăng nhanh khi số lượng sự kiện tăng               | Thời gian thấp hơn đáng kể                               |
| Dễ đọc, dễ bảo trì   | Dễ hiểu, code ngắn nhưng thao tác chèn đầu gây tốn thời gian | Dễ hiểu, cần thêm hai biến xác định vị trí đầu và cuối   |
| Phù hợp với bối cảnh | Không phù hợp với nhật ký có hàng trăm nghìn sự kiện         | Phù hợp với nhật ký lớn và yêu cầu thời gian xử lý nhanh |

### Giải pháp được chọn và lý do

Chọn **giải pháp 2 (`latest_first_v2`)** để sử dụng trong hàm `recent_message()`.

Lý do:

- Có độ phức tạp thời gian O(n), tốt hơn O(n²) của giải pháp 1.
- Không phải dịch chuyển hàng loạt phần tử khi chèn vào đầu list.
- Có thể xử lý danh sách gồm 200.000 sự kiện nhanh hơn đáng kể.
- Không sửa nhật ký gốc và luôn tạo list mới.
- Hai giải pháp cho cùng kết quả nên việc lựa chọn giải pháp 2 không làm thay đổi kết quả nghiệp vụ.

Hàm `recent_message()` sử dụng giải pháp 2 để đảo thứ tự nhật ký, sau đó lấy số lượng sự kiện phù hợp với `k` để tạo thông báo.

## 6. Chạy tay

Sử dụng nhật ký:

`["A", "B", "C", "D"]`

| Bước    | Giải pháp 1            | Giải pháp 2            |
| ------- | ---------------------- | ---------------------- |
| Ban đầu | `[]`                   | `["A", "B", "C", "D"]` |
| Bước 1  | `["A"]`                | `["D", "B", "C", "A"]` |
| Bước 2  | `["B", "A"]`           | `["D", "C", "B", "A"]` |
| Bước 3  | `["C", "B", "A"]`      | Hoàn thành             |
| Bước 4  | `["D", "C", "B", "A"]` | Hoàn thành             |

**Số tham chiếu phải dịch:**

- Giải pháp 1: 0 + 1 + 2 + 3 = 6 tham chiếu.
- Giải pháp 2: Không phải dịch chuyển phần tử; thực hiện 2 lần đổi chỗ, tương ứng 4 lượt ghi tham chiếu khi đổi chỗ.

## 7. Kiểm thử các trường hợp đặc biệt

| Trường hợp            | Dữ liệu đầu vào                         | Kết quả mong đợi                           |
| --------------------- | --------------------------------------- | ------------------------------------------ |
| Nhật ký rỗng          | `[]`                                    | `[]`                                       |
| Một sự kiện           | `["A"]`                                 | `["A"]`                                    |
| Nhật ký nhiều sự kiện | `["A", "B", "C", "D"]`                  | `["D", "C", "B", "A"]`                     |
| Sự kiện trùng tên     | `["A", "A", "B"]`                       | `["B", "A", "A"]`                          |
| k nhỏ hơn số sự kiện  | `events = ["A", "B", "C", "D"], k = 2`  | `2 hoạt động gần nhất: D, C`               |
| k lớn hơn số sự kiện  | `events = ["A", "B", "C", "D"], k = 10` | `4 hoạt động gần nhất: D, C, B, A`         |
| k bằng 0              | `k = 0`                                 | `Số sự kiện cần hiện phải lớn hơn 0.`      |
| k âm                  | `k = -1`                                | `Số sự kiện cần hiện phải lớn hơn 0.`      |
| Không sửa dữ liệu gốc | `["A", "B", "C", "D"]`                  | List ban đầu giữ nguyên sau khi gọi hàm    |
| Dữ liệu lớn           | 200.000 sự kiện, k = 2                  | `2 hoạt động gần nhất: SK199999, SK199998` |

## 8. Kết luận

Bài toán yêu cầu đảo thứ tự nhật ký hoạt động từ cũ nhất trước thành mới nhất trước, đồng thời giữ nguyên dữ liệu ban đầu.

Hai giải pháp đều cho kết quả chính xác nhưng có sự khác biệt về hiệu năng. Giải pháp 1 sử dụng thao tác chèn vào đầu list nên có độ phức tạp O(n²). Giải pháp 2 sao chép dữ liệu và đổi chỗ hai đầu nên có độ phức tạp O(n).

Giải pháp 2 được lựa chọn để sử dụng trong `recent_message()` vì phù hợp hơn với dữ liệu lớn, giảm số thao tác và đáp ứng yêu cầu xử lý 200.000 sự kiện trong vòng 1 giây.
