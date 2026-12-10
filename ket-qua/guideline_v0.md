# Guideline v0 · Day 24 · Nhóm SongDai (K5-L2)

**Phạm vi áp dụng:** Mọi cuboid 3D trong bán kính **50 m** quanh ego-vehicle trên dữ liệu LiDAR + Camera VF (5 lớp: `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`).

## 1. Quy tắc gán nhãn đo được (Rule ID)

| Rule ID | Mã lỗi | Tiêu chuẩn đo được | Cách kiểm trên CVAT |
| --- | :---: | --- | --- |
| **R1-YAW** | `E1` | Mũi tên hướng đầu cuboid lệch **≤ 30°** so với hướng chuyển động/đầu xe thực tế; **0 ca ngược đầu (> 90°)**. | Kiểm đèn pha/đèn hậu và kính lái trên ảnh camera; xoay chấm xanh ở góc nhìn Top. |
| **R2-GND** | `E2` | Đáy hộp (`z - h/2`) chạm hàng điểm mặt đường, sai số đáy **≤ 0,20 m** (cảnh báo tự động khi lệch > 0,30 m). | Hạ cả hộp ở góc nhìn Side (kéo trong lòng hộp, không kéo riêng cạnh đáy). |
| **R3-SIZE** | `E3` | Kích thước `(l, w, h)` ôm sát cụm điểm vật thể, sai số tương đối **≤ 15%** và nằm trong dải hợp lệ theo lớp (`Car`: l 3,8–5,3 m, w 1,7–2,1 m, h 1,4–2,1 m; `Pedestrian`: l/w 0,3–0,9 m, h 0,9–1,95 m; `Cyclist`: l 1,6–3,5 m, w 0,5–1,5 m, h 1,4–2,0 m). | Nới/thu chấm đỏ ở Front/Side/Top và kiểm cả hai mép đối diện. |
| **R4-CLS** | `E4` | Gán đúng 1 trong 5 lớp. Người đi cạnh/dắt xe đạp phân biệt bằng tư thế và vị trí chân trên xe (`Cyclist` khi đang lái/ngồi trên xe 2 bánh; `Pedestrian` khi đi bộ độc lập). | Đối chiếu ảnh camera trước khi chốt lớp. |
| **R5-MISS** | `E5` | Không bỏ sót vật thể thật trong bán kính 50 m có cụm điểm LiDAR rõ ràng và nhận diện được trên camera. | Quét toàn cảnh BEV (Top) kết hợp camera từ gần ra xa. |
| **R6-FP** | `E6` | Xóa hộp giả (cột, bụi cây, tường, phản xạ nhiễu). Hộp có **< 5 điểm LiDAR** bắt buộc kiểm tra camera trước khi giữ lại (nếu bị che khuất thật thì đánh dấu `occluded`). | Kiểm tra số điểm trong hộp và xác nhận trên ảnh camera. |
| **R7-IOU** | `E7` | Tâm hộp khớp cụm điểm chính của vật thể để **BEV-IoU ≥ 0,70**; không để 2 hộp chồng lấn vô lý lên cùng một vật thể. | Căn tâm ở Top/Front sau khi chỉnh kích thước. |

## 2. Quy trình chuyền & ghi nhận ca mơ hồ
- Dùng cuboid **Shape** trên CVAT local tại máy tác giả `T`; chuyền `T → K1 → K2` và xuất snapshot ngay sau khi lưu.
- Mọi lỗi phát hiện phải ghi vào `audit_log_r1.csv` kèm: `ma_loi`, mức độ, bằng chứng quan sát (camera/LiDAR) và `nguon_loi`.
- Ca mơ hồ (che khuất nặng, ranh giới 50 m, lớp tranh cãi): ghi bằng chứng vào audit, đánh dấu chờ phân xử và tổng hợp vào `cr_form.csv` cuối vòng 1.
