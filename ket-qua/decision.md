# Quyết định nghiệm thu lô nhãn QC 5 · Day 24 · Nhóm SongDai

- **Bản nhãn nghiệm thu (v1 đã khóa):** 5 snapshot cuối sau K2 vòng 2 (`r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv`, `r2_L5_K2.csv`) — tổng **380 cuboid trong bán kính 50 m** trên 30 frame (`6` frame × `5` phần việc).
- **Guideline áp dụng:** `ket-qua/guideline_v1.md` (đã duyệt `CR-01`..`CR-04`).
- **Quyết định lô:** **RELEASE** *(Chấp nhận bàn giao lô v1 — chờ xác nhận ký cuối cùng của nhóm trên CVAT local)*

## 1. Kết quả lấy mẫu QC 5 (`ket-qua/qc5.csv` & `ket-qua/qc5-frames.csv`)

| Hạng mục kiểm | Yêu cầu tối thiểu | Kết quả nhóm SongDai | Đánh giá |
| --- | --- | --- | :---: |
| Cỡ mẫu cuboid trong 50 m | ≥ 60 hộp duy nhất (≥ 10 hộp/phần việc) | **65 hộp** (`13` hộp × `5` phần việc `L1`–`L5`) | Đạt |
| Độ phủ lớp hiếm (`Truck` / `Bus`) | ≥ 1 `Truck` hoặc `Bus` nếu có | Đưa đủ toàn bộ `Truck` và `Bus` trong 50 m vào mẫu (`17` hộp) | Đạt |
| Số lỗi nặng / ngược đầu (`E1 > 90°`) trong mẫu | `0` ca | **`0` ca** | Đạt |
| Quét frame tìm vật bị bỏ sót (`E5` nặng) | Quét riêng và ghi `qc5-frames.csv` | Quét **10 frame** (`2` frame/phần việc) → **`0` ca `E5` nặng** | Đạt |
| Ca mơ hồ chờ phân xử (`ambiguous_pending`) | `0` ca chưa chốt | **`0` ca** | Đạt |

## 2. Căn cứ ra quyết định **RELEASE**
1. Toàn bộ **35 snapshot** (`r0`, `r1`, `r2`) đủ 2 vòng kiểm chéo `T → K1 → K2` với lịch đổi cặp `K1 ↔ K2` hợp lệ.
2. Tổng lỗi phát hiện trong nhật ký giảm mạnh **−71,6%** từ vòng 1 (`88` dòng) xuống vòng 2 (`25` dòng); các lỗi `E6` hộp ego và hộp nhiễu `< 5` điểm giảm về **`0`**.
3. Mẫu kiểm độc lập **65 cuboid** và **10 frame quét `E5`** trên bản v1 đều đạt, không có ca `E5` nặng và không có ca ngược đầu `> 90°`.
