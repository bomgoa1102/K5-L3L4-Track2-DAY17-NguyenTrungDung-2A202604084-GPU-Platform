# Kết quả S2

Dự đoán [trước matrix](predictions.yaml) được lưu ở commit `6c5f505`, 8 worker. Giá trị sau là speed-up so với tuần tự, từ [matrix.json](../../results/s2/matrix.json):

| Việc | Threads dự đoán / đo | Processes dự đoán / đo | Async dự đoán / đo |
|---|---:|---:|---:|
| Python W1 | 0,60 / 0,62 | 2,00 / 1,94 | 0,30 / 1,01 |
| C W2 | 3,00 / 3,84 | 3,00 / 2,58 | 1,00 / 1,03 |
| IO W3 | 0,50 / 7,69 | 0,50 / 5,52 | 0,50 / 7,62 |

W1 threads gần với dự đoán: GIL và chi phí điều phối hạn chế xử lý Python thuần; processes chạy song song nhưng chịu chi phí tạo process. Async W1 và W2 trong harness là nhánh tuần tự tương ứng, không phải thực thi CPU đồng thời, nên gần 1×. W2 threads có thể nhanh vì `hashlib` chạy C và nhả GIL; processes có thêm chi phí khởi tạo/truyền dữ liệu. Dự đoán IO thấp hơn thực tế nhiều: các yêu cầu có thể chờ phản hồi đồng thời, nên threads và async che được phần lớn thời gian chờ; process cũng giúp nhưng tốn thêm overhead. Những kết quả này phụ thuộc máy và workload, không phải quy luật tốc độ cố định.

[Scaling W1](../../results/s2/scale_w1_processes.json): 1, 2, 4, 8 process lần lượt mất 2,809; 1,765; 1,232; 1,419 giây, tương ứng 1,00; 1,59; 2,28; 1,98 lần. Fit Amdahl bằng bình phương tối thiểu trên `1/S(n) = s + (1-s)/n`, n = 2, 4, 8 cho s xấp xỉ 0,34. Đây là phần nối tiếp *hiệu dụng*, gộp cả overhead và giới hạn tài nguyên; tốc độ giảm từ 4 lên 8 process cho thấy Amdahl đơn giản không mô tả hết overhead.

[Shard](../../results/s2/shard.json) xử lý 6000/6000 kiện đúng một lần, không mất/trùng, imbalance khoảng 1,03. Dùng toàn bộ mã kiện để phân tán, BLAKE2b ổn định giữa các process.

So sánh [CPU](../../results/s2/autoscale_cpu_sim.json) và [queue](../../results/s2/autoscale_queue_sim.json) trên cùng trace seed 1638, cold start đo được 0,225 s: CPU p95 wait 197 s, 281 worker-giây, cost 42.514; queue p95 1 s, 605 worker-giây, cost 605. Cost = worker-giây + 0,2 × tổng task-giây trễ quá 2 giây. CPU nhìn thấy mức sử dụng thấp của worker IO nên không mở rộng; queue phản ứng theo backlog nhưng tốn thêm worker. Đây là mô phỏng, không phải đo độ trễ dịch vụ thật; cold start thực tế của container có thể lớn hơn thời gian load model của S1.
