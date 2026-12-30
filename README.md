# Tiếng Việt và Toán Lớp 1 Cho Bé — Bản nâng cấp v8

Gói nâng cấp **Gói 1 + Gói 2 + Gói 3 (không vở ô ly)**, chạy 100% offline trên GitHub Pages (PWA) và sẵn sàng đóng gói lại WebView APK. Giữ nguyên 100% khóa lưu tiến độ cũ `tvtoan_lop1_v1`.

## Các nâng cấp chính trong v8
1. **Gói 1 · Cảm giác chơi & Vá 4 lỗi logic:**
   - Tổng hợp âm thanh WebAudio 100% offline (nhạc chuông mềm khi đúng/sai/thắng/mở rương) kèm nút bật/tắt tiếng `🔊/🔇` ngay đầu trang chủ và hiệu ứng pháo giấy chúc mừng.
   - Đồng hồ kim SVG động hiển thị chính xác giờ đúng và giờ rưỡi (`clock`, `clockHalf`).
   - Sửa nút **Ôn ngay** trong Báo cáo bố mẹ để mở đúng trò Chính tả/Thám tử/60s/Truyện; chống trùng đáp án ở `clockHalf` và `money100`; đồng bộ `gamesNeeded = 4` cho 4 trò Tiếng Việt; nâng trò Thám tử lên **3 lựa chọn** sửa lỗi; xóa sạch toàn bộ dấu chấm câu ở Bài 20 nghe–viết.
2. **Gói 2 · Động lực mỗi ngày:**
   - **🎒 Tủ đồ & Album Sticker của Gấu Trắng:** Thay 7 mẫu mũ, 5 phụ kiện, 6 màu áo cho Gấu Trắng SVG (tự mở khóa theo mốc sao, không trừ sao của bé) và xem trọn bộ 38 sticker.
   - **🗺️ Hành trình hôm nay + 🔥 Chuỗi ngày học + 🎁 Rương quà ngày:** Hoàn thành 3 nhiệm vụ (Tiếng Việt · Toán · Chính tả) để mở Rương quà nhận `+1⭐` và sticker mới.
3. **Gói 3 · Tương tác chạm (không vở ô ly):**
   - **🧩 Xếp thẻ từ thành câu** cho Bài 14 Tiếng Việt (5 câu/lượt, chạm xếp & chạm gỡ thẻ).
   - **👆 Chạm gạch trực tiếp trên hình** cho các bài Toán trừ có hình minh họa (đếm sống số đã gạch & còn lại).
   - **⏱️ Xoay kim đồng hồ tương tác** ở Bài 13 Toán (xoay giờ & đổi `:00 / :30` trực tiếp trên đồng hồ SVG).

## Cách cập nhật lên GitHub Pages
Giải nén file ZIP và upload đè `index.html`, `sw.js`, `manifest.json` lên gốc repo GitHub Pages (Service Worker đã nâng cache lên `tvtoan-lop1-v8`). Nếu cập nhật bản Android APK, chỉ cần thay tệp `assets/www/index.html` bằng tệp `index.html` mới này rồi build/ký lại APK.
