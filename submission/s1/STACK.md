# Stack GPU

Môi trường Google Colab dùng GPU NVIDIA Tesla T4, VRAM 15.360 MiB, driver 580.82.07, CUDA runtime của PyTorch 13.0, PyTorch 2.14.1+cu130, cuDNN 92800 và Python 3.13.16; xem [env.json](../../results/env.json). Driver điều khiển GPU; CUDA runtime cung cấp giao diện tính toán; PyTorch và cuDNN thực thi phép toán của mô hình. GPU được PyTorch nhận diện và benchmark ghi thiết bị CUDA. S2 chạy trên laptop CPU, không cần GPU.
