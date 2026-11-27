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
| `best_config.json` | 24 | 2 | 0 | 9,2 |

Kết quả đo cấu hình gốc với `ref_A.json`:

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| `s02f17` | 7 | 0 | 0 | 2,1 |
| `s03f50` | 11 | 1 | 0 | 4,3 |
| `s05f16` | 6 | 1 | 0 | 2,8 |

- Trong 15 cấu hình đã thử, cấu hình gốc (`score_thr=0.1`, `min_points=0`) có chi phí thấp nhất trên cả tập A.
- Leave-one-out chọn cùng cấu hình trong cả ba lượt. Chi phí trên frame giữ lại lần lượt là 2,1 (`s02f17`), 4,3 (`s03f50`) và 2,8 (`s05f16`). Hai frame đầu đạt mức thấp nhất có thể trong lưới đã thử. Frame `s05f16` cao hơn mức thấp nhất 2,2 là 0,6.

## 3. Trước/sau (bước 8)

![BEV trước và sau khi chọn cấu hình trên s05f16](../../d14_2A202603278/compare/s05f16.jpg)

- `pp_compare.py` đo chi phí 9,2 cho cả hai cấu hình, tương ứng mức thay đổi 0%.
- Dự đoán ở mục 1 đúng hay sai: [Tự đối chiếu bằng số hộp xóa, thêm và sửa]

## 4. Tập B

Đo với `best_config.json` và `ref_B.json` sau khi rà đủ 12 frame trên CVAT.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 68 | 3 | 0 | 23,4 |

- Hộp dự đoán thừa chiếm phần lớn chi phí: 68 lượt xóa đóng góp 20,4 điểm, còn 3 lượt thêm đóng góp 3,0 điểm.
- Ba frame có chi phí khác 0 là `s01f06` (8,3), `s01f29` (9,4) và `s01f57` (5,7). Chín frame còn lại có chi phí 0 theo công thức của lab.

## 5. Giới hạn

- Tập A chỉ có 3 frame để chọn cấu hình. Kết quả có thể thay đổi trên các frame khác.
- Mô hình PointPillars huấn luyện trên KITTI không dự đoán riêng lớp Truck và Bus. Hai lớp này cần được rà thủ công trên CVAT.
- Chi phí sửa được tính bằng tổng có trọng số của ba thao tác xóa, thêm và sửa. Chỉ số này không đo thời gian thao tác thực tế.
