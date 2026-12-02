# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Nguyễn Trung Dũng
- MSSV: 2A202604084
- Lớp: L3B
- Email: bomgoa102@gmail.com
- Repo: https://github.com/bomgoa1102/K5-L3L4-Track2-DAY17-NguyenTrungDung-2A202604084-GPU-Platform
- Ngày học Day17: 01/12/2026
- S1: Google Colab, Tesla T4; S2: laptop Linux, Python 3.12.3.
- S1 dùng các kết quả GPU do học viên chạy trên Colab với MSSV khai báo trước khi đo, chuyển về dưới dạng bốn ZIP; không dùng fixture.

## 2. Cách làm và giới hạn

Profile baseline, thử thay batch và số worker, sau đó chọn một kết quả GPU làm đầu vào. Dự đoán S2 trước matrix, đo trên laptop, sửa spawn, chia shard và policy theo hàng đợi. Cuối cùng dùng số từ S1/S2 để tính thiết kế phân loại ảnh kiện. Các kết quả JSON được giữ từ lệnh đo; S3 dùng thêm giả định được ghi rõ, chưa phải số production. ZIP không có profile cho các lượt tối ưu hoặc lịch sử commit theo từng lượt Colab; không thể khôi phục các bằng chứng này bằng cách tự tạo.

## 3. Kết quả và bằng chứng

- S1: [STACK](../../submission/s1/STACK.md), [OPTIMISE](../../submission/s1/OPTIMISE.md), [s1.json](../../results/s1.json), [baseline](../../results/s1/bench_baseline.json), [profile baseline](../../results/s1/profile_baseline_summary.json), [batch64](../../results/s1/bench_infer_batch64.json), [batch128](../../results/s1/bench_infer_batch128.json), [workers2](../../results/s1/bench_workers2.json). Đã chọn infer_batch128.
- S2: [dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS](../../submission/s2/FINDINGS.md), [s2.json](../../results/s2.json), [matrix](../../results/s2/matrix.json), [scaling](../../results/s2/scale_w1_processes.json), [shard](../../results/s2/shard.json), [CPU simulation](../../results/s2/autoscale_cpu_sim.json), [queue simulation](../../results/s2/autoscale_queue_sim.json). Dự đoán lưu trong commit `6c5f505` trước matrix. `python3 run.py s2 spawn` đã chạy thành công.
- S3: [thiết kế](../../submission/s3/DESIGN.md), [design.yaml](../../submission/s3/design.yaml), [manifest CPU](../../submission/s3/manifests/preprocess.yaml), [manifest GPU](../../submission/s3/manifests/inference.yaml). Tám câu hỏi được trình bày trong thiết kế.

## 4. Quyết định và con số

Chọn batch 128 vì inference đạt 2.631,17 ảnh/s so với baseline 1.430,37 ảnh/s (1,84×); batch p95 tăng từ 5,04 lên 8,04 ms, nên nếu ưu tiên độ trễ cần xét batch 64. Với 100 ảnh/s giả định, một GPU theo công thức ceil(100/(2631,17×0,7)) là đủ về throughput benchmark; tăng tải gấp đôi thì số replica phải tính lại. Đây không phải bảo đảm cho lưu lượng thật vì còn chờ gom batch và các tầng khác.

## 5. Khó khăn và xử lý

Máy laptop không có GPU/PyTorch nên S1 được đo trên Colab và chuyển JSON gốc về. Lệnh `python` không có trên laptop, dùng `python3`. Dự đoán IO thấp hơn nhiều kết quả vì các request có thể chờ đồng thời. Mô phỏng queue không thay thế phép đo dịch vụ thật.

## 6. Tự đánh giá

`status` báo 14/14 mục hiện diện; `s3 check` đạt 19/19; `grade` ước tính 62/67 điểm script, không bao gồm 33 điểm TA và bonus. Ngưỡng GPU của bộ chấm chưa hiệu chuẩn; không coi đây là điểm chính thức. Còn thiếu profile các lượt tối ưu và commit tương ứng trên Colab. Manifest là mẫu thiết kế có image placeholder, chưa triển khai được. Cần tự đọc, kiểm chứng và chuẩn bị giải thích các con số khi vấn đáp.

Có dùng ChatGPT/Codex để hỗ trợ viết code, phân tích và biên soạn báo cáo. Kết quả GPU do học viên chạy trên Colab; các phép đo S2 do lệnh trong repo chạy trên laptop; dự đoán do học viên cung cấp trước phép đo. Cần đối chiếu quy định của lớp về việc sử dụng AI trước khi nộp.

## 7. Tham khảo

Tài liệu và harness đi kèm repo bài lab; không sử dụng số đo từ nguồn ngoài.
