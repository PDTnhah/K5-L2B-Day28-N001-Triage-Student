# Báo cáo cá nhân · Day 28

- MSSV: 2A202604065
- Họ và tên: Trần Trọng Thái
- Mã nhóm và vai trò: N001 · P2 Trưởng phân loại (dẫn chặng T4, 45–90′)

## Việc đã thực hiện

**T2–T3 · Tái lập số liệu (dùng chung với nhóm).** Chạy `python -m evalkit --metrics all` và `--metrics all --v1` để đối chiếu với thẻ báo cáo của đội mô hình. Kết quả khớp: v2 recall 79,8% (5438/6816), v1 83,4% (5683/6816), IDSW 94 so với 49. Kết quả ghi trong `ket-qua/metrics_repro.md` và `ket-qua/slices.md`.

**T4 · Phân loại 40 episode (phần việc chính).**

- Lấy mẫu cố định của mã nhóm: `python -m evalkit --sample N001` → `ket-qua/sample40.json` (40 episode, tổng số episode lỗi của v2 là 1009).
- Dựng bảng bằng chứng số cho cả 40 episode bằng script `ket-qua/build_evidence.py` (đọc `labels.csv`, `predictions.csv`, `predictions_v1.csv`, `support.csv` của gói dữ liệu, ghép với danh sách episode của v1 và v2). Kết quả ở `ket-qua/evidence_table.md`, mỗi dòng có số điểm LiDAR (trung vị, nhỏ nhất), khoảng cách, IoU, số episode cùng khung, cờ gần khoảng đứt, mức nhảy size/yaw của nhãn và việc v1 có lỗi cùng chỗ hay không.
- Viết script đo sâu từng episode khi một dòng bảng chưa đủ để chọn mã: `ket-qua/deep_dive.py` (phía nhãn: trace nhãn theo frame, hộp dự đoán gần nhất của v2 và v1, IoU BEV) và `ket-qua/deep_dive_fp.py` (phía dự đoán: trace một `pred_id`, so với nhãn gần nhất và với v1).
- Kết quả nộp: `ket-qua/triage.json` (đủ 40/40 mục, 40/40 có ít nhất một con số trong `evidence`, không trùng mục nào) và `ket-qua/sample40.json`.

**Phân bố nguyên nhân gốc trong 40 episode:** LBL 16 · MDL 14 · SNS 7 · PRC 3.

**Ví dụ một ca đã phân tích (để thấy cách ra mã, không phải suy từ loại lỗi):**

- `01-id-P20318-58` (id): ở frame 58 có hai hộp nhãn 1404 (class 2) và 1434 (class 1) với tâm cách nhau 0,07 m, BEV IoU giữa hai hộp nhãn là 0,93. Track 1434 nhảy 4,32 m ở frame 56 và số điểm LiDAR tăng từ 7 lên 158 đúng lúc đó. v1 cũng sinh episode id y hệt ở frame 56–58 → nhãn trùng track, chọn **LBL** chứ không phải MDL.
- `05-size-L1480-37` (size): nhãn dài 9,96 → 11,64 m trong 2 frame, trong khi dự đoán v2 dài 6,06 m (v1 dài 9,78 m, sát nhãn hơn). Điểm LiDAR trong hộp nhãn đếm lại được là 0 điểm, dù `support.csv` báo 114 → bằng chứng về điểm chưa nhất quán, nên giữ mã tạm và ghi phép đo tiếp theo.
- `01-miss-L1291-26` (miss): nhãn có tâm y = −26,06 → −12,13 → 2,33 → 17,39 → 32,56 qua 5 frame với cùng kích thước 4,54 × 1,80 × 1,54, tức nhảy khoảng 14–15 m mỗi frame trong khi hộp chỉ có 0–1 điểm. Nhãn nhảy bất thường như vậy nên nghiêng **LBL** (nhãn dư/sai) hơn là vật thật bị bỏ sót.

## Kiểm chứng và điều đã học

**Một kết quả đã kiểm:** số recall của v2 là 79,8% = 5438/6816, tái lập được đúng bằng `python -m evalkit --metrics all` trên gói dữ liệu của lớp, và cùng mẫu số 6816 với v1 (83,4% = 5683/6816) nên chênh lệch 3,6 điểm phần trăm là do tử số giảm 245 khớp, không phải do mẫu số đổi.

**Cách kiểm:** chạy lệnh cho cả hai phiên bản rồi so từng sequence, không chỉ so số gộp; kiểm thêm mẫu số của từng sequence để chắc dữ liệu đánh giá là cùng một bộ nhãn (1662, 1079, 1155, 1422, 1498).

**Một điều đã học:** loại lỗi không quyết định nguyên nhân gốc. Trong 15 episode loại `id`, cùng một hình thức "đổi ID" nhưng mã ra khác nhau hoàn toàn: khi nhãn có hai track chồng nhau hoặc nhãn nhảy thì là LBL; khi chỉ v2 lỗi còn v1 khớp đúng chỗ thì là MDL. Vậy nên thứ tự kiểm tra đúng là: có điểm LiDAR không → nhãn có ổn định giữa các frame không → có sát khoảng đứt và nhiều track cùng lỗi không → v1 có lỗi cùng chỗ không, và mỗi bước phải có số đo đi kèm chứ không dựa vào cảm giác.
