# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Chọn `1` (`str`) | 4 dòng bảng cước của loại xe đang chọn (`xe 4 chỗ` hoặc `xe 7 chỗ`) | — |
| 2. Chọn loại xe | Chọn `2`, loại xe `4/7` (`str`) | `Đang tính cho xe <4/7> chỗ` | Khác `4`/`7`: `Lỗi: Loại xe phải là 4 hoặc 7` |
| 3. Tính cước một chuyến | Chọn `3`, quãng đường (`str`) | `<km> \| bậc <b> \| <cước>` | `0`, `1000`, `12.55`, `1,5`, `5.`, `.5`, chữ, rỗng: `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | Chọn `4`, danh sách quãng đường cách dấu `;` (`str`) | Từng dòng chuyến và `Tổng <n> chuyến: <cước>` | Không có chuyến nào: `Lỗi: Chưa nhập chuyến nào`; một chuyến sai: `Lỗi: Chuyến thứ <k>: <lỗi>` (không in tổng) |
| 5. Thoát | Chọn `5` (`str`) | `Tạm biệt!` và dừng | Nhập lựa chọn ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `car = "4"` (mặc định xe 4 chỗ).
2. Lặp vô hạn:
   - In menu `show_menu(car)` kèm loại xe đang chọn, đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - `choice == "1"`: gọi `show_table(car)`.
   - `choice == "2"`: đọc loại xe (`4` hoặc `7`), gọi `check_car(text)` trong `try...except ValueError`.
   - `choice == "3"`: đọc quãng đường, gọi `parse_km` $\rightarrow$ `tier_of` $\rightarrow$ `fare` trong `try...except ValueError`.
   - `choice == "4"`: đọc chuỗi chuyến, gọi `many_trips(car, text)` (chỉ trả kết quả khi tất cả chuyến đều hợp lệ); nếu lỗi chỉ in `Lỗi: <thông báo>`, không in từng chuyến hay tổng.
   - `choice == "5"`: in `Tạm biệt!` và `break`.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. `bisect_left` hay `bisect_right`: bảng bậc

Với `LIMITS = [10, 100, 300]` (tương ứng ngưỡng `1.0`, `10.0`, `30.0` km):

| Quãng đường | `tenths` | `bisect_left` (chỉ số 0..3) | Bậc theo `bisect_left` | `bisect_right` (chỉ số 0..3) | Bậc theo `bisect_right` |
|---|---|---|---|---|---|
| `1.0 km` | `10` | `0` | **Bậc 1** (đúng) | `1` | Bậc 2 (sai) |
| `1.1 km` | `11` | `1` | **Bậc 2** (đúng) | `1` | Bậc 2 |
| `10.0 km` | `100` | `1` | **Bậc 2** (đúng) | `2` | Bậc 3 (sai) |
| `10.1 km` | `101` | `2` | **Bậc 3** (đúng) | `2` | Bậc 3 |
| `30.0 km` | `300` | `2` | **Bậc 3** (đúng) | `3` | Bậc 4 (sai) |
| `30.1 km` | `301` | `3` | **Bậc 4** (đúng) | `3` | Bậc 4 |

**Kết luận:** Phải chọn **`bisect_left`**, vì quy tắc nghiệp vụ là **"đến ngưỡng"** (ngưỡng thuộc bậc dưới): `bisect_left` chèn giá trị bằng ngưỡng vào **trước** phần tử ngưỡng đó nên trả về chỉ số bậc dưới.

## 4. Cước lũy tiến: giải thuật, chạy tay `12.5 km`

### Giải thuật từng bước
1. Khởi tạo `total = 0`, `low = 0`.
2. Duyệt từng ngưỡng `limit` và đơn giá `rates[k]` trong `LIMITS`:
   - Nếu `tenths > limit`: cộng phần đầy đủ của bậc `(limit - low) * rates[k] // 10`, rồi đặt `low = limit`.
   - Ngược lại (`tenths <= limit`): cộng phần còn lại `(tenths - low) * rates[k] // 10` và trả về ngay `total`.
3. Nếu `tenths` vượt quá mọi ngưỡng: cộng `(tenths - low) * rates[-1] // 10` và trả về.

### Chạy tay chuyến `12.5 km` (`tenths = 125`, xe 4 chỗ: `RATES["4"] = [12000, 15800, 13600, 11000]`)

| Bậc | Khoảng (đơn vị 0,1 km) | Phần quãng đường trong bậc | Tiền bậc | `total` |
|---|---|---|---|---|
| 1 | `0 .. 10` (1.0 km) | `10 - 0 = 10` (1.0 km) | `10 * 12000 // 10 = 12.000đ` | `12.000đ` |
| 2 | `10 .. 100` (9.0 km) | `100 - 10 = 90` (9.0 km) | `90 * 15800 // 10 = 142.200đ` | `154.200đ` |
| 3 | `100 .. 125` (2.5 km) | `125 - 100 = 25` (2.5 km) | `25 * 13600 // 10 = 34.000đ` | **`188.200đ`** |

### Vì sao lưu theo đơn vị `0,1 km` (số nguyên) thay vì số thực (`float`)?
Số thực dấu phẩy động không biểu diễn chính xác các phân số thập phân (ví dụ `0.1 + 0.2 != 0.3`), có thể dẫn tới lỗi so sánh ngưỡng (như `10.0` lệch thành `10.000000000000002` làm nhảy sang bậc 3) hoặc lệch vài đồng khi tính tiền. Lưu bằng số nguyên `tenths = int(km * 10)` bảo đảm mọi phép so sánh ngưỡng và phép nhân tiền đều **chính xác tuyệt đối**.

## 5. Thêm bậc mới; Big-O

- **Khi thêm một bậc mới** (ví dụ "đến 50 km"):
  - Với cách dùng **`bisect_left` + dữ liệu bảng**: chỉ cần thêm ngưỡng `500` vào list `LIMITS` và thêm đơn giá tương ứng vào `RATES["4"]`, `RATES["7"]` — **không phải sửa mã nguồn** của `tier_of`, `fare` hay `show_table`.
  - Với chuỗi `if ... elif`: phải sửa tay logic điều kiện ở nhiều nơi, dễ nhầm dấu `<` / `<=` và dễ bỏ sót nhánh.
- **Big-O tra bậc (`tier_of`):** **$O(\log B)$** với $B$ là số ngưỡng bậc (nhỏ hơn so với $O(B)$ của chuỗi `if ... elif` hoặc vòng lặp tuyến tính).
