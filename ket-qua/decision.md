# Quyết định phát hành — N001

| Đối tượng | Quyết định | Căn cứ | Điều kiện hoặc việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Hold** | Recall 5.683/6.816 → 5.438/6.816. Recall có trọng số 7.231/8.658 → 6.762/8.658. IDSW 49 → 94. Class 5 giảm từ 441/522 xuống 231/522. | Đội mô hình rà lát class 5, ưu tiên 10–20 m và các hộp có ≥30 điểm. Đo lại trên cùng tập GT và giao thức. Đề xuất chỉ xem xét Release khi recall class 5 và recall có trọng số đạt ít nhất mức v1, IDSW không vượt 49 trên bộ đánh giá chung, và bất thường dữ liệu đã được xem xét. |
| Dữ liệu và nhãn sequence 03, đoạn quanh khoảng đứt frame 21 | **Hold** | Cả hai bản khớp 4/75 hộp ở frame 22–24. Trong frame 22–25 có 59/85 hộp chứa 0 điểm. | Đội dữ liệu kiểm timestamp, ego và số điểm trong hộp ở độ dịch −1, 0, +1 frame. Nếu xác nhận lệch đồng bộ, chuyển **Rework** đoạn bị ảnh hưởng và tái đo cả hai bản sau khi sửa. |
| Bản sửa nhãn T5 | **Hold** | Đã có 30 thao tác và 59/59 hộp đề xuất xóa có 0 điểm. Các dòng gộp 6, 18, 19 và 24 có khoảng cách tâm thô 16,44–30,43 m ở đầu nối. | P3 và coach đối chiếu quỹ đạo đã bù ego, hình dạng cụm điểm và khả năng che khuất. Chờ số chấm chất lượng nhãn trước khi xác nhận mức cải thiện. |

Các điều kiện phát hành trên là đề xuất của nhóm cho phạm vi bài lab. Nguồn số liệu gồm [tái lập](metrics_repro.md), [cắt lát](slices.md) và [báo cáo nhóm](../report/team/group_report.md).
