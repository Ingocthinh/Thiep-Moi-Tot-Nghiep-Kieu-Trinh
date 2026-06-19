# 🎓 Thư Mời Tốt Nghiệp – Kiều Trinh
Link Deloy:https://tot-nghiep-kieu-trinh.vercel.app/
Web thư mời tốt nghiệp cá nhân hóa cho **Kiều Trinh** – Tân cử nhân Sư Phạm Tiểu Học, Trường Đại học Quảng Nam.

---

## 📁 Cấu trúc dự án

```
thu-moi-tot-nghiep-DH-QNU/
├── public/
│   ├── config.json       ← Cấu hình nội dung thư mời (sửa ở đây!)
│   ├── guests.json       ← Danh sách khách mời với token riêng
│   └── images/           ← Thư mục chứa ảnh (ảnh hero, gallery, nhạc)
│       ├── gen-h-anh1.jpg
│       ├── ...
│       └── tiktok_audio.mp3
├── src/
│   ├── main.jsx          ← Toàn bộ logic & component React
│   └── styles.css        ← Toàn bộ CSS (tông màu đỏ crimson)
├── index.html
├── package.json
└── vite.config.js
```

---

## 🚀 Chạy dự án

### Yêu cầu
- Node.js >= 20

### Cài đặt & chạy dev

```bash
npm install
npm run dev
```

Truy cập tại: **http://localhost:5173**

### Build production

```bash
npm run build
```

Output nằm trong thư mục `dist/`.

---

## ✏️ Cách chỉnh sửa nội dung

### 1. Thay đổi thông tin thư mời

Mở file **`public/config.json`** và chỉnh sửa các trường:

```json
{
  "graduateName": "Kiều Trinh",
  "degree": "Tân cử nhân Sư Phạm Tiểu Học",
  "school": "Trường Đại học Quảng Nam",
  "eventDate": "2026-06-24",
  "eventTime": "09:00",
  "locationName": "Hội trường hội thảo Đại Học Quảng Nam",
  "locationAddress": "Số 102 Hùng Vương, TP. Tam Kỳ, Quảng Nam",
  "mapUrl": "https://...",
  "hostName": "Kiều Trinh",
  "greeting": "Trân trọng kính mời...",
  "message": "...",
  "privateMessage": "...",
  "dressCode": "Lịch sự, trang nhã"
}
```

### 2. Thêm ảnh thư mời

1. **Copy ảnh** vào thư mục `public/images/`
2. Mở `public/config.json`, thêm đường dẫn vào:

```json
"heroImages": [
  "/images/ten-anh-1.jpg",
  "/images/ten-anh-2.jpg",
  "/images/ten-anh-3.jpg"
],
"gallery": [
  "/images/ky-niem-1.jpg"
]
```

> Carousel hiển thị **3 ảnh/slide**, tự động lướt mỗi **5 giây**.

### 3. Đổi nhạc nền

1. Copy file nhạc vào `public/images/`
2. Mở `src/main.jsx`, tìm dòng:
```jsx
<source src="/images/tiktok_audio.mp3" type="audio/mpeg" />
```
3. Thay tên file nhạc tương ứng.

### 4. Thêm khách mời có tên riêng

Mở **`public/guests.json`** và thêm:

```json
[
  {
    "id": 1,
    "name": "Nguyễn Văn An",
    "relation": "Bạn",
    "token": "token-nguyen-van-an"
  }
]
```

Link gửi cho khách: `http://your-domain/?token=token-nguyen-van-an`

Khi khách mở link, trang sẽ hiển thị **"Kính mời Bạn Nguyễn Văn An"** riêng tư.

---

## 🎨 Giao diện

- **Tông màu**: Đỏ Crimson (`#C8102E`) + Deep Red (`#8B0000`)
- **Font**: Be Vietnam Pro (tiếng Việt), Playfair Display (tiêu đề)
- **Màn hình mở thiệp**: Phong bì 3D đỏ crimson, confetti, hiệu ứng tilt chuột
- **Carousel ảnh**: 3 ảnh/slide, tự động lướt, hỗ trợ vuốt cảm ứng
- **Đếm ngược**: Flip digit animation đến ngày lễ
- **Nhạc nền**: Toggle bật/tắt góc trên phải
- **Nút chỉ đường**: Liên kết Google Maps phía cuối trang

---

## 🌐 Deploy lên Hosting tĩnh

Dự án là **Frontend-only** (React + Vite), không cần backend. Có thể deploy lên:

### Netlify (khuyên dùng – miễn phí)
1. Build: `npm run build`
2. Kéo thả thư mục `dist/` vào [netlify.com/drop](https://netlify.com/drop)

### GitHub Pages
1. Cài `gh-pages`: `npm install -D gh-pages`
2. Thêm vào `package.json`: `"deploy": "gh-pages -d dist"`
3. Chạy: `npm run build && npm run deploy`

### Vercel
```bash
npm i -g vercel
vercel --prod
```

---

## 📋 Thông tin sự kiện

| Thông tin | Chi tiết |
|-----------|----------|
| **Người tốt nghiệp** | Kiều Trinh |
| **Ngành** | Sư Phạm Tiểu Học |
| **Trường** | Đại học Quảng Nam |
| **Ngày lễ** | 24/06/2026 |
| **Giờ** | 09:00 |
| **Địa điểm** | Hội trường hội thảo ĐH Quảng Nam |
| **Địa chỉ** | Số 102 Hùng Vương, TP. Tam Kỳ, Quảng Nam |
