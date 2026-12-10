# Guideline v1 · Day 24 · Nhóm SongDai (K5-L2)

**Phạm vi áp dụng:** Mọi cuboid 3D trong bán kính **50 m** quanh ego-vehicle trên dữ liệu LiDAR + Camera VF (5 lớp: `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`). Áp dụng cho **vòng 2 (T6)** có cổng QC tự động `ket-qua/checks.py`.

## 1. Quy tắc gán nhãn đo được (Rule ID)

| Rule ID | Mã lỗi | Tiêu chuẩn đo được | Cách kiểm trên CVAT & Cổng QC |
| --- | :---: | --- | --- |
| **R1-YAW** *(cập nhật CR-04)* | `E1` | Mũi tên hướng đầu cuboid lệch **≤ 30°**; **0 ca ngược đầu (> 90°)**. Không giữ nguyên hướng yaw của pre-label khi chưa đối chiếu camera. | **Bắt buộc soi đèn pha/đèn hậu + chiều làn đường trên camera cho 100% hộp `Car`/`Truck`/`Bus`** ở cả lượt `T` và `K1` (vì `checks.py` không bắt được `E1`); xoay chấm xanh ở Top view. |
| **R2-GND** *(cập nhật CR-03)* | `E2` | Đáy hộp (`z - h/2`) chạm hàng điểm mặt đường, sai số **≤ 0,20 m**; nóc hộp không cao hơn p95 điểm LiDAR quá **0,45 m**. | Hạ/nâng cả hộp ở góc nhìn Side; **bắt buộc xử lý mọi cờ `R_DAY` và `R_ROOF_GAP`** trước khi chuyền. |
| **R3-SIZE** | `E3` | Kích thước `(l, w, h)` ôm sát cụm điểm, sai số **≤ 15%** theo lớp; xe (`Car`/`Truck`/`Bus`/`Cyclist`) bắt buộc `l >= w`. | Nới/thu chấm đỏ ở Front/Side/Top; kiểm cờ `R_SIZE` và `R_ASPECT`. |
| **R4-CLS** *(cập nhật CR-02)* | `E4` | Gán đúng 1 trong 5 lớp. `Cyclist` khi đang lái/ngồi trên xe 2 bánh (`l >= 1,6 m`); đối tượng có **`l < 1,10 m`** và dáng đứng trên camera bắt buộc chuyển sang `Pedestrian`. | Đối chiếu ảnh camera kết hợp kích thước `l` trước khi chốt lớp. |
| **R5-MISS** | `E5` | Không bỏ sót vật thể thật trong bán kính 50 m có cụm điểm LiDAR rõ ràng và nhận diện được trên camera. | Quét toàn cảnh BEV (Top) kết hợp camera từ gần ra xa. |
| **R6-FP** *(cập nhật CR-01)* | `E6` | Xóa mọi hộp giả (cột, bụi cây, nhiễu < 5 điểm) và **bắt buộc xóa hộp giả gắn nhầm xe ego quanh gốc tọa độ (`|x| < 1,5 m`, `|y| < 1,5 m`)**, không dịch vào tâm để giữ. | Kiểm cờ `R_PTS`, `R_EGO`, `R_OVERLAP` và xác nhận trên ảnh camera. |
| **R7-IOU** *(cập nhật CR-03)* | `E7` | Tâm hộp khớp cụm điểm chính để **BEV-IoU ≥ 0,70**; không để cụm điểm dồn sát mép quá **72%** nửa cạnh (`R_CENTER_SHIFT`, đã hiệu chỉnh theo LiDAR hình chữ L). | Căn tâm ở Top/Front sau khi chỉnh kích thước; mở BEV kiểm các cờ `R_CENTER_SHIFT`. |

## 2. Cổng QC vòng 2
- Trước khi chuyền (`T → K1` và `K1 → K2`), chạy `python ket-qua/checks.py <snapshot> --data-vf Data-VF` **kết hợp rà tay 100% hướng đầu xe (`E1`) trên camera**.
- Ghi tổng số cờ, số cờ đã sửa và lý do giữ lại (nếu là ca che khuất thật) vào `ket-qua/audit_log_r2.csv`.

## 3. Changelog (v0 → v1)
| Mã đề xuất | Rule ID | Thay đổi đã duyệt | Căn cứ từ vòng 1 |
| --- | --- | --- | --- |
| **CR-01** | `R6-FP` | Bổ sung quy tắc xóa bắt buộc hộp giả xe ego tại gốc tọa độ và luật `rule_ego` trong `checks.py`. | 6/6 frame `L3` có hộp giả xe ego (`audit_log_r1.csv`). |
| **CR-02** | `R4-CLS` | Bổ sung ngưỡng `l < 1,10 m` + camera để tách `Pedestrian` khỏi `Cyclist`. | 2 ca `E4` ở `L4` (`box 120556`, `box 120623`). |
| **CR-03** | `R2-GND`, `R7-IOU` | Bắt buộc cổng `R_DAY` / `R_ROOF_GAP` trước khi chuyền; hiệu chỉnh `R_CENTER_SHIFT` lên 72% nửa cạnh. | 9/15 lỗi ở `L4` là `E2`; 21/21 lỗi `E2` vòng 1 được `checks.py` bắt (151 cờ). |
| **CR-04** | `R1-YAW` | Bắt buộc checklist soi hướng đầu 100% hộp xe trên ảnh camera ở lượt `T` và `K1` (không tin mặc định pre-label). | 15 ca `E1` vòng 1 trên `L1` (5 ca) & `L2` (10 ca), gồm 14 ca `Car` ngược đầu ~180° lọt tới `K2`. |
