# Hướng dẫn chạy lại phân tích trên Google Colab

Notebook phân tích: `scr/NhuCauSD_AI_hoan_chinh_v7.ipynb`
Dữ liệu khảo sát: `scr/DuLieuKhaoSat_TraVe.csv` (210 phiếu thu về, 203 phiếu hợp lệ sau khi làm sạch)

Notebook chạy trên **Google Colab**, không cần cài đặt phần mềm nào trên máy. Chỉ cần tài khoản Google.

## Các bước thực hiện

1. Đăng nhập Google Drive, tạo thư mục tên `DoAn_ChuyenNganh` ở mục "Drive của tôi".
2. Tải file `scr/DuLieuKhaoSat_TraVe.csv` từ repo này về, rồi tải lên thư mục `DoAn_ChuyenNganh` vừa tạo.
3. Tải file `scr/NhuCauSD_AI_hoan_chinh_v7.ipynb` về và tải lên cùng thư mục. Sau đó nhấp chuột phải vào file, chọn **Mở bằng → Google Colaboratory**.
4. Chạy từng ô từ trên xuống dưới (hoặc vào **Runtime → Run all**). Khi có hộp thoại xin quyền truy cập Google Drive, bấm đồng ý.
5. Kết quả (bảng, biểu đồ, file dữ liệu đã làm sạch) được lưu trong thư mục `DoAn_ChuyenNganh` trên Drive.

## Lưu ý

- Notebook tự cài thư viện `python-docx` khi chạy. Các thư viện còn lại (pandas, numpy, scipy, matplotlib) đã có sẵn trên Colab.
- Đường dẫn dữ liệu trong notebook là `/content/drive/MyDrive/DoAn_ChuyenNganh/DuLieuKhaoSat_TraVe.csv`, nên thư mục trên Drive phải đặt đúng tên `DoAn_ChuyenNganh`.
