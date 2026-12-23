# Oat & Ember — Rót Theo Vòng Xoáy

Website giới thiệu & đặt hàng cho xưởng rang cà phê đặc sản **Oat & Ember** (tiếng Việt), xây dựng theo phong cách **cinematic motion web** trong một file `index.html` duy nhất — không cần build step.

- **Trang web trực tuyến:** https://websites-iota-six.vercel.app

---

## Dự án có gì?

### 1. Màn mở đầu Splash (2.05 giây)
- Giọt cà phê hổ phách nổi giữa nền tối `#1C130E`, bên trong hiển thị ảnh dòng rót cà phê.
- Dòng cà phê bóng 4 lớp xoắn ốc quấn quanh giọt, tách các giọt nhỏ rồi bung vòng tròn mở lộ toàn bộ trang chính bên trong.

### 2. Section 1 — Video cuộn tách nền WebGL (`RÓT THEO VÒNG XOÁY.`)
- Video phông xanh được tách nền và khử ám xanh trực tiếp trong **WebGL fragment shader** trên nền linen `#F2ECE4`.
- Dòng cà phê rơi xuống **phía trước thanh điều hướng** khi mở trang, sau đó cuộn chuột để điều khiển mượt qua **130 khung hình** (tích hợp giảm chấn mượt cho chuột con lăn và giải mã đón đầu).
- Lần lượt đi qua các nhịp: ly cà phê trên phiến đá travertine → cận cảnh lớp crema cùng chữ rỗng `CREMA` → xoáy crema với **7 thanh 3D** dựng bằng Three.js (`CREMA VÂN HỔ`, `ĐƠN NGUỒN GỐC`, `SƠ CHẾ TỰ NHIÊN`, `RANG MỚI 48H`) tự xoay theo góc nhìn.

### 3. Chuyển cảnh Dive & Circle Reveal → Section 2 (Vòng xoay 3D 6 túi cà phê)
- Hiệu ứng phóng sâu và mở hình tròn từ tâm túi cà phê **Antioquia**, chuyển nền ấm dần `#D9CEC1 → #F2ECE4`.
- **Vòng xoay 3D tương tác (Three.js):** 6 dòng hạt đơn nguồn (**Cerrado, Sidamo, Antioquia, Huila, Tarrazú, Yirgacheffe**) dùng mô hình GLB thật nén `meshopt + webp`, ánh sáng môi trường `RoomEnvironment`, nhãn decal `DecalGeometry` trực tiếp trên mặt túi và ly cà phê hai bên.
- **Dây sáng 3 lớp shader** chạy xung ánh sáng quấn quanh túi trung tâm, nhãn cong SVG 2 dòng, 3 hạt cà phê cắt nổi và bộ chấm chuyển trang.
- Hỗ trợ kéo chuột, click 1/3 trái/phải, bấm chấm pager, dùng phím `←` / `→`, hoặc bấm trực tiếp vào túi giữa / nút **Thử Vị Xoáy**.

### 4. Section 3 & 4 — Xưởng Rang, Danh Mục Hạt & Về Chúng Tôi
- **Xưởng rang:** Trình bày triết lý rang mới 48H, 3 thông số chiết xuất (`93°C · 9 BAR · 28 GIÂY`) và lưới **6 dòng hạt đơn nguồn** với 2 nút **Xem 3D** (cuộn lên xoay đúng túi 3D tương ứng) và **Đặt hàng**.
- **Về chúng tôi & Bản Tin Mẻ Rang:** Câu chuyện thương hiệu, lịch rang, giờ mở cửa Quầy Thử Nếm và form đăng ký nhận thông báo mẻ rang mới.

### 5. Các tính năng tương tác trên giao diện
- **Thông báo Mẻ Rang 48H (icon chuông):** Danh sách các lô hạt vừa ra lò, đánh dấu đã đọc và nhảy thẳng tới túi 3D tương ứng.
- **Tìm kiếm nhanh (icon kính lúp):** Lọc tức thời 6 dòng hạt theo vùng trồng, phương pháp sơ chế hoặc hương vị.
- **Ngăn Hồ sơ Hương vị & Đặt hàng (Tasting Drawer):** Hiển thị xuất xứ, độ cao, biểu đồ *Độ chua / Độ dày / Độ ngọt*, chọn trọng lượng (`250g / 500g / 1kg`), kiểu xay (`Nguyên hạt / Pha Espresso / Pha Pour Over`) và số lượng.
- **Giỏ hàng trực tiếp (Bag Drawer):** Tự tính tạm tính, miễn phí giao nhanh 48H từ `600.000₫`, tăng/giảm số lượng và xác nhận mã đơn rang (`#OE-48XX`).
- **Hội Viên Xưởng Rang (`Đăng nhập`):** Modal đăng nhập / tạo tài khoản, lưu trạng thái trên trình duyệt.

---

## Công nghệ sử dụng
- **HTML5, CSS3, JavaScript ES Modules** (một file `index.html` độc lập, không build step)
- **Three.js `0.170.0`** (`GLTFLoader`, `MeshoptDecoder`, `RoomEnvironment`, `DecalGeometry`) & **WebGL** custom GLSL shaders
- **Bộ font nhúng hỗ trợ đầy đủ tiếng Việt:** `Fraunces 800`, `Manrope` (variable 400–800), `Anton 400`
- **Tài nguyên 3D tối ưu:** 2 mô hình GLB (túi & ly cà phê) nén bằng `gltf-transform` (`meshopt + webp 1024`) nhúng trực tiếp dạng base64

## Chạy thử trên máy cá nhân
Mở trực tiếp [index.html](./index.html) hoặc chạy một static server:

```bash
npx serve .
```
