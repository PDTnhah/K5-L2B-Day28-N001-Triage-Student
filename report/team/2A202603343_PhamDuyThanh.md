# Báo cáo cá nhân · Day 28

- MSSV: 2A202603343
- Họ và tên: Phạm Duy Thanh
- Mã nhóm: N001
- Vai trò: P1 · Trưởng đánh giá (dẫn T2–T3, phút 10–45)

## Việc đã thực hiện

**T2 · Tái lập số liệu** → [ket-qua/metrics_repro.md](../../ket-qua/metrics_repro.md)

- Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`, ghi Recall, Precision, IDSW, Frag cho v1 và v2, ở mức gộp 5 sequence và theo từng sequence. Mỗi số đều ghi kèm tử số / mẫu số hoặc cách đếm.
- Ghi lại giao thức đã kiểm: BEV IoU ≥ 0,3, khớp tham lam, không xét class, cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Tách 245 TP bị mất từ v1 sang v2 theo từng sequence. sequence_01 và sequence_02 chiếm 56% (137/245).
- Chạy thêm 4 lệnh kiểm độ nhạy (`--iou 0.5`, `--consecutive-idsw` cho cả hai bản) để biết số công bố phụ thuộc vào lựa chọn giao thức nào.

**T3 · Cắt lát** → [ket-qua/slices.md](../../ket-qua/slices.md)

- Làm đủ 4 lát bắt buộc (0–10 m, class 5, < 8 điểm LiDAR, gần khoảng đứt dữ liệu) và 17 lát bổ sung theo khoảng cách, class, số điểm LiDAR và vị trí frame. Mọi ô đều ghi a/b, dùng cùng tập hộp nhãn cho v1 và v2.
- Chỉ ra lát suy giảm mạnh nhất là class 5 (84,5% → 44,3%) và các lát thấp ở cả hai bản (< 8 điểm, ≥ 40 m, cuối sequence), là nơi nhiều khả năng không do mô hình.
- Phân tích số miss theo đoạn 10 frame, tìm ra 4 cụm lỗi có sẵn từ v1 (seq_03 frame 22–25, seq_04 frame 18–24, seq_05 frame 42–47, seq_01 frame 43–54). Phần này ghi gợi ý cho T4: trong các cụm này xét PRC / LBL / SNS trước, còn class 5 đủ điểm mà v2 bỏ sót thì xét MDL.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Cả 8 số gộp do nhóm đo đều khớp số đội mô hình công bố: recall v1 83,4% (5683/6816), recall v2 79,8% (5438/6816), precision 96,8% / 95,9%, IDSW 49 → 94, Frag 207 → 225.

**Cách kiểm.**

- Cộng lại TP, số hộp nhãn và số hộp dự đoán của 5 sequence để ra đúng số gộp.
- Đổi ngưỡng sang IoU 0,5: recall của cả hai bản giảm khoảng 1,2 điểm %, nhưng mức giảm v1 → v2 gần như giữ nguyên (−3,5 so với −3,6 điểm %). Vậy mức suy giảm không do ngưỡng IoU tạo ra.
- Đếm IDSW chỉ ở frame liền kề thì còn 27 → 51. Khoảng 45% số IDSW công bố là đổi ID sau một quãng mất khớp. Dù đếm cách nào, v2 vẫn có IDSW gần gấp đôi v1.

**Điều đã học.** Số gộp đúng vẫn có thể che mất vấn đề. Recall gộp chỉ giảm 3,6 điểm %, nhưng riêng class 5 giảm 40,2 điểm % và chiếm 86% số TP mất (210/245). Bỏ class 5 ra thì recall chỉ giảm 0,6 điểm % (5242/6294 → 5207/6294). Lát class 5 có ≥ 30 điểm LiDAR giảm từ 95,9% (213/222) xuống 25,7% (57/222): vật đủ điểm, cùng bộ nhãn, v1 bắt được mà v2 bỏ sót. Vì vậy không thể đổ cho cảm biến. Từ đó tôi rút ra hai việc: luôn cắt lát trước khi kết luận, và ghi tử số / mẫu số ở mọi ô để người khác kiểm lại được.
