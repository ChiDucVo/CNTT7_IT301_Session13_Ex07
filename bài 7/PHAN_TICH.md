# Bài 7: Lỗi gom chuyến theo quận trên bảng điều phối Xanh SM

## 1. Chạy tay mã hiện tại

Ban đầu `groups = {"Ba Đình": [], "Cầu Giấy": [], "Hai Bà Trưng": []}`. Ba khóa cùng tham chiếu một list. Bảng dưới ghi đầy đủ giá trị của từng khóa sau mỗi chuyến; dấu — nghĩa là khóa chưa tồn tại. Các số 101, 102,... viết tắt cho CX101, CX102,...

| Sau chuyến | Ba Đình | Cầu Giấy | Hai Bà Trưng | Khác | Số đối tượng list trong groups |
|---|---|---|---|---|---:|
| CX101 | [101] | [101] | [101] | — | 1 |
| CX102 | [101, 102] | [101, 102] | [101, 102] | — | 1 |
| CX103 | [101, 102, 103] | [101, 102, 103] | [101, 102, 103] | — | 1 |
| CX104 | [101, 102, 103] | [101, 102, 103] | [101, 102, 103] | [104] | 2 |
| CX105 | [101, 102, 103, 105] | [101, 102, 103, 105] | [101, 102, 103, 105] | [104] | 2 |
| CX106 | [101, 102, 103, 105, 106] | [101, 102, 103, 105, 106] | [101, 102, 103, 105, 106] | [104] | 2 |
| CX107 | [101, 102, 103, 105, 106] | [101, 102, 103, 105, 106] | [101, 102, 103, 105, 106] | [107] | 2 |

Kiểm chứng trên mã cũ, sau khi gom đủ bảy chuyến:

```python
for district, codes in groups.items():
    print(district, id(codes))
print(len({id(codes) for codes in groups.values()}))
```

Kết quả một lần chạy thực tế:

```text
Ba Đình 140659104157312
Cầu Giấy 140659104157312
Hai Bà Trưng 140659104157312
Khác 140659102414656
2
```

Các giá trị id cụ thể thay đổi giữa những lần chạy. Ba quận có cùng id; Khác có id riêng. Cuối cùng có hai đối tượng list được tham chiếu bởi groups. List cũ của Khác chứa CX104 đã bị thay thế bằng list chứa CX107.

## 2. Nguyên nhân dùng chung list

`dict.fromkeys(districts, [])` chỉ tạo một list rỗng rồi gán tham chiếu đến list đó cho mọi khóa. List là đối tượng có thể thay đổi, nên append qua bất kỳ khóa nào cũng làm các khóa còn lại nhìn thấy nội dung mới.

Sửa bằng dict comprehension, tạo một list mới ở mỗi lượt:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi ghi đè nhóm Khác

Dòng `groups["Khác"] = [code]` tạo list mới mỗi khi gặp chuyến ngoài danh sách, làm mất các chuyến đã gom trước đó.

Cách 1:

```python
groups.setdefault("Khác", []).append(code)
```

Cách 2:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách đều có độ phức tạp trung bình/amortized O(1) mỗi chuyến: tra cứu dict trung bình O(1) và append list amortized O(1). Cách setdefault ngắn gọn hơn, dù biểu thức [] vẫn được tạo khi gọi ngay cả nếu khóa đã tồn tại.

## 4. Lỗi xác định quận đông nhất

`max(groups, key=len)` duyệt khóa và so sánh độ dài chuỗi tên quận, không phải số chuyến. Độ dài Ba Đình là 7, Cầu Giấy là 8, Hai Bà Trưng là 12 và Khác là 4. Vì vậy mã cũ chọn Hai Bà Trưng.

Viết lại bằng vòng lặp:

```python
def busiest(groups):
    best = None
    best_count = -1
    for district, codes in groups.items():
        if len(codes) > best_count:
            best = district
            best_count = len(codes)
    return best
```

Khởi tạo -1 để chọn được quận đầu tiên ngay cả khi mọi quận có 0 chuyến. Dict rỗng trả None. Trong tệp chương trình, dùng max với key=lambda district: len(groups[district]); max cũng giữ phần tử đầu tiên khi bằng nhau.

## 5. Trường hợp bằng nhau

Với `>`, quận đã chọn không bị thay thế khi quận tiếp theo có cùng số chuyến. Với `>=`, quận xuất hiện sau cùng trong số các quận đồng hạng lớn nhất sẽ được chọn. Ví dụ Tây Hồ và Hoàn Kiếm đều có một chuyến, Tây Hồ đứng trước: `>` chọn Tây Hồ, `>=` chọn Hoàn Kiếm.

Quy tắc rõ ràng giúp kết quả nhất quán, kiểm thử được và tránh điều xe khác nhau khi dữ liệu không thay đổi.

## 6. Độ phức tạp

Với n chuyến và k quận theo dõi, khởi tạo dict mất O(k), duyệt n chuyến mất O(n) trung bình/amortized. Tổng thời gian là O(n + k), bộ nhớ cho kết quả là O(n + k). Kiểm tra `district in groups` trung bình O(1) nhờ bảng băm, còn `district in districts` trên list có thể phải duyệt k phần tử, O(k), khiến tổng thời gian lên O(k + nk) trong trường hợp xấu của phương án dùng list. Tra cứu dict cũng có thể suy giảm nếu xảy ra nhiều va chạm băm; O(1) không phải bảo đảm tuyệt đối. Hàm busiest duyệt tối đa k + 1 khóa, thời gian O(k + 1), bộ nhớ phụ O(1).

## 7. Năm bộ dữ liệu thử

| Trường hợp | trips | districts | groups mong đợi | busiest |
|---|---|---|---|---|
| Không có chuyến | `[]` | `["A", "B"]` | `{"A": [], "B": []}` | `"A"` |
| Mọi chuyến ngoài danh sách | `[("C1", "X"), ("C2", "Y")]` | `["A"]` | `{"A": [], "Khác": ["C1", "C2"]}` | `"Khác"` |
| Danh sách quận rỗng | `[("C1", "X"), ("C2", "Y")]` | `[]` | `{"Khác": ["C1", "C2"]}` | `"Khác"` |
| Hai quận bằng số chuyến | `[("C1", "B"), ("C2", "A")]` | `["A", "B"]` | `{"A": ["C2"], "B": ["C1"]}` | `"A"` |
| Tên dài nhất nhưng ít chuyến nhất | `[("C1", "Ba Đình"), ("C2", "Ba Đình")]` | `["Hai Bà Trưng", "Ba Đình"]` | `{"Hai Bà Trưng": [], "Ba Đình": ["C1", "C2"]}` | `"Ba Đình"` |

Kiểm tra thêm: nếu trips và districts cùng rỗng, groups là {} và busiest trả None. Sau khi sửa, các list của các quận có id khác nhau.

## 8. Thứ tự khóa

Dict trong Python 3.7 trở lên giữ thứ tự chèn khóa. Dict comprehension chèn các quận theo đúng thứ tự districts trước khi duyệt trips. Khóa Khác (khóa dành riêng, không nằm trong danh sách quận theo dõi) chỉ được tạo khi gặp chuyến ngoài danh sách đầu tiên, nên luôn đứng cuối. Những lần append sau đó không thay đổi thứ tự khóa. Không cần sắp xếp.

Với kịch bản đề bài, thứ tự là Ba Đình, Cầu Giấy, Hai Bà Trưng, Khác.

## Kết quả chạy chương trình

```text
Ba Đình -> ['CX101', 'CX103', 'CX106']
Cầu Giấy -> ['CX102', 'CX105']
Hai Bà Trưng -> []
Khác -> ['CX104', 'CX107']
Đông nhất: Ba Đình
```

Kết quả pytest:

```text
..... [100%]
5 passed in 0.12s
```
