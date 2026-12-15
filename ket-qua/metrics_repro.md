# Tái lập số liệu — Nhóm N001

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

Lệnh kiểm độ nhạy theo giao thức (xem mục cuối):

```
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683 / 6816 | Khớp. Cùng giao thức: IoU BEV ≥ 0,3, cộng TP và GT của 5 sequence rồi mới chia |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438 / 6816 | Khớp. v2 mất 245 TP so với v1 (−3,6 điểm %) trên cùng 6816 hộp nhãn |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683 / 5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438 / 5673 | Khớp. v2 ra ít hơn v1 196 hộp dự đoán |
| IDSW | v1 | 49 | 49 | 0 | 49 lần (18+0+12+10+9) | Khớp. Đếm mọi lần pred ID đổi so với lần khớp gần nhất trên cùng track nhãn, kể cả sau quãng mất khớp |
| IDSW | v2 | 94 | 94 | 0 | 94 lần (25+11+22+20+16) | Khớp, cùng cách đếm. Chỉ đếm đổi ID ở frame liền kề thì còn 51 (xem mục cuối) |
| Frag | v1 | 207 | 207 | 0 | 207 lần (57+26+33+50+41) | Khớp. Trên mỗi track nhãn: số đoạn frame liên tiếp được khớp − 1, cộng 5 sequence |
| Frag | v2 | 225 | 225 | 0 | 225 lần (62+32+34+54+43) | Khớp, cùng cách đếm |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |

### Phần TP mất từ v1 sang v2 theo sequence

| Sequence | TP v1 → v2 | TP mất | Phần trong 245 TP mất | Recall v1 → v2 |
| --- | --- | --- | --- | --- |
| sequence_01 | 1431 → 1350 | 81 | 33% (81/245) | −4,9 điểm % |
| sequence_02 | 987 → 931 | 56 | 23% (56/245) | −5,2 điểm % |
| sequence_03 | 869 → 825 | 44 | 18% (44/245) | −3,8 điểm % |
| sequence_04 | 1110 → 1071 | 39 | 16% (39/245) | −2,8 điểm % |
| sequence_05 | 1286 → 1261 | 25 | 10% (25/245) | −1,6 điểm % |

Nhận xét:

- Recall giảm ở cả 5 sequence. sequence_01 và sequence_02 chiếm 56% số TP mất (137/245).
- sequence_03 có precision thấp ở **cả hai bản** (86,4% và 85,1%, so với khoảng 98% ở các sequence khác). Vì lỗi có từ v1, nguyên nhân nhiều khả năng nằm ở nhãn hoặc dữ liệu của sequence này, không phải do v2. Cần kiểm ở T3–T4 (hộp nhãn thiếu, lệch frame).
- sequence_02 ở v1 có precision 100% và 0 IDSW, sang v2 có 10 FP và 11 IDSW. Đây là nơi thay đổi giữa hai bản dễ thấy nhất.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định của evalkit, đúng như đội mô hình công bố).
- Cách khớp: tham lam, xét cặp IoU cao nhất trước, mỗi hộp nhãn khớp tối đa một hộp dự đoán.
- Có xét class không: không. Hộp dự đoán khác class vẫn được tính TP.
- Cách gộp sequence: cộng tử số (TP) và mẫu số (GT, Pred) của 5 sequence rồi mới chia. Không lấy trung bình recall của từng sequence.
- Nếu có số không khớp công bố: phép thử nào (đổi `--iou`, `--consecutive-idsw`, …) giải thích được chênh lệch?
  - Không có số nào lệch. Cả 8 số gộp khớp đến 0,1 điểm %. Nhóm thử thêm hai giao thức khác để biết số công bố nhạy với lựa chọn nào:

| Giao thức | Recall v1 | Recall v2 | Mức giảm | Precision v1 / v2 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- | --- | --- |
| Công bố (IoU 0,3) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% / 95,9% | 49 → 94 | 207 → 225 |
| `--iou 0.5` | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 điểm % | 95,4% / 94,5% | 48 → 92 | 221 → 233 |
| `--consecutive-idsw` | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% / 95,9% | 27 → 51 | 207 → 225 |

  - Tăng IoU lên 0,5 làm cả hai bản mất khoảng 1,2 điểm % recall, nhưng mức giảm v1 → v2 gần như giữ nguyên (−3,5 so với −3,6). Vậy mức suy giảm recall **không do ngưỡng IoU tạo ra**.
  - IDSW phụ thuộc mạnh vào cách đếm. Nếu chỉ đếm đổi ID ở frame liền kề, IDSW còn 27 → 51. Khoảng 45% số IDSW công bố (22/49 ở v1, 43/94 ở v2) là đổi ID sau một quãng mất khớp, nên một phần trùng với Frag. Dù đếm cách nào, v2 vẫn có số IDSW gần gấp đôi v1 (×1,9).
