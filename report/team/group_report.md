# Báo cáo gửi đội mô hình — N001

## Kết luận

Đề xuất **Hold v2**. Recall gộp giảm **3,59 điểm phần trăm** và IDSW tăng **49 → 94**. Class 5 chiếm **210/245 (85,7%)** mức mất TP ròng, trong đó lát có ít nhất 30 điểm LiDAR giảm từ **213/222 xuống 57/222**.

| Chỉ số gộp 5 sequence | v1 | v2 | Chênh lệch |
| --- | ---: | ---: | ---: |
| Recall | 83,38% (5.683/6.816) | 79,78% (5.438/6.816) | −3,59 điểm % |
| Recall có trọng số | 83,52% (7.231/8.658) | 78,10% (6.762/8.658) | −5,42 điểm % |
| IDSW | 49 | 94 | +45 lần |

Trọng số class 1–5 lần lượt là **1, 1, 1, 2, 2** để ưu tiên nhóm đối tượng nhỏ có kích thước nhãn điển hình thấp hơn. Hai bản dùng cùng bộ trọng số và cách khớp BEV IoU ≥ 0,3. Tử số là tổng trọng số hộp nhãn khớp, mẫu số là tổng trọng số mọi hộp nhãn. Mức giảm có trọng số lớn hơn mức giảm thường **1,82 điểm %** theo số chưa làm tròn.

## Phát hiện và ưu tiên

| Ưu tiên | Nguyên nhân hoặc giả thuyết | Bằng chứng và hành động |
| --- | --- | --- |
| 1 | **MDL** ở class 5 | Recall **441/522 → 231/522**. Ở 10–20 m chỉ còn **22/118**, từ **108/118**. Đội mô hình kiểm các hộp cùng frame, so đầu ra class 5 trước và sau lọc, rồi đo lại. |
| 2 | **PRC** ở sequence 03 | Sau mốc đứt frame 21, cả hai bản chỉ khớp **4/75** ở frame 22–24. Đội dữ liệu kiểm timestamp, ego và độ khớp điểm khi dịch ±1 frame. |
| 3 | **LBL/SNS** ở các hộp rất ít điểm | Lát dưới 8 điểm có recall **73/888 → 71/888**. Đối chiếu cụm điểm và độ che khuất ở các frame liền kề trước khi sửa nhãn. |

Mẫu ưu tiên 40 episode v2 được gán **MDL 14/40, LBL 16/40, SNS 7/40, PRC 3/40**. Các tỷ lệ mô tả mẫu episode. Để quy mức giảm recall cho từng nguyên nhân, cần đối chiếu từng hộp/frame giữa v1 và v2 và tính đến cách ưu tiên loại lỗi khi lấy mẫu.

## Căn cứ sửa nhãn

T5 có **30 thao tác** theo thứ tự trong [fixes.csv](../../ket-qua/fixes.csv). Cả **59/59 hộp** thuộc 11 đoạn đề xuất xóa có 0 điểm trong hộp. Kiểm thêm khả năng che khuất, lệch frame hoặc tiếp nối track trước khi dùng kết quả. Chưa có kết quả chất lượng nhãn từ coach trong hồ sơ. Xem [điều kiện quyết định](../../ket-qua/decision.md).

<details>
<summary>Đối chiếu LiDAR theo số dòng T5</summary>

Các số đo dưới đây được kiểm sau khi lập bảng T5. Số điểm lấy từ hộp nhãn gốc. Khoảng cách tâm ở các dòng nối/tách đo trên tọa độ gốc từng frame. Đối chiếu quỹ đạo sau bù ego và hình dạng cụm điểm trước khi dùng các thao tác có căn cứ chưa rõ.

| Dòng | Số đo kiểm lại và cách đọc |
| ---: | --- |
| 1 | Qua ranh giới 1 frame, trung vị 16,5 điểm qua hai hộp và tâm nhảy 3,91 m. Kiểm có đổi vật tại điểm tách. |
| 2 | Trung vị 24 điểm qua hai hộp đầu nối, cách 2 frame và 4,54 m. Kiểm tính liên tục sau bù ego. |
| 3 | Trung vị 140,5 điểm qua hai hộp đầu nối, cách 2 frame và 2,51 m. Kiểm hướng và tính liên tục của hai cụm điểm. |
| 4 | Trung vị 26 điểm qua hai hộp đầu nối, cách 2 frame và 0,03 m. Độ gần tâm ủng hộ xem xét gộp. |
| 5 | Trung vị 72,5 điểm qua hai hộp đầu nối, cách 2 frame và 0,13 m. Độ gần tâm ủng hộ xem xét gộp. |
| 6 | Trung vị 358,5 điểm qua hai hộp đầu nối, cách 1 frame và 30,43 m. Kiểm lại việc gộp bằng quỹ đạo đã bù ego. |
| 7 | Trung vị 86 điểm qua 14 hộp. Kích thước đề xuất trùng trung vị kích thước gốc. Kiểm các frame ngoại lệ bằng BEV. |
| 8 | Trung vị 160,5 điểm qua 8 hộp. Kích thước đề xuất trùng trung vị kích thước gốc. Kiểm các frame ngoại lệ bằng BEV. |
| 9 | Trung vị 312 điểm qua 7 hộp. Kích thước đề xuất trùng trung vị kích thước gốc. Kiểm các frame ngoại lệ bằng BEV. |
| 10–13 | Lần lượt 8, 7, 6, 6 hộp đều 0 điểm. Qua 4 hộp kề các đoạn, trung vị 690 điểm. |
| 14–17 | Lần lượt 5, 5, 5, 2 hộp đều 0 điểm. Qua 3 hộp kề ở dòng 14, 15 và 17, trung vị 427 điểm. Dòng 16 cần kiểm vật ở các frame lân cận. |
| 18 | Trung vị 64 điểm qua hai hộp đầu nối, cách 2 frame và 16,44 m. Kiểm lại việc gộp bằng quỹ đạo đã bù ego. |
| 19 | Trung vị 80,5 điểm qua hai hộp đầu nối, cách 2 frame và 18,88 m. Kiểm lại việc gộp bằng quỹ đạo đã bù ego. |
| 20 | Trung vị 132 điểm qua hai hộp đầu nối, cách 2 frame và 1,03 m. Kiểm hai cụm điểm có thuộc cùng vật. |
| 21 | Trung vị 41,5 điểm qua hai hộp đầu nối, cách 2 frame và 2,83 m. Kiểm hai cụm điểm có thuộc cùng vật. |
| 22 | Trung vị 70 điểm qua hai hộp đầu nối, cách 3 frame và 3,39 m. Kiểm tiếp nối qua hai frame trống. |
| 23 | Trung vị 79,5 điểm qua hai hộp đầu nối, cách 2 frame và 1,92 m. Kiểm tiếp nối và khả năng che khuất. |
| 24 | Trung vị 15 điểm qua hai hộp đầu nối, cách 2 frame và 22,26 m. Kiểm lại việc gộp bằng quỹ đạo đã bù ego. |
| 25 | Track gốc lẫn class 1 và 3. Trung vị 21 điểm qua 5 hộp và kích thước trung vị 4,52 × 1,96 × 1,61 m. Kiểm hình dạng để xác nhận class 1. |
| 26 | Track gốc lẫn class 1 và 2. Trung vị 751 điểm qua 15 hộp và kích thước trung vị 4,70 × 2,23 × 2,28 m. Kiểm hình dạng để xác nhận class 1. |
| 27 | Trung vị 223 điểm qua 6 hộp. Kích thước đề xuất trùng trung vị kích thước gốc. Kiểm các frame ngoại lệ bằng BEV. |
| 28–30 | Mỗi đoạn có 5 hộp 0 điểm. Kiểm vùng che khuất và sự hiện diện của vật trước, sau từng đoạn. |

</details>
