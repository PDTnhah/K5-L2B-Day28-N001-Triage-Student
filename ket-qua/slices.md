# Cắt lát — Nhóm N001

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71,2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

Cách tính: gộp 5 sequence, cộng tử số và mẫu số rồi mới chia. Khớp theo giao thức công bố (BEV IoU ≥ 0,3, tham lam, không xét class). Mẫu số của mỗi lát là cùng một tập hộp nhãn cho v1 và v2. Toàn bộ: v1 83,4% (5683/6816), v2 79,8% (5438/6816), giảm 3,6 điểm %.

## Bốn lát bắt buộc

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | Khoảng cách BEV từ tâm hộp nhãn tới xe ego, `hypot(x, y) < 10` | 92,3% (492/533) | 91,2% (486/533) | Giảm 1,1 điểm %, ít hơn mức giảm chung. Vật rất gần vẫn được phát hiện tốt |
| Class 5 | `cls == 5` của hộp nhãn. Kích thước trung vị 0,8 × 0,8 × 1,7 m, nhiều khả năng là người đi bộ | 84,5% (441/522) | 44,3% (231/522) | **Giảm 40,2 điểm %**, chiếm 210/245 (86%) số TP mất. Lát này làm thay đổi kết luận (xem bên dưới) |
| < 8 điểm LiDAR trong hộp | `n_points < 8`, dòng `src=label` của `support.csv`, ghép theo frame và track ID | 8,2% (73/888) | 8,0% (71/888) | Thấp ở cả hai bản, gần như không đổi. Có 649 hộp **0 điểm**: 7,1% (46/649) → 6,9% (45/649) |
| Gần khoảng đứt dữ liệu | Frame nằm trong ±2 frame quanh một khoảng đứt (`ego.T[k] = None`) | 88,5% (1127/1274) | 84,8% (1080/1274) | Giảm 3,7 điểm %, bằng lát xa khoảng đứt (3,6). Tính trung bình ±2 frame thì khoảng đứt không giải thích được mức giảm, nhưng xem riêng seq_03 ở phần thời gian |

## Các lát bổ sung

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 10–20 m | 10 ≤ `hypot(x, y)` < 20 | 89,2% (1044/1171) | 80,8% (946/1171) | Giảm 8,4 điểm %, nhiều nhất trong các dải khoảng cách. Gần như toàn bộ do class 5 |
| ↳ 10–20 m, trừ class 5 | như trên, `cls != 5` | 88,9% (936/1053) | 87,7% (924/1053) | Chỉ giảm 1,2 điểm % |
| ↳ 10–20 m, chỉ class 5 | như trên, `cls == 5` | 91,5% (108/118) | 18,6% (22/118) | Giảm 72,9 điểm %. Người đi bộ ở gần, v1 bắt được, v2 bỏ sót |
| Khoảng cách 20–40 m | 20 ≤ `hypot(x, y)` < 40 | 84,0% (2234/2660) | 79,0% (2101/2660) | Giảm 5,0 điểm % |
| Khoảng cách ≥ 40 m | `hypot(x, y)` ≥ 40 | 78,0% (1913/2452) | 77,7% (1905/2452) | Thấp ở cả hai bản, gần như không đổi. Do khoảng cách, không do v2 |
| Class 1 | Kích thước trung vị 4,4 × 1,8 × 1,6 m (xe con) | 82,8% (3808/4597) | 82,4% (3787/4597) | Giảm 0,5 điểm % |
| Class 2 | 6,0 × 2,4 × 2,4 m (xe tải nhỏ) | 91,0% (202/222) | 91,0% (202/222) | Không đổi |
| Class 3 | 12,0 × 2,9 × 3,2 m (xe buýt, xe tải lớn) | 80,6% (125/155) | 80,6% (125/155) | Không đổi. Khớp với câu "ổn định ở xe lớn" của đội mô hình |
| Class 4 | 2,3 × 0,8 × 1,4 m (xe hai bánh) | 83,9% (1107/1320) | 82,8% (1093/1320) | Giảm 1,1 điểm % |
| Mọi class trừ class 5 | `cls != 5` | 83,3% (5242/6294) | 82,7% (5207/6294) | **Chỉ giảm 0,6 điểm %** |
| Class 5 và ≥ 30 điểm LiDAR | `cls == 5` và `n_points ≥ 30` | 95,9% (213/222) | 25,7% (57/222) | Đủ điểm, v1 bắt gần hết, v2 mất 156 hộp. Không giải thích được bằng cảm biến, nghiêng về **MDL** |
| 8–29 điểm LiDAR | 8 ≤ `n_points` < 30 | 92,8% (1637/1764) | 89,3% (1576/1764) | Giảm 3,5 điểm % |
| ≥ 30 điểm LiDAR | `n_points ≥ 30` | 95,4% (3973/4164) | 91,0% (3791/4164) | Giảm 4,4 điểm % dù đủ điểm, nên phần giảm không do cảm biến |
| Đầu sequence | frame 0–19 (1/3 đầu) | 88,0% (2427/2758) | 83,8% (2310/2758) | Giảm 4,2 điểm % |
| Giữa sequence | frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | Giảm 4,0 điểm % |
| Cuối sequence | frame 40–59 (1/3 cuối) | 76,9% (1448/1884) | 74,6% (1406/1884) | Thấp nhất ở cả hai bản, do các cụm lỗi ở frame 40–59 (xem phần thời gian) |
| Xa khoảng đứt | ngoài ±2 frame quanh mọi khoảng đứt | 82,2% (4556/5542) | 78,6% (4358/5542) | Giảm 3,6 điểm %, bằng lát gần khoảng đứt |

### Class 5 theo sequence

| Sequence | Recall v1 (a/b) | Recall v2 (a/b) |
| --- | --- | --- |
| sequence_01 | 87,4% (132/151) | 39,1% (59/151) |
| sequence_02 | 88,9% (96/108) | 41,7% (45/108) |
| sequence_03 | 74,5% (70/94) | 36,2% (34/94) |
| sequence_04 | 80,8% (59/73) | 38,4% (28/73) |
| sequence_05 | 87,5% (84/96) | 67,7% (65/96) |

Class 5 giảm ở cả 5 sequence. Vậy đây không phải lỗi riêng của một sequence hay một đoạn dữ liệu.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**, giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức 40,2 điểm %. Đây là lát làm thay đổi kết luận:

- Class 5 mất 210 trong tổng 245 TP mất (86%), tương đương 3,1 trong 3,6 điểm % recall gộp. Bỏ class 5 ra thì recall chỉ giảm 0,6 điểm % (83,3% → 82,7%, 6294 hộp nhãn).
- Lát 10–20 m (giảm 8,4 điểm %) và lát ≥ 30 điểm (giảm 4,4 điểm %) giảm mạnh **vì chứa class 5**: bỏ class 5 ra, lát 10–20 m chỉ giảm 1,2 điểm %.
- Class 5 ≥ 30 điểm LiDAR giảm từ 95,9% (213/222) xuống 25,7% (57/222). Vật đủ điểm, v1 bắt được, cùng bộ nhãn, mà v2 bỏ sót, nên hướng nghi ngờ là **MDL** (v2 bỏ sót theo class).
- Câu "v2 giảm nhẹ recall nhưng ổn định hơn ở xe lớn" đúng với class 2 và class 3 (không đổi), nhưng con số gộp 79,8% che đi việc recall người đi bộ (nếu class 5 là người đi bộ) giảm gần một nửa. Đây là ví dụ cho thấy không nên tin vào một chỉ số gộp duy nhất.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR**: 8,2% (73/888) → 8,0% (71/888). Trong đó 649 hộp có **0 điểm** (recall 7,1% → 6,9%). Hộp nhãn không có điểm nào mà cả hai bản đều không thấy, nên nghi ngờ **LBL** (nhãn thừa, nhãn lệch vị trí) hoặc **PRC** (nhãn lệch frame so với dữ liệu), chưa phải lỗi mô hình. Hộp 0 điểm dồn vào seq_03 (211) và seq_04 (232), so với 1 hộp ở seq_02.
- **≥ 40 m**: 78,0% → 77,7%. Thấp do khoảng cách, gần như không đổi giữa hai bản, nghi ngờ **SNS**.
- **Cuối sequence**: 76,9% → 74,6%, do các cụm lỗi dưới đây.

Phép đo phân biệt cho hộp 0 điểm: xem các hộp đó có điểm LiDAR ở frame lân cận không, hoặc có điểm ở vị trí lệch một frame không. Nếu có, nghiêng về PRC hoặc LBL. Nếu vùng đó mất điểm hẳn, nghiêng về SNS.

## Phân tích theo thời gian

Số hộp nhãn bị miss theo đoạn 10 frame, v1 → v2:

| Sequence | 0–9 | 10–19 | 20–29 | 30–39 | 40–49 | 50–59 | Khoảng đứt ở frame |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 24 → 39 | 17 → 25 | 19 → 47 | 16 → 19 | 87 → 102 | 68 → 80 | không có |
| sequence_02 | 29 → 39 | 22 → 45 | 15 → 25 | 9 → 13 | 11 → 20 | 6 → 6 | 28, 49, 52 |
| sequence_03 | 10 → 15 | 22 → 44 | **103 → 112** | 21 → 27 | **102 → 102** | 28 → 30 | 5, 21 |
| sequence_04 | 23 → 45 | **117 → 117** | **121 → 133** | 23 → 25 | 14 → 14 | 14 → 17 | 4, 7 |
| sequence_05 | 34 → 39 | 33 → 40 | 23 → 35 | 16 → 16 | **92 → 92** | 14 → 15 | 3, 20, 26, 29, 36 |

Có hai kiểu lỗi theo thời gian:

1. **Cụm lỗi có sẵn từ v1, nhiều track cùng lỗi trong cùng các frame.** Số miss ở v1 và v2 gần bằng nhau, nên không do v2:
   - **seq_03, frame 22–25, ngay sau khoảng đứt ở frame 21.** Frame 22–24: chỉ 4/75 hộp nhãn được khớp (5,3%) ở **cả v1 lẫn v2**, so với 48/53 ở frame 21. Frame 22–25 có 59/85 hộp nhãn 0 điểm LiDAR. Nhãn sau khoảng đứt không còn nằm trên điểm LiDAR, nghi ngờ **PRC** (nhãn lệch frame so với dữ liệu sau khoảng đứt). Phép đo phân biệt: dịch nhãn đi ±1 frame rồi đếm lại số điểm trong hộp.
   - **seq_04, frame 18–24**: 152/333 hộp bị miss, 138 hộp 0 điểm, và mất hẳn ở frame 25 (1/32 miss). Không nằm sát khoảng đứt (frame 4 và 7). Giả thuyết: một đoạn nhãn lệch so với dữ liệu (**PRC** hoặc **LBL**), hoặc vùng mất điểm (**SNS**). Phép đo phân biệt: số điểm LiDAR quanh hộp, và vị trí hộp so với điểm ở frame 17 và 25.
   - **seq_05, frame 42–47**: 79/189 miss ở cả hai bản, 76 hộp 0 điểm. Khoảng đứt gần nhất là frame 36. Giả thuyết và phép đo như seq_04.
   - **seq_01, frame 43–54**: 10–16 miss mỗi frame, 4–7 hộp 0 điểm mỗi frame. Sequence này không có khoảng đứt nên không phải PRC do khoảng đứt; cần xem theo track ở T4.
2. **Lỗi mới của v2 rải đều qua thời gian.** Số miss tăng ở hầu hết các đoạn của cả 5 sequence (ví dụ seq_01 frame 20–29: 19 → 47; seq_02 frame 10–19: 22 → 45). Kiểu này khớp với v2 bỏ sót theo class (class 5), không khớp với một sự cố dữ liệu ở một thời điểm.

Gợi ý cho T4: episode trong các cụm frame trên xét **PRC / LBL / SNS** trước. Episode class 5, hộp đủ điểm, v1 bắt được mà v2 bỏ sót thì xét **MDL**. Gán theo số đo của từng episode, không gán hàng loạt.

Lệnh tái tạo: chạy script cắt lát của nhóm từ gốc repo (`load_seq`, `match_all` của evalkit, lọc hộp nhãn theo từng điều kiện ở cột định nghĩa).
