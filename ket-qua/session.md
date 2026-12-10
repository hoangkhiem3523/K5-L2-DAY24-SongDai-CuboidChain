# Session · Day 24 · Nhóm SongDai

- **Mã nhóm:** SongDai
- **Lớp:** K5-L2
- **Ngày thực hành:** 2026-12-10
- **Số thành viên:** 5 (`A` [Lead], `B`, `C`, `D`, `E`)
- **SEED:** `24` (lấy mẫu tái lập 10 frame mỗi sequence từ `sequence_01`, `sequence_03`, `sequence_04` trong `Data-VF`, chia đều mỗi phần việc 2 frame/sequence = 6 frame)
- **SHA256 danh sách frame (30 frame):** `f0da6753a131578e856750353f06b0b918426aef113fbfd2de21227ef1019593`

## Môi trường thực hành
- Repo Public: `https://github.com/hoangkhiem3523/K5-L2-DAY24-SongDai-CuboidChain`
- Python: `3.11.9` (`LAB\.venv`)
- CVAT local: `http://localhost:8080` (`2.82.1`, `cvat-sdk 2.82.0`)
- Thư mục `Data-VF`: lưu ngoài git (bị bỏ qua bởi `.gitignore`)

## Phân công phần việc & danh sách frame
| Phần việc | Frames (6 mã `sSSfII`) | Tác giả (T) | Vòng 1 (K1 → K2) | Vòng 2 (K1 → K2) |
| --- | --- | :---: | :---: | :---: |
| `L1` | `s01f10 s01f11 s03f05 s03f09 s04f00 s04f01` | A | B → C | C → B |
| `L2` | `s01f12 s01f13 s03f18 s03f43 s04f07 s04f10` | B | C → D | D → C |
| `L3` | `s01f24 s01f37 s03f45 s03f46 s04f28 s04f29` | C | D → E | E → D |
| `L4` | `s01f42 s01f45 s03f48 s03f49 s04f33 s04f40` | D | E → A | A → E |
| `L5` | `s01f53 s01f57 s03f51 s03f57 s04f46 s04f55` | E | A → B | B → A |
