# Profile và các lượt đo

Nguồn: [baseline](../../results/s1/bench_baseline.json), [profile baseline](../../results/s1/profile_baseline_summary.json), [batch 64](../../results/s1/bench_infer_batch64.json), [batch 128](../../results/s1/bench_infer_batch128.json), [workers 2](../../results/s1/bench_workers2.json). Tất cả là JSON gốc từ Colab; kết quả không được chỉnh tay.

Profile baseline ghi data wait 6,32 ms và compute 17,32 ms. Trước khi thay đổi, phép đo cho thấy cả chuẩn bị dữ liệu lẫn tính toán đều chiếm thời gian; compute lớn hơn data wait khoảng 2,74 lần. Hai số này không phải tỷ lệ sử dụng GPU và không đủ để kết luận riêng thời gian truyền CPU–GPU. Tăng batch inference là cách thử giảm overhead theo ảnh và tăng mức sử dụng GPU; hiệu quả phải dựa vào số đo, không suy ra trực tiếp từ profile train.

| Lượt | Thay đổi so với lượt trước | Train ảnh/s | Inference ảnh/s | p95 batch ms | Agreement |
|---|---|---:|---:|---:|---:|
| baseline | batch inference 16, 0 worker | 774,35 | 1430,37 | 5,04 | 100% |
| infer_batch64 | batch inference 16 → 64 | 833,71 | 2589,44 | 5,04 | 100% |
| infer_batch128 | batch inference 64 → 128 | 839,04 | 2631,17 | 8,04 | 100% |
| workers2 | worker dữ liệu 0 → 2 | 791,08 | 2665,54 | 18,57 | 100% |

Batch 128 đạt throughput inference cao hơn baseline 1,84 lần và được chọn xuất sang [s1.json](../../results/s1.json). p95 ở đây là độ trễ một batch theo harness, không phải p95 một request đơn. So với batch 64, tăng lên 128 chỉ tăng throughput khoảng 1,6% trong khi p95 batch tăng; batch 64 có thể phù hợp hơn nếu ưu tiên latency. Thêm 2 data worker làm train giảm từ 839,04 xuống 791,08 ảnh/s và p95 batch tăng mạnh, nên không chọn; overhead và biến động môi trường là các khả năng, chưa được đo riêng để khẳng định nguyên nhân. Loss cuối các lượt lần lượt 1,9106; 1,8346; 1,8772; 1,9003. Các thay đổi liên quan inference/data loader, nên chênh lệch train không chứng minh cải thiện train.

Không có profile sau các lượt tối ưu trong các ZIP; không suy diễn dữ liệu profile còn thiếu. Code hiện tại tương ứng tag infer_batch128, được lấy từ ZIP của lượt đó. Các lượt trước được cung cấp dưới dạng ZIP; lịch sử commit của từng lượt trên Colab không có trong repo hiện tại.

## Cách thực hiện ba lượt trên Colab

Trong cùng phiên Colab tại `/content/lab17`, mỗi lượt kiểm tra trạng thái `pipeline.py`, thay đúng một tham số rồi chạy benchmark và tải ZIP chứa JSON cùng phiên bản pipeline tương ứng:

1. Lượt 1: `INFER_BATCH` từ 16 lên 64, chạy `python run.py s1 bench --tag infer_batch64`.
2. Lượt 2: `INFER_BATCH` từ 64 lên 128, chạy `python run.py s1 bench --tag infer_batch128`.
3. Lượt 3: giữ `INFER_BATCH = 128`, tăng `NUM_WORKERS` từ 0 lên 2, chạy `python run.py s1 bench --tag workers2`.

Các đoạn lệnh Colab xác nhận thứ tự và nội dung thay đổi; chúng không bổ sung profile hay lịch sử commit còn thiếu.
