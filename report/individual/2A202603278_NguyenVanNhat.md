# Báo cáo Day 14 — Nguyễn Văn Nhất — 2A202603278

- Mã học viên dùng với `--student`: `2A202603278`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tôi dự đoán tăng `score_thr` sẽ giảm chi phí sửa nhiều nhất.
- Cấu hình gốc có 24 hộp cần xóa và 2 hộp cần thêm. Riêng frame `s03f50` có 11 hộp cần xóa và 1 hộp cần thêm. Nếu các hộp thừa quan sát trên ảnh BEV chủ yếu có điểm tin cậy thấp, tăng `score_thr` có thể giảm số hộp phải xóa. Ngưỡng cao hơn cũng có thể lọc mất vật thể thật có điểm thấp, làm tăng số hộp phải thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 24 | 2 | 0 | 9,2 |
| `best_config.json` | | | | |

Kết quả đo cấu hình gốc với `ref_A.json`:

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| `s02f17` | 7 | 0 | 0 | 2,1 |
| `s03f50` | 11 | 1 | 0 | 4,3 |
| `s05f16` | 6 | 1 | 0 | 2,8 |

- Tham số đã đổi trong `best_config.json`: [Điền sau sweep]
- Kết quả leave-one-out: [Điền sau sweep]
- Độ ổn định trên từng frame và lý do chọn cấu hình: [Điền sau sweep]

## 3. Trước/sau (bước 8)

- Ảnh BEV so sánh: [Chèn một ảnh từ `../../d14_2A202603278/compare/` sau khi chạy `pp_compare.py`]
- Phần trăm thay đổi chi phí sửa trên tập A: [Điền theo kết quả `pp_compare.py`]
- Dự đoán ở mục 1 đúng hay sai: [Tự đối chiếu bằng số hộp xóa, thêm và sửa]

## 4. Tập B

Đo với `best_config.json` và `ref_B.json` sau khi rà đủ 12 frame trên CVAT.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại hộp tốn công sửa nhất ở tập B: [Điền sau khi rà tập B]

## 5. Giới hạn

- Tập A chỉ có 3 frame để chọn cấu hình. Kết quả có thể thay đổi trên các frame khác.
- Mô hình PointPillars huấn luyện trên KITTI không dự đoán riêng lớp Truck và Bus. Hai lớp này cần được rà thủ công trên CVAT.
- Chi phí sửa được tính bằng tổng có trọng số của ba thao tác xóa, thêm và sửa. Chỉ số này không đo thời gian thao tác thực tế.
