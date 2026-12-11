# Báo cáo cải thiện Vòng 1 → Vòng 2 (`member_report_v1.md`)

- **Nhóm:** SongDai · **Lớp:** K5-L2 · **5 thành viên:** `A` (Lead), `B`, `C`, `D`, `E`
- **Nguồn số liệu:** `ket-qua/audit_report_r1.json`, `ket-qua/audit_report_r2.json`, `ket-qua/script_eval_r1.json`, `ket-qua/script_eval_r2.json` và toàn bộ 35 snapshot `r0`, `r1`, `r2`.
- **Thay đổi vai giữa 2 vòng:** Giữ nguyên tác giả `T` và 6 frame mỗi phần việc, **đảo `K1 ↔ K2`** theo `schedule_r2.csv`; áp dụng cổng QC `ket-qua/checks.py` (8 luật) và `guideline_v1.md` (CR-01..CR-04).

---

## 1. Tổng hợp cải thiện toàn nhóm (Vòng 1 → Vòng 2)

| Chỉ số toàn nhóm | Vòng 1 | Vòng 2 | Chênh lệch |
| --- | :---: | :---: | :---: |
| Tổng dòng lỗi trong audit (`audit_log`) | `88` | **`25`** | **−71,6%** |
| Tổng cờ `checks.py` trên 10 snapshot trước sửa | `298` | **`196`** | **−34,2%** |
| Cờ `R_EGO` (hộp giả xe ego) | `6` | **`0`** | **−100%** |
| Cờ `R_PTS` (hộp nhiễu < 5 điểm) | `4` | **`0`** | **−100%** |
| Cờ `R_DAY` (lệch đáy > 0,30 m) | `118` | **`80`** | **−32,2%** |
| Recall `checks.py` trên audit đối chiếu được | `0.424` (`36/85`) | **`0.462`** (`6/13`) | **+3,8 điểm %** |

---

## 2. Kết quả đạt mục tiêu cải thiện từng thành viên (Rubric 7 điểm)

Giữ nguyên **định nghĩa, đơn vị (lỗi / 10 hộp)** và công thức tính tỷ lệ đạt mục tiêu đã chốt trong `member_report_v0.md`:
`Tỷ lệ = clip((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`

| Thành viên | Chỉ số đo (đơn vị: lỗi / 10 hộp) | Số vòng 1 | Mục tiêu vòng 2 | Số vòng 2 | Tỷ lệ đạt | Giải thích |
| :---: | --- | :---: | :---: | :---: | :---: | --- |
| **A (Lead)** | Lỗi tác giả `E5` trên `L1` | `0,37` (`3/82`) | `0,00` | `1,01` (`8/79`) | **`0,00`** | Bản `r2_L1_T` xuất sớm trước khi quét kỹ người đi bộ/xe xa, nên `C` (`K1` mới) bắt thêm 8 ca `E5` và đã sửa sạch vào `r2_L1_K1`/`K2`. |
| **B** | Lỗi còn tồn sau `K1` (V1: L1; V2: L5) | `0,88` (`7/80`) | `0,25` | **`0,00`** (`0/72`) | **`1,00`** | Đạt 100% mục tiêu: đổi sang kiểm `K1` cho `L5` có cổng `checks.py`, 0 lỗi tồn sau `K1`. |
| **C** | Lỗi còn tồn sau `K1` (V1: L2; V2: L1) | `1,41` (`10/71`) | `0,30` | **`0,00`** (`0/84`) | **`1,00`** | Đạt 100% mục tiêu: kiểm kỹ hướng đầu theo `CR-04` và quét sót vật trên `L1`, 0 lỗi tồn sau `K1`. |
| **D** | Lỗi tác giả trên `L4` | `1,59` (`13/82`) | `0,40` | **`0,00`** (`0/78`) | **`1,00`** | Đạt 100% mục tiêu: áp dụng `CR-02` và cổng `R_DAY`/`R_SIZE`, giảm từ 13 lỗi xuống 0 lỗi tác giả. |
| **E** | Số hộp phải sửa/xóa sau `K1` (V1: L4; V2: L3) | `0,63` (`5/80`) | `0,20` | **`0,13`** (`1/76`) | **`1,00`** | Đạt 100% mục tiêu: trên `L3` sau `K1` chỉ còn đúng 1 ca chỉnh nhẹ `E1` (25,4°) ở `K2`. |

- **Trung bình tỷ lệ đạt mục tiêu cả nhóm:** `(0,00 + 1,00 + 1,00 + 1,00 + 1,00) / 5 = 0,80` (**80%**).
- **Điểm cải thiện quy đổi theo Rubric:** `7 × 0,80 = 5,60 / 7,00 điểm`.
