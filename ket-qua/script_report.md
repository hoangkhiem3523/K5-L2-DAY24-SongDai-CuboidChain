# Báo cáo Sprint Script QC · Day 24 · Nhóm SongDai (K5-L2)

## 1. Tổng quan bộ luật (`ket-qua/checks.py`)
Nhóm xây dựng **8 hàm `rule_*`** (vượt yêu cầu ≥ 6 luật), gồm 3 luật starter và 5 luật mới thiết kế dựa trên đặc trưng hình học LiDAR và lỗi thực tế vòng 1:

| Luật | Mã lỗi | Nguồn | Mô tả & Ngưỡng đo được |
| --- | :---: | --- | --- |
| `R_DAY` | `E2` | Starter | Đáy hộp (`z - h/2`) lệch mặt đất nội suy `ground_z` > **0,30 m**. |
| `R_SIZE` | `E3` | Starter | Kích thước `(l, w, h)` nằm ngoài dải ±15% theo từng lớp (`SIZES`). |
| `R_PTS` | `E6` | Starter | Hộp chứa **< 5 điểm LiDAR** (nghi hộp nhiễu hoặc che khuất nặng). |
| `R_EGO` | `E6` | **Mới (CR-01)** | Phát hiện hộp giả gắn nhầm xe ego quanh gốc tọa độ (`|x| < 1,5 m`, `|y| < 1,5 m`). |
| `R_OVERLAP` | `E6` | **Mới** | Hai cuboid hàng xóm chồng lấn **BEV-IoU ≥ 0,25** (Sutherland-Hodgman OBB). |
| `R_ASPECT` | `E3` | **Mới** | Tỷ lệ chiều dài/rộng bất thường (`l < w` ở xe, hoặc `max/min > 2,2` ở `Pedestrian`). |
| `R_CENTER_SHIFT` | `E7` | **Mới (CR-03)** | Tâm cụm điểm LiDAR dồn sát mép hộp (**> 72%** nửa cạnh, hiệu chỉnh từ 35% lên 72% theo đặc tính quét chữ L của LiDAR 1 góc nhìn). |
| `R_ROOF_GAP` | `E2` | **Mới (CR-03)** | Nóc hộp (`z + h/2`) cao hơn p95 độ cao điểm LiDAR trong hộp **> 0,45 m**. |

---

## 2. Kết quả đánh giá Vòng 1 (`scripts/script_eval.py --round 1`)

Chạy trên đầy đủ **10 snapshot trước sửa** (`r1_L1..L5_T.csv` và `r1_L1..L5_K1.csv`) đối chiếu với **88 dòng** trong `ket-qua/audit_log_r1.csv` (**85 dòng đối chiếu được**, **3 dòng `E5` ngoài mẫu** do vật thể bị bỏ sót chưa có `box_id` trong snapshot).

- **Tổng số cờ gắn ra:** `298`
- **Số cờ khớp audit:** `36`
- **Recall tổng:** `36 / 85 = 0.424` (**42,4%**)
- **Precision tối thiểu tổng:** `36 / 298 = 0.121` (**12,1%**) *(cận dưới — nhiều cờ `khop_audit=0` là hộp lệch đáy/lệch tâm thật nhưng K1/K2 chưa ghi vào audit)*

### 2.1. Theo mã lỗi
| Mã lỗi | Audit đối chiếu | Số cờ | Khớp | Recall (tử/mẫu) | Precision tối thiểu (tử/mẫu) | Giải thích |
| :---: | :---: | :---: | :---: | :---: | :---: | --- |
| `E1` | 15 | 0 | 0 | `0.000` (`0/15`) | `null` (`0/0`) | Không có cờ vì hướng đầu/đuôi xe cần đối chiếu đèn pha/hậu trên ảnh camera, LiDAR đơn khung không đủ căn cứ. |
| `E2` | 21 | 151 | 21 | **`1.000`** (`21/21`) | `0.139` (`21/151`) | Bắt trọn 100% lỗi đáy trong audit; nhiều cờ còn lại là hộp lệch 0,30–0,45 m chưa được ghi audit ở vòng 1. |
| `E3` | 2 | 25 | 2 | **`1.000`** (`2/2`) | `0.080` (`2/25`) | Bắt trọn 100% lỗi kích thước trong audit. |
| `E4` | 2 | 0 | 0 | `0.000` (`0/2`) | `null` (`0/0`) | Không có cờ vì phân loại ngữ nghĩa (`Cyclist` vs `Pedestrian`) cần xác nhận dáng người trên camera. |
| `E6` | 41 | 10 | 9 | `0.220` (`9/41`) | **`0.900`** (`9/10`) | Độ chính xác rất cao (90%); 32 ca `E6` còn lại là hộp giả trên cột/cây có ≥ 5 điểm LiDAR nên cần mắt người kiểm camera. |
| `E7` | 4 | 112 | 4 | **`1.000`** (`4/4`) | `0.036` (`4/112`) | Bắt trọn 100% lỗi lệch tâm trong audit. |

### 2.2. Theo từng luật
| Luật | Số cờ | Khớp | Precision tối thiểu (tử/mẫu) | Nhận xét |
| --- | :---: | :---: | :---: | --- |
| `R_EGO` *(mới)* | 6 | 6 | **`1.000`** (`6/6`) | Luật mới hiệu quả nhất: bắt chính xác 100% 6 hộp giả gắn nhầm xe ego trên 6/6 frame của `L3`. |
| `R_PTS` | 4 | 3 | **`0.750`** (`3/4`) | Độ chính xác cao; 1 cờ không khớp là xe bị che khuất thật. |
| `R_DAY` | 118 | 17 | `0.144` (`17/118`) | Bắt tốt lỗi lơ lửng/chìm đáy; dùng làm cổng QC chính ở vòng 2. |
| `R_ROOF_GAP` *(mới)* | 38 | 4 | `0.105` (`4/38`) | Bổ sung cho `R_DAY`, bắt được 4 ca hộp bị kéo cao hơn đỉnh cụm điểm. |
| `R_SIZE` | 25 | 2 | `0.080` (`2/25`) | Bắt đủ 2/2 lỗi `E3` trong audit. |
| `R_CENTER_SHIFT` *(mới)* | 112 | 4 | `0.036` (`4/112`) | Đã giảm mạnh cờ nhiễu sau khi nâng ngưỡng từ 35% lên 72% nửa cạnh; vẫn giữ để soi ca lệch tâm nặng. |
| `R_ASPECT` *(mới)* | 5 | 0 | `0.000` (`0/5`) | Cờ trên 5 hộp có `l < w` (chưa có dòng `E3` tương ứng trong audit vòng 1, đưa vào cổng QC vòng 2 để soát lại). |
| `R_OVERLAP` *(mới)* | 0 | 0 | `null` (`0/0`) | Không có cặp hộp chồng lấn BEV-IoU ≥ 0,25 trong tập snapshot vòng 1. |

---

## 3. Minh họa luật mới & Kế hoạch dùng làm cổng QC Vòng 2
- **Minh họa `R_EGO` (ca thật):** Trên `r1_L3_T.csv`, 6 hộp `Car` (`id` `2369, 2395, 2424, 2448, 2476, 2494` tại `s01f24..s04f29`) nằm ngay gốc tọa độ `|x| < 0,5 m, |y| < 1,4 m` đều bị `R_EGO` gắn cờ `E6` với độ chính xác **6/6 (100%)**.
- **Minh họa `R_CENTER_SHIFT` (hiệu chỉnh ngưỡng):** Ở phiên bản đầu (ngưỡng 35%), luật gắn 65/82 cờ trên `r1_L1_T.csv` do LiDAR 1 góc nhìn chỉ quét mặt chữ L gần xe ego. Sau khi nâng ngưỡng lên **72%**, số cờ trên `r1_L1_T.csv` giảm từ **65 xuống 12** (giảm 81,5% cờ nhiễu) mà vẫn giữ **Recall `E7` = 4/4 (100%)**.
- **Áp dụng cổng QC Vòng 2:** Trước khi chuyền `T → K1` và `K1 → K2`, mỗi thành viên chạy `python ket-qua/checks.py <snapshot> --data-vf Data-VF`, ưu tiên xử lý triệt để mọi cờ `R_EGO`, `R_PTS`, `R_DAY`, `R_SIZE`, `R_ASPECT` và ghi rõ lý do giữ lại (nếu là ca che khuất thật) vào `ket-qua/audit_log_r2.csv`.
