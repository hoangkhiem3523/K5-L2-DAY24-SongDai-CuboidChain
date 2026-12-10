# Báo cáo điểm yếu & Mục tiêu cải thiện Vòng 1 → Vòng 2 (`member_report_v0.md`)

- **Nhóm:** SongDai · **Lớp:** K5-L2 · **5 thành viên:** `A` (Lead), `B`, `C`, `D`, `E`
- **Cơ sở đo lường:** Tổng hợp từ `ket-qua/audit_report_r1.json` (88 dòng `audit_log_r1.csv`), `ket-qua/script_eval_r1.json` và đối chiếu snapshot vòng 1 (`r1_L1..L5_T/K1/K2.csv`).
- **Đơn vị thống nhất cho cả 2 vòng:** **Số lỗi trên 10 hộp** (`số lỗi / tổng hộp × 10`), giữ nguyên định nghĩa và công thức khi đo lại ở `member_report_v1.md` (áp dụng tính 7 điểm cải thiện theo `RUBRIC.md`).

---

## 1. Phân tích điểm yếu có số liệu (Vòng 1) & Mục tiêu Vòng 2

| Thành viên | Vai vòng 1 → vòng 2 | Điểm yếu đo được ở Vòng 1 (số liệu thật) | Chỉ số chốt đo (đơn vị: lỗi / 10 hộp) | Số vòng 1 | Mục tiêu vòng 2 | Hành động cụ thể ở Vòng 2 |
| :---: | --- | --- | --- | :---: | :---: | --- |
| **A (Lead)** | `T`: L1 (82 hộp)<br>V2 `K1`: L4, `K2`: L5 | Bỏ sót **3 vật thể (`E5`)** ở `L1` (`audit_report_r1.json`); `r1_L1_T` còn 16 cờ `R_DAY` (`E2`). | Lỗi tác giả `E5` trên `L1` (lỗi / 10 hộp) | **0,37** (`3 / 82`) | **0,00** (`0 / 10 hộp`) | Quét toàn cảnh BEV từ gần ra xa kết hợp đối chiếu ảnh camera từng góc trước khi lưu; chạy cổng `checks.py` hạ đáy mọi cờ `R_DAY`. |
| **B** | `T`: L2 (98 hộp), `K1`: L1 (80 hộp)<br>V2 `K1`: L5, `K2`: L1 | `T` ở `L2` có **3 lỗi `E6`**; vai `K1` ở `L1` còn tồn **7 lỗi sau K1** (`3 E1`, `3 E5`, `1 E6`). | Lỗi còn tồn sau `K1` (lỗi / 10 hộp trên phần việc `K1`) | **0,88** (`7 / 80`) | **0,25** (`≤ 2 / 80`) | Dùng checklist `guideline_v1.md` kiểm đèn pha/hậu camera cho mọi xe (chặn `E1`) và chạy `checks.py` trước khi xuất snapshot `K1`. |
| **C** | `T`: L3 (92 hộp), `K1`: L2 (71 hộp)<br>V2 `K1`: L1, `K2`: L2 | `T` ở `L3` có **2 lỗi `E6`** (dịch hộp ego thay vì xóa); vai `K1` ở `L2` còn tồn **10 lỗi sau K1** (`9 E1`, `1 E6`). | Lỗi còn tồn sau `K1` (lỗi / 10 hộp trên phần việc `K1`) | **1,41** (`10 / 71`) | **0,30** (`≤ 2 / 70`) | Kiểm hướng đầu mọi cuboid theo ảnh camera (xử lý dứt điểm `E1`); chạy cổng `R_EGO` xóa 100% hộp giả xe ego ở `L3`. |
| **D** | `T`: L4 (82 hộp), `K1`: L3 (86 hộp)<br>V2 `K1`: L2, `K2`: L3 | `T` ở `L4` có **13 lỗi tác giả** (`9 E2`, `2 E3`, `2 E4`); vai `K1` ở `L3` còn tồn 1 lỗi `E6`. | Lỗi tác giả trên `L4` (lỗi / 10 hộp) | **1,59** (`13 / 82`) | **0,40** (`≤ 3 / 80`) | Áp dụng `CR-02` (`l < 1,10 m` + camera tách `Pedestrian`/`Cyclist`) và chạy cổng `R_DAY` + `R_SIZE` sửa sạch lỗi đáy/kích thước trước khi chuyền. |
| **E** | `T`: L5 (71 hộp), `K1`: L4 (80 hộp)<br>V2 `K1`: L3, `K2`: L4 | Vai `K1` ở `L4` sau khi chuyền sang `K2` vẫn còn **5 thay đổi** (`2` sửa, `3` xóa khi đối chiếu `r1_L4_K1` → `r1_L4_K2`). | Số hộp phải sửa/xóa sau `K1` (ca / 10 hộp trên phần việc `K1`) | **0,63** (`5 / 80`) | **0,20** (`≤ 1,5 / 80`) | Chạy `checks.py` làm cổng QC trước khi chốt `K1` cho `L3`, rà kỹ `R_PTS`/`R_EGO` để xóa hộp thừa và ghi đầy đủ vào `audit_log_r2.csv`. |

---

## 2. Lưu ý khi đo lại ở Vòng 2 (`member_report_v1.md`)
- Vòng 2 đổi chỗ `K1 ↔ K2` theo `ket-qua/schedule_r2.csv` (mỗi người kiểm một tác giả mới ở vai `K1`), giữ nguyên số frame (`6` frame/phần việc) và đơn vị **lỗi / 10 hộp** để so sánh công bằng.
- Công thức tính tỷ lệ đạt mục tiêu từng người: `(số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1)`, giới hạn trong `[0, 1]`. Điểm cải thiện nhóm = `7 × trung bình 5 thành viên`.
