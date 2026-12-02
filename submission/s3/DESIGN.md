# Thiết kế: phân loại ảnh kiện hàng

Một trạm gửi ảnh kiện, hệ thống kiểm tra ảnh, phân loại rồi trả nhãn định tuyến; ảnh chất lượng thấp chuyển nhân viên xử lý. Sơ đồ:

```mermaid
flowchart LR
 A[Camera trạm] --> B[API và hàng đợi bền vững]
 B --> C[Tiền xử lý CPU]
 C --> D[Hàng đợi inference]
 D --> E[ResNet trên T4]
 E --> F[Nhãn định tuyến]
 E --> G[Kiểm tra thủ công khi confidence thấp]
```

## Tải, nút thắt và sizing

Giả định 100 ảnh/s giờ cao điểm (đã chọn), trung bình 25 ảnh/s; cao điểm gấp 4 trung bình. Giả định SLO đầu-cuối p95 dưới 2 giây, cần kiểm tra với yêu cầu thực tế. S1 đo 2.631,17 ảnh/s theo batch 128 trên T4; đây là benchmark, không phải throughput production. S2 cho W1 process 4 đạt 2,28 lần và mô phỏng queue p95 1 s so với CPU 197 s. Tiền xử lý là CPU, tải ảnh/hàng đợi là IO, inference là GPU; chưa có profile của hệ thống production, nên chưa kết luận nút thắt thực tế.

Ở tải λ=100 ảnh/s, giả định một replica CPU xử lý 40 ảnh/s, chạy mục tiêu 70%: ceil(100/(40×0,7)) = 4. GPU dùng giá trị benchmark làm giới hạn ước lượng: ceil(100/(2631,17×0,7)) = 1 GPU. Một GPU là điểm lỗi đơn; cần replica thứ hai ở vùng lỗi khác nếu yêu cầu sẵn sàng cao, tức 48 GPU-giờ/ngày. Dù tính bằng throughput batch 128, tại 100 ảnh/s có thể phải chờ gom batch; cần benchmark theo tải và thời gian chờ batch trước khi triển khai.

Little: giả định W_CPU=0,05 s → L=5; W_GPU=0,1 s → L=10. Đây là thời gian giả định, không phải p95 đo được. S1 đo T_cold=0,225 s cho model, tương đương λ×T_cold ≈ 22,5 ảnh dự phòng nếu chưa có năng lực khác; thời gian tạo pod, tải image và model thực tế cần đo riêng, thường khác thời gian benchmark. Bộ đệm phải tính cả chúng. Không dùng số này làm cam kết SLO.

## Kiến trúc và GPU

Deployment CPU tiêu thụ hàng đợi; Deployment GPU giữ ít nhất 1 T4 riêng, batch có timeout để hạn chế độ trễ. Điều chỉnh replica theo tuổi/độ sâu hàng đợi, tính cả worker đang khởi động và giữ khoảng ổn định khi scale xuống. CPU utilization đơn thuần có thể bỏ sót thời gian chờ IO như mô phỏng S2. Một T4 chuyên dụng đơn giản cho mô hình duy nhất; chưa cần MIG (T4 không hỗ trợ MIG) hoặc chia GPU giữa team. Nếu chia cụm, đặt quota GPU theo namespace/Kueue và giới hạn admission; cần triển khai thành cấu hình thực tế.

Hai manifest trong [manifests](manifests/) là thiết kế mẫu, chưa chạy được: image placeholder, cần xây image/API, queue, Service, autoscaler và cơ chế endpoint readiness chỉ trả thành công sau khi model đã load. Không mặc định rằng manifest mẫu đã triển khai endpoint hay autoscale.

## Hỏng hóc và chi phí

1. Ảnh mờ hoặc thiếu sáng: theo dõi confidence thấp theo camera; chuyển nhân viên kiểm tra và bảo trì camera.
2. Mất mạng trạm rồi kết nối lại dồn ảnh: cảnh báo độ sâu/tuổi hàng đợi; áp backpressure, tăng worker, chuyển các kiện quá hạn sang quy trình thủ công.
3. Model lỗi tải hoặc GPU hết VRAM: theo dõi readiness và OOM; ngừng nhận traffic, khởi động lại hoặc dùng replica dự phòng, nếu không thì xử lý thủ công.

Giả định giá 0,35 USD/GPU-giờ để minh họa, không phải báo giá nhà cung cấp. Giữ một GPU 24 giờ: tối thiểu và peak đều 24 GPU-giờ/ngày, tức 8,40 USD/ngày. Với trung bình 25 ảnh/s: 2,16 triệu ảnh/ngày, chi phí GPU khoảng 0,00389 USD/1.000 ảnh; chưa gồm CPU, lưu trữ, mạng, vận hành. Phương án rẻ hơn là gom tải vào ca hoặc dùng GPU chia sẻ, giảm giờ GPU/cost nhưng tăng chờ, cạnh tranh tài nguyên và rủi ro cold start; chỉ chọn khi đo lại đạt SLO. Giá và tải đều là giả định, không phải số đã mua hay đo thực tế.
