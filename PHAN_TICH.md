# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Cột "còn lại" ghi trạng thái **sau** khi rút phần tử ở vòng đó. Trước vòng 1: `app` = V512, V430, V601; `counter` = V108, V220, V305; `result` rỗng.

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| 1 | V512, V430, V601 | V220, V305 | `("07:05","V512") <= ("07:05","V108")` → Sai, lấy V108 | V108 |
| 2 | V430, V601 | V220, V305 | `("07:05","V512") <= ("07:40","V220")` → Đúng, lấy V512 | V108, V512 |
| 3 | V601 | V220, V305 | `("07:20","V430") <= ("07:40","V220")` → Đúng, lấy V430 | V108, V512, V430 |
| 4 | V601 | V305 | `("08:00","V601") <= ("07:40","V220")` → Sai, lấy V220 | V108, V512, V430, V220 |
| 5 | (rỗng) | V305 | `("08:00","V601") <= ("09:10","V305")` → Đúng, lấy V601 | V108, V512, V430, V220, V601 |
| `for` thứ nhất | (rỗng) | V305 | duyệt `app` rỗng, không thêm gì | không đổi |
| `for` thứ hai | (rỗng) | V305 | lại duyệt `app` rỗng, không thêm gì | không đổi, thiếu V305 |

Kết quả: 5 khách, `app` còn 0 vé, `counter` còn 1 vé, đúng như Console của đề.

## 2. Lỗi cùng giờ đặt

`app[0]` và `counter[0]` là cả tuple `(giờ, mã vé)`. Python so phần đầu trước; hai giờ đều là `"07:05"` nên so tiếp phần sau là **mã vé**. Vì `"V512" <= "V108"` là Sai, chương trình rẽ vào `else` và lấy V108 trước. Mã vé không mang ý nghĩa thứ tự nên không được tham gia so sánh.

Sửa để chỉ so giờ đặt:

```python
if app[i][0] <= counter[j][0]:
```

Khi hai giờ bằng nhau, `<=` cho kết quả Đúng nên vé ứng dụng được lấy trước, đúng quy định của hãng. Giờ dạng `"HH:MM"` luôn đủ hai chữ số nên so chuỗi cũng chính là so thời gian.

## 3. Lỗi bỏ sót khách

Dòng sai là vòng `for time, code in app:` **thứ hai**: đáng lẽ phải duyệt `counter`. Khi ứng dụng hết vé trước, phần còn lại nằm ở `counter` nhưng không vòng nào nối nó vào, nên V305 bị bỏ lại.

Khi quầy hết vé trước, `counter` đã rỗng, không còn khách quầy nào để sót, nên lỗi **thiếu khách** không lộ ra. Tuy vậy kết quả vẫn sai theo kiểu khác: phần còn lại của `app` bị nối **hai lần**. Ví dụ bộ thử 4 ở mục 8, mã cũ trả `V21, V11, V12, V13, V11, V12, V13`.

Sửa: vòng thứ hai duyệt `counter[j:]`.

## 4. Lỗi sửa list vào và cách dùng chỉ số

`pop(0)` rút phần tử ra khỏi chính list của nơi gọi, vì tham số trong hàm và biến bên ngoài cùng trỏ tới một list. Vòng `while` rút cả 3 vé ứng dụng và 2 vé quầy (V108, V220) rồi dừng vì `app` rỗng. Do đó `len(app)` là 0 và `len(counter)` là 1.

Vé còn lại đúng là V305 vì nó đặt muộn nhất (09:10): vé ứng dụng cuối cùng (08:00) được lấy trước nó, và lúc đó vòng lặp dừng. Đây cũng chính là vé bị bỏ sót ở mục 3.

Viết lại bằng hai chỉ số, chỉ đọc chứ không rút phần tử:

```python
i, j = 0, 0
while i < len(app) and j < len(counter):
    if app[i][0] <= counter[j][0]:
        result.append(app[i][1])
        i += 1
    else:
        result.append(counter[j][1])
        j += 1
for time, code in app[i:]:
    result.append(code)
for time, code in counter[j:]:
    result.append(code)
```

`pop(0)` còn chậm vì sau khi bỏ phần tử đầu, Python phải dời n − 1 phần tử còn lại sang trái một ô: mỗi lần tốn O(n) bước. Rút hết list dài n tốn (n − 1) + (n − 2) + … + 0 = n(n − 1)/2 bước, tức O(n²). Tăng chỉ số chỉ tốn O(1).

## 5. Lỗi ứng với bước nào

Các bước của giải thuật trộn:

- **B1.** Tạo `result` rỗng, đặt `i = 0`, `j = 0`.
- **B2.** Khi cả hai list còn phần tử, so hai phần tử đang xét theo đúng tiêu chí.
- **B3.** Lấy phần tử nhỏ hơn vào `result`, dời chỉ số bên đó (bằng nhau thì lấy bên trái).
- **B4.** Khi một bên hết, nối phần còn lại của cả hai bên.
- **B5.** Trả về `result`; hai list vào giữ nguyên.

| Lỗi | Bước | Sai ở đâu |
|---|---|---|
| V108 lên trước V512 | B2 | So cả tuple thay vì chỉ so giờ đặt |
| Hai list vào bị rút phần tử | B1 và B3 | Không có chỉ số `i`, `j`; dùng `pop(0)` thay vì dời chỉ số |
| Thiếu V305 | B4 | Nối `app` hai lần, không nối `counter` |

## 6. Số phép so sánh và độ phức tạp

Sau khi sửa, kịch bản cần **5 phép so sánh giờ đặt**:

| Lần | So sánh | Lấy |
|---|---|---|
| 1 | 07:05 (V512) <= 07:05 (V108) → Đúng | V512 |
| 2 | 07:20 (V430) <= 07:05 (V108) → Sai | V108 |
| 3 | 07:20 (V430) <= 07:40 (V220) → Đúng | V430 |
| 4 | 08:00 (V601) <= 07:40 (V220) → Sai | V220 |
| 5 | 08:00 (V601) <= 09:10 (V305) → Đúng | V601 |

Sau đó ứng dụng hết vé, V305 được nối vào mà không cần so.

Với n vé ứng dụng và m vé quầy (đều khác 0), mỗi lần so lấy ra một vé nên có nhiều nhất n + m − 1 phép so sánh; kịch bản có 3 + 3 − 1 = 5, đúng mức nhiều nhất. Thời gian **O(n + m)**, bộ nhớ cho list kết quả O(n + m).

## 7. Nếu đổi quy định cùng giờ

Bỏ đúng một ký tự `=`: đổi `<=` thành `<` trong `app[i][0] <= counter[j][0]`. Khi hai giờ bằng nhau, điều kiện thành Sai nên vé quầy được lấy trước.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Một nguồn rỗng: `app = []`, `counter = [("06:00","V21"), ("06:30","V22")]` | V21, V22 | V21, V22 (mã cũ: list rỗng) |
| Cùng giờ ở đầu: `app = [("06:00","V900"), ("06:30","V901")]`, `counter = [("06:00","V001"), ("07:00","V002")]` | V900, V001, V901, V002 | V900, V001, V901, V002 (mã cũ: V001, V900, V901) |
| Quầy còn nhiều vé khi ứng dụng hết: `app = [("05:00","V11")]`, `counter = [("06:00","V21"), ("07:00","V22"), ("08:00","V23")]` | V11, V21, V22, V23 | V11, V21, V22, V23 (mã cũ: chỉ V11) |
| Ứng dụng còn nhiều vé khi quầy hết: `app = [("06:00","V11"), ("07:00","V12"), ("08:00","V13")]`, `counter = [("05:00","V21")]` | V21, V11, V12, V13 | V21, V11, V12, V13 (mã cũ: V21, V11, V12, V13, V11, V12, V13) |

Chạy `python len_xe.py` sau khi sửa:

```
Thứ tự lên xe: V512, V108, V430, V220, V601, V305
Số khách: 6
Vé bán qua ứng dụng: 3 | Vé bán tại quầy: 3
```

Chạy `pytest -q`: `6 passed` (mã cũ: `6 failed`).
