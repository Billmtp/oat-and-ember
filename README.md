# Oat & Ember — Rót Theo Vòng Xoáy

Landing page thương hiệu xưởng rang cà phê đặc sản **Oat & Ember** (phiên bản tiếng Việt), xây dựng hoàn toàn bằng một file HTML độc lập không cần build step (`index.html`), kết hợp Three.js `0.170.0`, WebGL Chroma Key và bộ font tiếng Việt nhúng sẵn (**Fraunces 800**, **Manrope**, **Anton 400**).

- **Live Demo (Vercel):** https://websites-iota-six.vercel.app

## Điểm nổi bật
- **Splash 2.05 giây:** Giọt cà phê hổ phách, dòng xoáy 4 lớp bóng quấn quanh giọt rồi bung vòng mở lộ trang chính.
- **Section 1 — Video phông xanh tách nền WebGL:** Tách nền xanh + khử ám xanh thời gian thực, dòng cà phê rót đi trước thanh navbar, cuộn mượt qua 130 frame (kèm smooth scroll damping & lookahead prefetch) tới 7 thanh 3D xoay quanh xoáy crema.
- **Dive & Circle Reveal → Section 2 (Vòng xoay 3D 6 túi cà phê):** Mô hình 3D GLB nén `meshopt + webp 1024` nhúng base64, dây ánh sáng shader 3 lớp quấn quanh túi trung tâm, nhãn `DecalGeometry`, nhãn cong SVG 2 dòng, kéo/click/phím mũi tên để chuyển 6 dòng hạt (**Cerrado, Sidamo, Antioquia, Huila, Tarrazú, Yirgacheffe**).
- **Tính năng thương mại đầy đủ:** Thông báo Mẻ Rang 48H, tìm kiếm nhanh nhảy thẳng tới túi 3D, đăng nhập Hội Viên Xưởng Rang, ngăn Tasting & Đặt hàng (chọn trọng lượng, kiểu xay, số lượng), giỏ hàng live và phần Xưởng Rang / Về Chúng Tôi.

## Chạy thử trên máy cá nhân
Mở trực tiếp `index.html` hoặc chạy server tĩnh bất kỳ:

```bash
npx serve .
```

## Ghi chú kỹ thuật
Xem thêm các bài học tối ưu WebGL, scroll-scrubbing và kiểm thử đa nhịp tại [LESSONS_LEARNED.md](./LESSONS_LEARNED.md).
