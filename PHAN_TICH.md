# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Sổ đặt cọc: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | Có (`seen.index(350) == 1`) → trả về `((1, 1), 2)` |

Hàm dừng ngay ở `j = 1` và báo khớp đơn `1` với chính đơn `1` (`350 + 350`), xét 2 khoản.

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** Dòng `seen.append(amounts[j])` đặt **trước** hai dòng tính `need = transfer - amounts[j]` và kiểm tra `if need in seen:`.
- **Trái với bước nào của giải thuật:** Trái với nguyên tắc **"tra trước, ghi sau"** — cụ thể là thực hiện **B5** (ghi khoản đang xét vào `seen`) trước **B3–B4** (tính `need` và tra `need` trong `seen`). Khi `transfer == 2 * amounts[j]` (tức `need == amounts[j]`), phần tử vừa thêm vào `seen` lập tức khớp với chính nó.
- **Vì sao khoản 1500 và 1600 không lộ ra lỗi này:**
  - Với `transfer = 1500`, một đơn chỉ bị ghép với chính nó nếu có giá trị `750`. Sổ không có đơn nào bằng `750`, nên hàm chạy tới `j = 3` (`600`) và khớp đúng với `900` ở vị trí `0` → `((0, 3), 4)`.
  - Với `transfer = 1600`, một đơn chỉ bị ghép với chính nó nếu có giá trị `800`. Đơn `800` nằm ở cuối sổ (`j = 5`), nhưng hàm đã tìm thấy cặp `350 + 1250` ở `j = 2` và trả về `((1, 2), 3)` trước khi duyệt tới `j = 5`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với sổ $n = 60{,}000$ đơn không có cặp nào khớp, ở vòng lặp thứ `j` (từ `0` đến `n - 1`), `seen` là một `list` có `j + 1` phần tử (do đã `append` trước khi tra). Toán tử `need in seen` phải duyệt tuần tự qua toàn bộ `j + 1` phần tử mới kết luận không có.
- Tổng số phép so sánh trong các lần `need in seen`:
  $$1 + 2 + \dots + n = \frac{n(n + 1)}{2} = \frac{60{,}000 \times 60{,}001}{2} = 1{,}800{,}030{,}000 \approx 1{,}8 \times 10^9 \text{ phép so sánh.}$$
  *(Ngay cả khi chuyển sang tra trước ghi sau nhưng vẫn giữ `seen` là `list`, số phép so sánh vẫn là $0 + 1 + \dots + (n - 1) = \frac{n(n - 1)}{2} = 1{,}799{,}970{,}000 \approx 1{,}8 \times 10^9$.)*
- **Vì sao chỉ có một vòng `for` mà vẫn là $O(n^2)$:** Vì thao tác `need in seen` trên `list` tự nó đã là một vòng lặp tuyến tính ẩn bên trong, tốn $O(k)$ với $k$ là kích thước hiện tại của `seen` (tăng từ $1$ đến $n$). Lặp $n$ lần một thao tác tốn trung bình $O(n)$ dẫn tới tổng độ phức tạp thời gian là $O(n^2)$, tương đương vét cạn hai vòng lặp lồng nhau.

## 4. Ghi gì vào từ điển

- Sau khi đổi `seen` sang từ điển (`dict`), phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí gốc** trong sổ), chứ không chỉ lưu mỗi số tiền (như dùng `set`).
- **Lý do:** Kế toán cần biết đúng **vị trí (chỉ số) `(i, j)`** của hai đơn trong sổ để đánh dấu đã thu. Khi tra thấy `need in seen`, ta cần lấy ngay chỉ số `i = seen[need]` trong $O(1)$. Nếu chỉ lưu số tiền mà không lưu vị trí, ta sẽ không biết đơn `need` nằm ở đâu (và nếu phải gọi `amounts.index(need)` để tìm lại vị trí thì lại tốn $O(n)$).

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Sổ đặt cọc: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? | Hành động sau tra |
|---|---|---|---|---|---|
| 0 | 900 | `{}` | -200 | Không | Ghi `seen[900] = 0` |
| 1 | 350 | `{900: 0}` | 350 | Không | Ghi `seen[350] = 1` |
| 2 | 1250 | `{900: 0, 350: 1}` | -550 | Không | Ghi `seen[1250] = 2` |
| 3 | 600 | `{900: 0, 350: 1, 1250: 2}` | 100 | Không | Ghi `seen[600] = 3` |
| 4 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | 350 | Có (`seen[350] == 1`) | Trả về `((1, 4), 5)` |

- Hàm dừng ở **`j = 4`** và trả về **`((1, 4), 5)`** (đơn 1 và 4: `350 + 350`, xét 5 khoản).

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn cùng `350` ở vị trí `1` và `4`: khi `j = 4`, **`seen[350]` đang bằng `1`** (vị trí của đơn `350` đầu tiên đã được ghi ở vòng `j = 1`).
- Nếu sổ có **ba đơn `350`** (giả sử ở các vị trí $i_1 < i_2 < i_3$) và khoản chuyển là `700`, hàm sẽ dừng ngay khi gặp đơn `350` thứ hai ($j = i_2$) vì lúc đó `need = 350` đã có trong `seen` với giá trị $i_1$. Do đó hàm trả về **cặp hai đơn đầu tiên `(i_1, i_2)`** (với sổ gốc có thêm đơn `350` thứ ba sau vị trí `4` thì vẫn trả về `(1, 4)`), không cần xét đến đơn `350` thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Độ phức tạp thời gian:** Trung bình **$O(n)$** — duyệt qua tối đa $n$ phần tử, mỗi bước tra cứu `need in seen`, truy xuất `seen[need]` và gán `seen[amounts[j]] = j` trên `dict` mất trung bình $O(1)$.
- **Độ phức tạp bộ nhớ phụ:** **$O(n)$** — từ điển `seen` lưu tối đa $n$ phần tử.
- **Vì sao không xếp sổ rồi dùng hai con trỏ:**
  1. Xếp lại trực tiếp `amounts` sẽ làm **mất vị trí gốc** của các đơn trong sổ (kế toán cần chỉ số gốc để đánh dấu đã thu; đặc tả cũng cấm xếp lại `amounts`).
  2. Nếu tạo thêm mảng phụ lưu cặp `(số tiền, chỉ số gốc)` rồi sắp xếp để giữ vị trí, ta vừa tốn thời gian sắp xếp **$O(n \log n)$** (chậm hơn $O(n)$ của bảng băm), vừa vẫn tốn **$O(n)$** bộ nhớ phụ — không có lợi hơn cách dùng từ điển duyệt một lượt.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `find_two_deposits([], 1500)` | `(None, 0)` | `(None, 0)` |
| Một đơn: `find_two_deposits([900], 1800)` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `find_two_deposits([900, 350, 1250, 600, 350, 800], 700)` | `((1, 4), 5)` | `((1, 4), 5)` |
| Khoản chuyển bằng hai lần một đơn duy nhất: `find_two_deposits([900, 350, 1250, 600, 350, 800], 1800)` | `(None, 6)` | `(None, 6)` |
| Không có cặp: `find_two_deposits([900, 350, 1250, 600, 350, 800], 5000)` | `(None, 6)` | `(None, 6)` |
