# AIRR Labs | Livestream Team – App điện thoại

Trang này biến web AIRR Livestream (Google Apps Script) thành app có icon trên điện thoại, miễn phí, chạy trên cả iPhone và Android.

**Link app:** https://harrytran113.github.io/airr-livestream/

## Cài lên điện thoại (mỗi người làm 1 lần)

**iPhone**
1. Mở link trên bằng **Safari** (không dùng Chrome/Zalo).
2. Bấm nút **Chia sẻ** (ô vuông có mũi tên lên) → **Thêm vào Màn hình chính** → **Thêm**.
3. Bấm icon **AIRR Live** trên màn hình chính để mở.

**Android**
1. Mở link trên bằng **Chrome**.
2. Bấm **Cài đặt ứng dụng** khi Chrome gợi ý, hoặc bấm ⋮ → **Thêm vào màn hình chính** → **Cài đặt**.
3. Bấm icon **AIRR Live** để mở.

> Mở link từ Zalo/Messenger: bấm ⋯ → **Mở bằng trình duyệt** trước, rồi làm như trên.

## Cập nhật

App luôn hiển thị bản web mới nhất. Mỗi lần Deploy bản mới trên Apps Script, mọi người chỉ cần mở lại app, không phải cài lại.

## Các file

- `index.html` – khung app toàn màn hình, nhúng web Apps Script
- `manifest.webmanifest` – tên, icon, màu của app
- `sw.js` – lưu sẵn khung app để mở nhanh
- `icon-*.png`, `apple-touch-icon.png` – icon AIRR

Nếu đổi link web app (tạo deployment mới), sửa link trong `index.html`.
