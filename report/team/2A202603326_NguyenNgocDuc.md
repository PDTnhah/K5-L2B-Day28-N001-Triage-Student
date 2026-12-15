# Báo cáo cá nhân · Day 28

- MSSV: 2A202603326
- Họ và tên: Nguyễn Ngọc Đức
- Mã nhóm và vai trò: N001 · Trưởng sửa nhãn (P3), kiêm Điều phối

## Việc đã thực hiện

**T4 · Phân loại nguyên nhân gốc** ([`ket-qua/triage.json`](../../ket-qua/triage.json)). Tôi phụ trách 10 trong 40 episode của mẫu, từ #21 đến #30. Cả 10 có mã nguyên nhân và bằng chứng bằng số.

| Nguyên nhân | Số episode | Dấu hiệu chính |
| --- | --- | --- |
| LBL | 4/10 | Hai track nhãn hoán đổi ID, hướng nhãn lật gần 180°, hai track nhãn chồng lên một vật |
| SNS | 3/10 | Hộp có 0–7 điểm LiDAR do mất điểm theo vùng hoặc nghi bị che |
| MDL | 2/10 | Đủ điểm mà v2 vẫn bỏ sót; hộp dự đoán ở nơi không có điểm nào |
| PRC | 1/10 | Nhãn lệch một frame so với dữ liệu |

**T5 · Sửa nhãn** ([`ket-qua/fixes.csv`](../../ket-qua/fixes.csv)). Tệp của nhóm dùng đủ 30 thao tác: 12 `merge`, 11 `delete_label`, 4 `set_size`, 2 `set_class`, 1 `split`.


## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Một episode `fp` ban đầu trông như thiếu nhãn: hộp dự đoán có nhiều điểm LiDAR nhưng không có nhãn khớp cùng frame.

**Cách kiểm.** So vị trí mọi hộp nhãn với dự đoán cùng frame và dự đoán của frame kế tiếp, tính là khớp khi tâm cách nhau dưới 0,8 m.

| Đoạn | Số hộp nhãn | Khớp cùng frame | Khớp frame kế tiếp |
| --- | --- | --- | --- |
| 6 frame của episode | 43 | 1/43 | 43/43 |
| Frame ngay sau đó | 11 | 11/11 | 1/11 |

Mọi nhãn trong đoạn cùng lệch một frame rồi trở lại bình thường. Vì vậy nguyên nhân là quy trình (PRC), không phải thiếu nhãn (LBL).

**Điều đã học.** Loại lỗi không quyết định nguyên nhân. Trước khi kết luận một track sai nhãn, cần kiểm các track khác trong cùng khoảng frame. Nếu xóa những hộp 0 điểm trong đoạn lệch này, nhóm sẽ xóa nhầm nhãn của vật có thật.

**Điều chưa chắc.** Một episode `miss` được gán SNS tạm: hộp chỉ có 0–2 điểm ở khoảng cách khoảng 14 m. Khả năng còn lại là nhãn thừa (LBL). Ảnh camera cùng frame sẽ giúp phân biệt hai trường hợp.
