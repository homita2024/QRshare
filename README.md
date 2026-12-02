QR Share (2 chiều — LAN P2P + Internet Tunnel)
QR Share Banner

Ứng dụng Rust + Win32 thuần (< 1 MB) gắn trực tiếp vào menu chuột phải Windows để truyền file 2 chiều giữa máy tính và điện thoại qua mã QR — điện thoại không cần cài bất kỳ app nào.

Truyền file 2 chiều

2 chế độ mạng LAN và Internet Tunnel

Tính năng
Gửi file/folder (PC -> Điện thoại): Nhấp chuột phải vào file hoặc thư mục bất kỳ -> chọn Share via QR Code. Hỗ trợ đóng gói thư mục (kèm Zip64 cho file > 4 GB) và stream hỗ trợ HTTP Range.
Nhận file (Điện thoại -> PC): Nhấp chuột phải vào khoảng trống bên trong thư mục (hoặc nhấp chuột phải lên thư mục) -> chọn Receive files via QR Code. Điện thoại quét QR để chọn nhiều ảnh/video/file gửi thẳng vào thư mục đó.
2 chế độ mạng chuyển đổi 1 chạm:
Wi-Fi nội bộ (P2P): Tốc độ tối đa mạng LAN, không giới hạn dung lượng.
Xuyên mạng Internet (Tunnel): Tự bật Cloudflare Quick Tunnel (HTTPS miễn phí, không cần tài khoản) để điện thoại ở xa vẫn gửi/nhận bình thường (giới hạn 1 lần mỗi 15 phút để tránh Cloudflare khóa 429).
1 file .exe duy nhất vừa cài vừa chạy: Mở trực tiếp qrshare.exe để cài/gỡ menu chuột phải Windows (tự tải cloudflared.exe) hoặc kéo thả file/thư mục vào cửa sổ để chia sẻ ngay.
Tự dọn sạch khi đóng cửa sổ: Tự ngắt server, tắt tiến trình cloudflared và xóa file zip tạm.
Cách cài đặt & sử dụng
Chạy trực tiếp qrshare.exe.
Bấm "Cài đặt vào menu chuột phải Windows" (hoặc kéo thả file/thư mục thẳng vào cửa sổ để dùng ngay không cần cài).
Ứng dụng sẽ tự sao chép vào %LOCALAPPDATA%\QRShare\qrshare.exe, đăng ký menu chuột phải và tải cloudflared.exe.
Sử dụng từ Explorer:
Windows 11: Giữ phím Shift + nhấp chuột phải để hiện ngay menu Share via QR Code / Receive files via QR Code (hoặc chọn Show more options).
Gỡ cài đặt: Mở lại qrshare.exe -> bấm "Gỡ cài đặt khỏi menu chuột phải" (hoặc chạy qrshare.exe --uninstall).

Bản quyền & Liên hệ
Bản quyền: Homita
Zalo hỗ trợ: 0906.988.186
