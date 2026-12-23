<div align="center">

# 🌹 20/10 Anniversary — Eternal Moments

**A romantic, interactive static web experience built to celebrate Vietnamese Women's Day (20/10) with a cinematic rose intro, 3D photo carousel, ambient effects, mini-games, and a heartfelt letter.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![No Build Step](https://img.shields.io/badge/Build-Zero_Dependencies-success?style=flat-square)
![Responsive](https://img.shields.io/badge/Layout-Desktop_%26_Mobile-f083a2?style=flat-square)

[Tính năng](#-tính-năng-nổi-bật) • [Cấu trúc dự án](#-cấu-trúc-dự-án) • [Chạy local](#-chạy-trên-máy-local) • [Tùy chỉnh](#-hướng-dẫn-tùy-chỉnh) • [Deploy](#-triển-khai-deploy)

</div>

---

## ✨ Giới thiệu

**Eternal Moments** là một trang web tĩnh (pure HTML/CSS/JS, không cần framework hay bước build) được thiết kế theo phong cách lãng mạn **Lotus Pink & Rose Gold** trên nền tối sâu thẳm. Dự án kết hợp hiệu ứng thị giác trên `<canvas>`, không gian CSS 3D, kính mờ (`glassmorphism`) và các mini-game tương tác nhằm mang lại một món quà 20/10 cá nhân hóa và giàu cảm xúc.

> 💡 Chi tiết về bảng màu, typography và giải pháp toán học phía sau các hiệu ứng được ghi lại trong [DESIGN.md](./DESIGN.md).

---

## 🚀 Tính năng nổi bật

### 🎬 1. Màn mở đầu hoa hồng (Cinematic Rose Intro)
- Dựng hoàn toàn trên HTML5 `<canvas>` với sprite cánh hoa được vẽ sẵn để tối ưu hiệu năng.
- Chuỗi hoạt ảnh: **Cánh hoa bay** → **Hội tụ theo vòng xoáy** → **Xoay & thu nhụy** → **Nở rộ & bung cánh**, đi kèm nút **Bỏ qua** và tự động phát nhạc nền khi người dùng chạm mở.

### 🎠 2. Vòng xoay ảnh 3D & Lightbox
- Xây dựng bằng CSS 3D (`transform-style: preserve-3d`), tự động tính toán bán kính theo công thức lượng giác và chiều rộng thẻ thực tế:
  $$R = \frac{W}{2 \cdot \tan(\pi / N)} + 35\text{px}$$
- Hỗ trợ kéo/vuốt (drag & swipe) có **quán tính & ma sát**, nội suy **LERP** mượt mà, tạm dừng khi rê chuột và tự động co giãn trên thiết bị di động.
- Nhấp vào từng thẻ ảnh để mở chế độ **Lightbox** kèm chú thích kỷ niệm.

### ✨ 3. Hiệu ứng không gian & Trình phát nhạc
- **Đom đóm nền (`#fireflies-canvas`)**: Chuyển động bay lên kết hợp dao động hình sin tự nhiên.
- **Bong bóng trái tim toàn trang**: Có thể bấm nổ với hiệu ứng hạt sáng; ~10% cơ hội nhận thêm lượt bốc thăm may mắn ở hộp quà.
- **Audio Player kính mờ**: Phát nhạc nền (`love_song.MP3`) lặp lại kèm hiệu ứng thanh sóng âm động bằng CSS.

### 💌 4. Mini-game "Em có yêu anh không?" & Thư phản hồi
- Nút từ chối có cơ chế **né tránh & thu nhỏ dần** mỗi khi người dùng rê chuột hoặc chạm vào (nằm trong vùng an toàn của viewport).
- Khi chọn đồng ý, bức thư tâm tư sẽ xuất hiện mượt mà kèm biểu mẫu phản hồi không tải lại trang (**AJAX** qua **Formspree**).

### 🎁 5. Hai tiện ích tương tác hai bên (Tự chuyển thành Drawer trên Mobile)
- **Hộp quà bốc thăm may mắn**: Mặc định 3 lượt/phiên, thời gian chờ 30 giây giữa các lượt, có thể nhận thêm lượt thưởng từ bong bóng hoặc xếp hình.
- **Mảnh ghép tình yêu (Sliding Puzzle 3×3)**: Xáo bài bằng các bước trượt hợp lệ để luôn giải được, kèm tính năng **Gợi ý tự động** (Greedy Search 10 bước) sau khi hoàn thành một thử thách vui.
- Trên màn hình nhỏ (`≤ 980px`), hai widget tự động được di chuyển vào bottom-sheet **Quà & Trò Chơi** để không che khuất vòng xoay ảnh trung tâm.

---

## 📸 Xem trước

<p align="center">
  <img src="./docs/demo.gif" alt="Eternal Moments 20/10 Demo" width="100%" />
</p>

---

## 🛠️ Công nghệ sử dụng

- **HTML5 / CSS3**: Flexbox, Grid, CSS Custom Properties, `preserve-3d`, `backdrop-filter`, Keyframe Animations.
- **Vanilla JavaScript (ES6+)**: Canvas 2D API, `requestAnimationFrame`, Pointer/Touch Events, Fetch API, `matchMedia`.
- **Typography**: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond), [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (Google Fonts).
- **Form Backend**: [Formspree](https://formspree.io/) (gửi lời nhắn phản hồi không cần server riêng).

---

## 📂 Cấu trúc dự án

```text
20-10-anniversary/
├── index.html          # Cấu trúc trang chính, vòng xoay 3D, thư và các widget
├── styles.css          # Theme Lotus Pink / Rose Gold, layout 3D, responsive & drawer
├── app.js              # Logic đom đóm, carousel, lightbox, nhạc, game, gift box, puzzle
├── rose-intro.css      # Giao diện màn mở đầu hoa hồng 20/10
├── rose-intro.js       # Animation hoa hồng trên Canvas 2D & kích hoạt nhạc
├── love_song.MP3       # Nhạc nền mặc định
├── anh1.jpg … anh10.jpg# Bộ ảnh kỷ niệm (anh1–8 cho carousel, anh10 cho puzzle)
├── _headers            # Security & noindex headers (Cloudflare Pages / Netlify)
├── docs/
│   └── demo.gif        # Ảnh GIF demo giao diện hiển thị trên README
├── DESIGN.md           # Tài liệu thiết kế và ghi chú kỹ thuật chi tiết
└── README.md           # Tài liệu giới thiệu dự án
```

---

## 💻 Chạy trên máy local

Vì là website tĩnh, bạn chỉ cần clone repo và mở qua một HTTP server nội bộ (khuyến nghị để trình duyệt tải audio/form ổn định hơn `file://`):

```bash
git clone https://github.com/khoanguyen8386/20-10-anniversary.git
cd 20-10-anniversary
```

Chọn một trong các cách sau:

- **VS Code**: Cài extension **Live Server** → chuột phải vào `index.html` → **Open with Live Server**.
- **Python 3**:
  ```bash
  python -m http.server 8000
  ```
  Sau đó mở `http://localhost:8000`.
- **Node.js**:
  ```bash
  npx serve .
  ```

---

## 🎨 Hướng dẫn tùy chỉnh

| Nội dung muốn đổi | File | Vị trí / Biến cần sửa |
| --- | --- | --- |
| Ảnh & chú thích vòng xoay 3D | `index.html` | Các thẻ `.carousel-card` (`src` và `data-caption`) |
| Lời chúc màn mở đầu 20/10 | `index.html` | Khối `#rose-intro-start` và `#rose-intro-text` |
| Nội dung bức thư | `index.html` | Khối `#letter-box` → `.letter-body` |
| Form nhận lời nhắn (Formspree) | `index.html` | Thuộc tính `action` của `#reply-form` (thay bằng Form ID của bạn) |
| Nhạc nền | `index.html` | Thay file `love_song.MP3` hoặc đổi `src` trong thẻ `#bg-music` |
| Phần thưởng hộp quà & số lượt | `app.js` | `GIFT_MAX_DRAWS`, `GIFT_COOLDOWN_MS`, `giftPrizes` |
| Tỷ lệ nổ bong bóng trúng quà | `app.js` | `BUBBLE_BONUS_CHANCE` |
| Ảnh & kích thước xếp hình | `app.js` | `PUZZLE_IMAGE_URL`, `PUZZLE_SIZE` |
| Thử thách mở khóa gợi ý | `app.js` | Mảng `hintChallenges` |
| Thời lượng hiệu ứng hoa hồng | `rose-intro.js` | Object `T` (tính bằng giây) |

> ⚠️ **Lưu ý bảo mật / riêng tư**: Nếu bạn fork dự án để dùng cá nhân, hãy nhớ thay Formspree Form ID của riêng bạn trong `index.html` (và `app.js` nếu có cấu hình gửi thông báo quà tặng), đồng thời tránh công khai thông tin nhạy cảm trong repo public.

---

## 🌐 Triển khai (Deploy)

Dự án có sẵn file `_headers` (thiết lập `X-Robots-Tag: noindex, nofollow`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`), tương thích tốt với các nền tảng static hosting:

- **Cloudflare Pages**: Kết nối repo GitHub, để trống Build command và Output directory là `/`.
- **Netlify**: Kéo thả thư mục hoặc kết nối GitHub repo (Publish directory: `.`).
- **GitHub Pages**: Vào **Settings → Pages → Build and deployment**, chọn branch `main` và thư mục `/ (root)`. *(Lưu ý: GitHub Pages không đọc file `_headers`, nhưng thẻ `<meta name="robots" content="noindex, nofollow">` trong `index.html` vẫn hoạt động.)*

---

## 📝 Ghi chú phát triển

- Vì đây là quà tặng cá nhân, repo đã cấu hình `noindex, nofollow` để hạn chế công cụ tìm kiếm lập chỉ mục.
- Trạng thái hộp quà (`GIFT_MAX_DRAWS`) hiện được lưu theo phiên (session) và sẽ reset khi tải lại trang.

---

<div align="center">

Thực hiện với ❤️ bởi [@khoanguyen8386](https://github.com/khoanguyen8386)

</div>
