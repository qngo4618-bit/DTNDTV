VNA YOUTH – HƯỚNG DẪN MỞ WEBSITE

1) Mở ngoại tuyến để xem giao diện:
   Mở index.html. Ảnh nhân vật và nhập tên thủ công vẫn hoạt động.
   Lưu ý: trình duyệt thường chặn micro khi mở file:// trực tiếp.

2) Dùng micro trên máy tính:
   - Windows: nhấp đúp MO_TRANG_WEB.bat (cần Python 3).
   - macOS/Linux: chạy MO_TRANG_WEB.command (cần Python 3).
   - Mở http://localhost:8000 bằng Chrome/Edge và cấp quyền Micro.

3) Dùng micro trên điện thoại hoặc chia sẻ cho nhiều người:
   Đưa toàn bộ thư mục vna_youth_site lên hosting HTTPS (ví dụ Netlify).
   Không gửi riêng index.html; phải giữ nguyên thư mục assets.

Đã sửa:
- Micro: xin quyền rồi giải phóng stream trước khi khởi động SpeechRecognition.
- Nhận diện giọng nói tiếng Việt; báo lỗi rõ ràng nếu file:// hoặc trình duyệt không hỗ trợ.
- Ảnh nhân vật: ánh xạ tường minh sang ảnh cutout, tự rơi về ảnh gốc nếu ảnh cutout lỗi.
- Ảnh 5 nhân vật được đóng gói trong assets/.
