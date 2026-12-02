# Đối chiếu bằng chứng chạy Colab

Các tệp bên dưới được thu thập từ phiên chạy và các ZIP đã tải về; không chạy lại phép đo và không sửa JSON. Notebook có output đã lưu, có thể mở trực tiếp trong Colab hoặc trình xem notebook của GitHub: [s1_colab run.ipynb](../../../notebooks/s1_colab%20run.ipynb).

- Notebook lưu output `nvidia-smi` cho Tesla T4 với thời điểm UTC 02/12/2026 04:56:03, cell ghi MSSV vào `submission/student.txt`, và output baseline với 774 ảnh/s train, 1.430 ảnh/s inference, p95 5,04 ms, agreement 1,000 cùng profile. Thời điểm chạy là thời điểm output Colab, khác ngày học được ghi trong báo cáo.
- Notebook có ba cell sửa một tham số, chạy benchmark với `check=True` và tạo/tải ZIP tương ứng. Output đã lưu của các cell này chỉ thể hiện thao tác tải tệp, không chứa log benchmark; không coi chúng là log đo đầy đủ.
- JSON gốc của từng lượt và phiên bản pipeline tương ứng được trích nguyên từ ZIP. Mã băm SHA-256 của pipeline, lấy 16 ký tự đầu, trùng `config.pipeline_sha` ghi trong JSON:

| Tag | JSON gốc | Pipeline trích từ ZIP | SHA-256 (16 ký tự đầu) |
|---|---|---|---|
| infer_batch64 | [bench](../../../results/s1/bench_infer_batch64.json) | [pipeline](pipeline_infer_batch64.py) | `604becfe4ad73937` |
| infer_batch128 | [bench](../../../results/s1/bench_infer_batch128.json) | [pipeline](pipeline_infer_batch128.py) | `a00de860599dc47a` |
| workers2 | [bench](../../../results/s1/bench_workers2.json) | [pipeline](pipeline_workers2.py) | `93c9121c29bbb451` |

Baseline có [JSON](../../../results/s1/bench_baseline.json), [profile summary](../../../results/s1/profile_baseline_summary.json), output trong notebook và [môi trường GPU](../../../results/env.json). Các tệp gốc cùng fingerprint môi trường, nhưng fingerprint và notebook tự thân không xác thực danh tính người chạy. Không có profile sau từng lượt tối ưu và không có commit gốc tương ứng trên Colab; không khôi phục hay tạo giả những bằng chứng đó.
