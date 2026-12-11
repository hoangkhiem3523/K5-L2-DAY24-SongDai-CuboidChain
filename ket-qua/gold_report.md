# Báo cáo đối chiếu Gold · Day 24 · Nhóm SongDai (K5-L2)

- **Bộ snapshot v1 khóa để đối chiếu Gold:** `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv`, `r2_L5_K2.csv` (30 frame, **380 cuboid** trong bán kính 50 m).
- **Quy định bảo mật:** Không lưu file Gold gốc trong repo Public; báo cáo này chỉ ghi nhận số liệu tổng hợp khi Coach công bố bảng so Gold.

## 1. Phân bố bản nhãn v1 bàn giao đối chiếu Gold

| Phần việc | Frames (6 mã) | Tổng hộp (≤ 50 m) | `Car` | `Cyclist` | `Pedestrian` | `Bus` | `Truck` |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `L1` | `s01f10..s04f01` | 84 | 67 | 5 | 7 | 2 | 3 |
| `L2` | `s01f12..s04f10` | 72 | 56 | 6 | 6 | 3 | 1 |
| `L3` | `s01f24..s04f29` | 76 | 54 | 17 | 2 | 3 | 0 |
| `L4` | `s01f42..s04f40` | 77 | 55 | 18 | 3 | 0 | 1 |
| `L5` | `s01f53..s04f55` | 71 | 59 | 7 | 1 | 3 | 1 |
| **Tổng** | **30 frame** | **380** | **291** | **53** | **19** | **11** | **6** |

## 2. Bảng ghi nhận kết quả đối chiếu Gold từ Coach

| Chỉ số đối chiếu Gold | Ngưỡng đạt tối đa (Rubric 23đ) | Số liệu Coach công bố | Ghi chú |
| --- | --- | :---: | --- |
| F1 trung bình có trọng số theo lớp (BEV-IoU ≥ 0,50) | F1 ≥ 0,85 (15 điểm) | *(Chờ Coach chiếu bảng Gold)* | Cập nhật ngay sau buổi mở Gold |
| Số ca ngược đầu (`yaw > 90°`) | 0 ca (4 điểm) | *(Chờ Coach chiếu bảng Gold)* | Đã rà soát theo `CR-04` ở vòng 2 |
| Sai số đáy trung bình & sai số kích thước trung bình | ≤ 0,20 m & ≤ 15% (4 điểm) | *(Chờ Coach chiếu bảng Gold)* | Đã qua cổng `R_DAY`, `R_SIZE`, `R_ROOF_GAP` |

## 3. Nhận xét dự kiến & bài học rút ra
- Dây chuyền 2 vòng có cổng `checks.py` đã giảm tổng lỗi audit từ `88` xuống `25` (`−71,6%`), triệt tiêu 100% hộp giả xe ego (`R_EGO`: `6 → 0`) và hộp `< 5` điểm (`R_PTS`: `4 → 0`).
- Điểm cần theo dõi sát nhất khi mở Gold là nhóm `Pedestrian` (`19` hộp) và `Cyclist` (`53` hộp) ở khoảng cách 30–50 m do mật độ điểm LiDAR thưa.
