# phan-tach-trang-pdf

Ứng dụng web nhỏ để cắt một file PDF lớn: tải file lên, chọn từ trang **n** đến trang **m**, và nhận lại một file PDF mới chỉ gồm đoạn trang đó.

- Toàn bộ xử lý diễn ra trong trình duyệt (dùng [pdf-lib](https://pdf-lib.js.org/)), file không được gửi lên máy chủ.
- Có thanh tiến trình khi đọc và khi cắt, kiểm tra số trang nhập sai.

## Chạy

Mở `index.html` bằng trình duyệt. Trang tải pdf-lib từ cdnjs nên cần có mạng.

Bản đang chạy trên claude.ai dùng khả năng `downloads` để lưu file; khi mở trực tiếp ngoài claude.ai, nút tải về sẽ báo không khả dụng.
