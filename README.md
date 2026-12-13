# Đào Vàng 2 – Thợ Mỏ Cử Chỉ

Game đào vàng chạy trên trình duyệt, điều khiển bằng **cử chỉ tay qua camera** (MediaPipe Gesture Recognizer) hoặc **chạm / chuột / bàn phím**.

## Cách chơi
- Mỗi màn có 60 giây và một mục tiêu tiền. Đạt mục tiêu để sang màn và vào cửa hàng.
- **Camera:** di tay trái/phải để ngắm · xoè ✋ rồi nắm ✊ để thả móc · ✌️ ném thuốc nổ phá vật đang kéo · 👍 giữ 1 giây để tiếp tục.
- **Chạm/chuột:** chạm màn hình hoặc Space/↓ để thả móc · 🧨 hoặc phím D để phá vật · P tạm dừng.
- Thùng TNT nổ khi chạm, phá huỷ mọi thứ xung quanh. Rắn săn giun/bọ hung và tăng giá trị sau mỗi lần nuốt mồi.

## Kỹ thuật
- Một file `index.html` duy nhất, đồ hoạ vẽ bằng Canvas 2D (không dùng ảnh/emoji cho vật thể), âm thanh tổng hợp bằng Web Audio.
- Camera chỉ xử lý trên máy người chơi; cần mở qua https (GitHub Pages đáp ứng).
