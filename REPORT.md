# Báo cáo Day 18

Mã số: 2A202603171
Link fork GitHub: https://github.com/minhquandl13/K5-L2-Lab-Day18-DangMinhQuan-2A202603171-DomainGapAugmentation.git
Nơi train và thiết bị: Máy cá nhân, CPU Intel Core i5-11400H, Python 3.12, YOLO26n, imgsz 480.

## 1. Dữ liệu và rà nhãn

Sau khi rà bằng mắt, tập `test_real` có 109 `car` và 32 `person`; so với nhãn gán sẵn có 141 hộp giữ nguyên, 0 chỉnh, 0 thêm, 2 xóa. Tập `real_train` có 139 `car` và 11 `person`; có 149 hộp giữ nguyên, 0 chỉnh, 1 thêm, 28 xóa. Hai hộp `car` ở `r019.jpg` và `r030.jpg` nằm ở dải dưới cùng gần mui xe/tablo nên được xóa vì không phải xe phía trước. Ở tập train, nhiều hộp giả dọc dải đáy ảnh cũng được xóa; các xe nhỏ còn nhìn rõ ở `r046.jpg` và `r057.jpg` được giữ hoặc bổ sung. Trường hợp khó quyết định là xe trắng bị che một phần ở `r028.jpg`: thân xe và bánh xe còn lộ nên giữ là `car`, thay vì xóa vì bị cắt ở mép ảnh.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 47.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.3 | 60.8 | 35.9 | 80.4 |
| synth_only | 52.1 | 50.8 | 53.5 | 100.0 |

Mô hình `synth_only` đạt 100.0 AP50 trên ảnh synthetic nhưng chỉ 52.1 AP50 trên ảnh thật, cho thấy khoảng cách phân phối lớn. Ở `r028.jpg`, xe trắng lớn bên phải trong bãi đỗ tối và bị cây che bóng, đồng thời bị cắt ở mép ảnh; dự đoán không khớp hộp chuẩn ở IoU ít nhất 0.5. Ảnh thật có ánh sáng chói, bóng cây, vật thể bị che và kết cấu thực tế khác xa cảnh CARLA sạch, sáng đều và dễ nhận diện hơn.

## 3. Quá trình thử nghiệm

Không dùng loại thủ công ảnh synthetic trong `offline/synth.html`; các thí nghiệm trộn chỉ khác số lượng ảnh synthetic và augmentation. Mỗi lần chỉ thay một yếu tố so với lượt trước, seed mặc định là 0.

- `thu1`: 30 real + 200 synth, không augmentation. Giả thuyết: thêm nhiều ảnh mô phỏng sẽ mở rộng đặc điểm xe và người, từ đó cải thiện AP50 trên ảnh thật. Kết quả AP50 thật 62.3, car 66.6, person 58.0, AP50 synth 100.0; cao hơn `real_only` 14.0 điểm, nhưng không phải cấu hình tốt nhất.
- `thu2`: 30 real + 100 synth, không augmentation. Giả thuyết: giảm synthetic còn 100 có thể giảm lệch miền so với ảnh thật. Kết quả 55.4, car 65.3, person 45.5, synth 99.8; thấp hơn `thu1` và lớp person vẫn yếu.
- `thu3`: 30 real + 100 synth, bật `fliplr: 1.0`. Giả thuyết: lật ngang đơn giản tăng biến đổi trái-phải mà không cần tạo bản sao offline. Kết quả 65.8, car 67.9, person 63.6, recall 56.0, precision 79.8, synth 99.8; đây là AP50 thật cao nhất trong các thí nghiệm.
- `thu4`: 30 real + 100 synth, bật `mosaic: 1.0`. Giả thuyết: ghép nhiều cảnh trong mosaic giúp model học vật thể ở nhiều vị trí và nền khác nhau. Kết quả 64.2, car 67.2, person 61.3, recall 60.3, precision 75.9, synth 99.8; recall cao hơn `thu3` nhưng AP50 tổng thấp hơn 1.6 điểm.

Kiểm tra `results/thu3_batch.jpg` thấy ảnh vẫn giữ đối tượng và hộp nhãn sau khi lật ngang; `results/thu4_batch.jpg` cho các khung ghép mosaic nhiều cảnh. `results/thu3_misses.jpg` và `results/thu4_misses.jpg` vẫn còn xe nhỏ ở xa và người bị che ở vỉa hè, nên khả năng nhận diện vật nhỏ và vật bị che chưa tốt.

## 4. Kết quả và kết luận

| Experiment | Real+Synth+Aug | Steps | imgsz | freeze | Real AP50 | car | person | Recall | Precision | Synth AP50 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| synth_only | 0+448+0 | 400 | 480 | 10 | 52.1 | 50.8 | 53.5 | 34.8 | 98.0 | 100.0 |
| real_only | 30+0+0 | 400 | 480 | 10 | 48.3 | 60.8 | 35.9 | 49.6 | 73.7 | 80.4 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 65.8 | 67.9 | 63.6 | 56.0 | 79.8 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 64.2 | 67.2 | 61.3 | 60.3 | 75.9 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 62.3 | 66.6 | 58.0 | 55.3 | 78.0 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 55.4 | 65.3 | 45.5 | 53.9 | 77.6 | 99.8 |

Cấu hình chọn theo AP50 trên 24 ảnh thật là `thu3`: 30 ảnh thật + 100 synthetic + lật ngang. AP50 thật là 65.8, cao hơn `real_only` 48.3 là 17.5 điểm; car đạt 67.9 và person đạt 63.6. Mosaic ở `thu4` cho recall cao hơn nhưng AP50 thấp hơn, còn 200 synthetic ở `thu1` giúp person tốt hơn `thu2` nhưng vẫn kém `thu3`.

Giới hạn: tất cả cấu hình được chọn và so sánh trên cùng 24 ảnh thật, nên kết quả có thể bị thiên lệch theo tập kiểm tra nhỏ; chênh vài AP50 có thể do mẫu ảnh, seed hoặc quá trình huấn luyện trên CPU. AP50 synthetic gần 100 không chứng minh tổng quát hóa tốt ngoài miền, vì ảnh test synthetic cùng phong cách simulator. Cần tập ảnh nắm riêng của Coach để xác nhận mức cải thiện thực sự trên dữ liệu thật mới.
