# PHAN_TICH.md – BÀI 6: LỖI BẢNG ĐIỆN TỬ GỘP LỊCH NHIỀU BẾN FUTA

## 1. Chạy tay code cũ với ba bến

Dữ liệu:

```python
mien_dong = ["05:30", "09:15", "22:00"]
mien_tay = ["06:00", "13:00"]
an_suong = ["07:00", "10:30", "23:00"]
```

Code cũ:

```python
result = schedules[0]
for k in range(1, len(schedules) - 1):
    result = merge(result, schedules[k])
```

Có 3 bến nên `len(schedules) = 3`, vòng lặp là `range(1, 2)`, chỉ có `k = 1`.

| Vòng | k | Hai list đem trộn | result sau vòng |
|---|---:|---|---|
| 1 | 1 | `mien_dong` và `mien_tay` | `['05:30', '06:00', '09:15', '13:00', '22:00']` |

Bến An Sương ở vị trí chỉ số 2 không bao giờ được trộn vì `range(1, len(schedules) - 1)` dừng trước chỉ số cuối cùng. Do đó, toàn bộ chuyến `07:00`, `10:30`, `23:00` bị bỏ sót.

## 2. Các giá trị k của vòng lặp cũ

Với `range(1, len(schedules) - 1)`:

| Số bến | Biểu thức range | Các giá trị k |
|---:|---|---|
| 1 | `range(1, 0)` | Không có |
| 2 | `range(1, 1)` | Không có |
| 3 | `range(1, 2)` | 1 |
| 4 | `range(1, 3)` | 1, 2 |

Vòng lặp luôn bỏ qua bến cuối cùng vì cận phải của `range` không được lấy.

## 3. Vì sao lịch gốc bị thay đổi?

Dòng gây ra việc dùng chung list:

```python
result = schedules[0]
```

Dòng này không tạo list mới. `result` và `schedules[0]` cùng tham chiếu đến một list. Với một bến, vòng lặp không chạy nên `merge()` không tạo list mới; khi `board.append("21:00")`, list gốc `only` cũng bị thay đổi.

Lưu ý: nhận định “không bị khi có từ hai bến trở lên” không đúng với code cũ. Với đúng 2 bến, `range(1, 1)` cũng không chạy, nên `result` vẫn tham chiếu đến bến đầu tiên và việc thêm phần tử vào kết quả cũng làm đổi lịch gốc. Với từ 3 bến trở lên, vòng lặp có ít nhất một lượt; lần gọi `merge()` đầu tiên tạo list mới, nên sau đó `result` không còn tham chiếu đến list gốc của bến đầu tiên. Tuy nhiên code vẫn bỏ bến cuối.

## 4. Lỗi ngày nghỉ lễ và cách khởi tạo result

Dòng gây `IndexError`:

```python
result = schedules[0]
```

Khi `schedules = []`, không tồn tại phần tử có chỉ số 0 nên Python phát sinh `IndexError`.

Cách sửa là khởi tạo:

```python
result = []
```

Sau đó duyệt tất cả các lịch:

```python
for schedule in schedules:
    result = merge(result, schedule)
```

Cách này xử lý đồng thời cả ba lỗi:

- `schedules` rỗng: không vào vòng lặp, trả về list rỗng mới.
- Chỉ có một bến: `merge([], schedule)` tạo list kết quả mới, không dùng chung list gốc.
- Có nhiều bến: vòng lặp duyệt tất cả bến, bao gồm cả bến cuối cùng.

## 5. Các lần gọi merge và số phép so sánh với ba bến

Sau khi sửa, hàm bắt đầu với `result = []` và lần lượt trộn từng bến.

**Lần 1:**

```python
merge([], ["05:30", "09:15", "22:00"])
```

Số phép so sánh: **0**, vì một bên rỗng; các phần tử được nối vào kết quả.

Kết quả:

```python
["05:30", "09:15", "22:00"]
```

**Lần 2:**

```python
merge(
    ["05:30", "09:15", "22:00"],
    ["06:00", "13:00"]
)
```

Các phép so sánh:

1. `05:30 <= 06:00` → đúng.
2. `09:15 <= 06:00` → sai.
3. `09:15 <= 13:00` → đúng.
4. `22:00 <= 13:00` → sai.

Số phép so sánh: **4**.

Kết quả:

```python
["05:30", "06:00", "09:15", "13:00", "22:00"]
```

**Lần 3:**

```python
merge(
    ["05:30", "06:00", "09:15", "13:00", "22:00"],
    ["07:00", "10:30", "23:00"]
)
```

Các phép so sánh:

1. `05:30 <= 07:00` → đúng.
2. `06:00 <= 07:00` → đúng.
3. `09:15 <= 07:00` → sai.
4. `09:15 <= 10:30` → đúng.
5. `13:00 <= 10:30` → sai.
6. `13:00 <= 23:00` → đúng.
7. `22:00 <= 23:00` → đúng.

Số phép so sánh: **7**. Sau đó phần tử `23:00` được nối đuôi, không phát sinh phép so sánh.

Tổng số phép so sánh của hai lần trộn có dữ liệu ở cả hai bên là `4 + 7 = 11`.

Kết quả cuối:

```python
["05:30", "06:00", "07:00", "09:15", "10:30", "13:00", "22:00", "23:00"]
```

## 6. Số phép so sánh nhiều nhất khi trộn lần lượt

Khi trộn hai list đã xếp có lần lượt `a` và `b` phần tử, số phép so sánh tối đa là:

```text
a + b - 1
```

Với `k` bến, mỗi bến có `m` chuyến:

- Lần trộn bến thứ 2: tối đa `2m - 1`.
- Lần trộn bến thứ 3: tối đa `3m - 1`.
- ...
- Lần trộn bến thứ k: tối đa `km - 1`.

Lần trộn đầu tiên với list rỗng tốn 0 phép so sánh. Tổng tối đa:

```text
(2m - 1) + (3m - 1) + ... + (km - 1)
= m * (2 + 3 + ... + k) - (k - 1)
= m * (k * (k + 1) / 2 - 1) - (k - 1)
```

Có thể viết gọn tương đương:

```text
(k - 1) * (m * (k + 2) / 2 - 1)
```

**Với k = 3, m = 50:**

```text
(100 - 1) + (150 - 1)
= 99 + 149
= 248 phép so sánh
```

**Với k = 30, m = 50:**

```text
50 * (2 + 3 + ... + 30) - 29
= 50 * 464 - 29
= 23.171 phép so sánh
```

## 7. Nếu nối tất cả list rồi gọi Merge Sort

Nếu nối toàn bộ `k` list, tổng cộng `n = k * m` phần tử, rồi dùng Merge Sort để sắp xếp, độ phức tạp là:

```text
O(n log n) = O(km log(km))
```

Cách này có thể tốt hơn khi các list đầu vào **chưa được sắp xếp**, vì trộn lần lượt bằng `merge()` yêu cầu mỗi list đầu vào đã được sắp xếp. Nếu tất cả list đã được sắp xếp như đề bài, trộn lần lượt tận dụng thứ tự có sẵn và không cần sắp xếp lại toàn bộ dữ liệu. Khi có rất nhiều list, có thể cân nhắc trộn theo cặp hoặc dùng heap để giảm chi phí so với trộn tuần tự.

## 8. Bốn bộ dữ liệu kiểm thử

| Trường hợp | Dữ liệu đầu vào | Kết quả mong đợi |
|---|---|---|
| Không bến | `[]` | `[]` |
| Một bến | `[['08:00', '20:00']]` | `['08:00', '20:00']` |
| Hai bến | `[['05:30', '09:15'], ['06:00', '13:00']]` | `['05:30', '06:00', '09:15', '13:00']` |
| Có bến rỗng ở giữa | `[['05:30', '09:15'], [], ['06:00', '13:00']]` | `['05:30', '06:00', '09:15', '13:00']` |

Đoạn code kiểm tra:

```python
tests = [
    [],
    [["08:00", "20:00"]],
    [["05:30", "09:15"], ["06:00", "13:00"]],
    [["05:30", "09:15"], [], ["06:00", "13:00"]]
]

for schedules in tests:
    print(merge_all(schedules))
```

Kết quả chạy:

```text
[]
['08:00', '20:00']
['05:30', '06:00', '09:15', '13:00']
['05:30', '06:00', '09:15', '13:00']
```

Cả bốn kết quả đều khớp với kết quả mong đợi.

## 9. Kết quả chạy chương trình

Chạy lệnh:

```bash
python lich_nhieu_ben.py
```

Kết quả:

```text
Ba bến: ['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00']
Một bến, sau khi bảng thêm chuyến: ['08:00', '20:00']
Ngày nghỉ lễ: []
```

## Kết luận

Code cũ có ba lỗi:

1. `range(1, len(schedules) - 1)` bỏ qua bến cuối cùng.
2. `result = schedules[0]` khiến kết quả và lịch gốc cùng tham chiếu một list trong trường hợp vòng lặp không chạy.
3. `schedules[0]` gây `IndexError` khi danh sách bến rỗng.

Cách sửa là khởi tạo `result = []` và duyệt trực tiếp tất cả lịch bằng `for schedule in schedules`, mỗi lần dùng `merge()` để tạo list mới. Cách này xử lý đúng ngày thường, ngày chỉ có một bến và ngày nghỉ lễ, đồng thời không làm thay đổi lịch gốc.
