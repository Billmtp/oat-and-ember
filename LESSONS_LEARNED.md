# Lessons Learned — Cinematic WebGL & MotionSites Rebuilds

Tài liệu tổng hợp các bài học kỹ thuật thực chiến rút ra trong quá trình xây dựng, kiểm thử trực quan bằng Chrome Headless CDP và tinh chỉnh các trang landing page hiệu ứng cao (**Koren** & **Oat & Ember: Pour in Spirals**).

---

## 1. Bẫy `prefers-reduced-motion: reduce` trên Windows (*Best Performance*)

- **Hiện tượng:** Toàn bộ animation (splash, entrance, video scrubbing, hiệu ứng hạt, chuyển cảnh) đều bị bỏ qua dù không có lỗi JavaScript nào trong Console.
- **Nguyên nhân:** Khi người dùng Windows tắt hiệu ứng cửa sổ (*Adjust for best performance* → Registry `MinAnimate = 0`), Chrome/Edge tự động ánh xạ sang `matchMedia('(prefers-reduced-motion: reduce)').matches === true` cho mọi trang web.
- **Bài học & Cách xử lý:**
  - Luôn kiểm tra trạng thái `prefers-reduced-motion` trong môi trường kiểm thử trước khi kết luận animation không chạy.
  - Với các trang showcase chuyển động (như MotionSites), không nên để một nhánh `if (reducedMotion) return` vô hiệu hóa toàn bộ cốt lõi trải nghiệm (như cache video frame hoặc vòng lặp chính) mà không có cơ chế fallback/opt-in rõ ràng (ví dụ hỗ trợ toggle hoặc `?reduced=1` cho người dùng muốn tắt chuyển động).

---

## 2. WebGL Texture Flip: `ImageBitmap` bỏ qua `UNPACK_FLIP_Y_WEBGL`

- **Hiện tượng:** Ảnh tĩnh `HTMLImageElement` (`startStill`) hiển thị đúng chiều, nhưng ngay khi chuyển sang các frame giải mã bằng `createImageBitmap(blob)` từ video, toàn bộ khung hình bị **lật ngược 180° theo trục dọc** (tách cà phê lộn ngược lên trần).
- **Nguyên nhân:** Theo đặc tả WebGL, `gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true)` áp dụng cho `HTMLImageElement`/`HTMLCanvasElement`, nhưng **bị bỏ qua với `ImageBitmap`** trừ khi truyền `{ imageOrientation: 'flipY' }` lúc tạo bitmap (vốn không đồng nhất trên mọi trình duyệt).
- **Giải pháp chuẩn (100% đồng nhất mọi trình duyệt):**
  - Luôn đặt `gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false)`.
  - Tự định nghĩa UV lật dọc ngay ở quad (`v = 0` là cạnh trên của ảnh, `v = 1` là cạnh dưới):
    ```js
    // Quad strip: (-1,-1) bot-left, (1,-1) bot-right, (-1,1) top-left, (1,1) top-right
    new Float32Array([u0, v1, u1, v1, u0, v0, u1, v0])
    ```
  - Cách này giúp `HTMLImageElement`, `ImageBitmap`, `HTMLVideoElement` và `HTMLCanvasElement` hiển thị cùng một chiều chính xác tuyệt đối.

---

## 3. Chrome tự bóp `requestVideoFrameCallback` khi `<video>` nằm ngoài Viewport

- **Hiện tượng:** Video ẩn dùng để trích xuất 130 frame vào bộ đệm (`position: fixed; left: -10px; top: -10px`) bị Chrome tối ưu hóa offscreen, khiến `requestVideoFrameCallback` chạy chậm hoặc dừng hẳn và không cache đủ frame.
- **Giải pháp:**
  - Đặt phần tử `<video>` ẩn `2×2 px` **nằm bên trong viewport** (`left: 0; top: 0; width: 2px; height: 2px; opacity: 0.001; pointer-events: none; z-index: -1;`).
  - Luôn có vòng `fillMissingFrames()` (seek bù với timeout `1.5s/frame`) sau sự kiện `ended`, kèm LRU `ImageBitmap` cache (gọi `.close()` khi đẩy frame cũ ra để tránh rò rỉ VRAM).

---

## 4. SVG `<textPath>` bỏ qua thuộc tính `dy` — Gây đè chữ 2 dòng cong

- **Hiện tượng:** Hai dòng nhãn cong (`Sidamo · Peach /` và `Jasmine`) nằm chồng khít lên nhau trên cùng một đường cơ sở dù đã set `dy="-12"` và `dy="14"` lên thẻ `<textPath>`.
- **Nguyên nhân:** Trong đặc tả SVG, thuộc tính `dy` **không có tác dụng trên `<textPath>`**, chỉ có tác dụng trên `<text>` hoặc `<tspan>`.
- **Giải pháp:** Tách mỗi dòng cong thành một thẻ `<text>` riêng mang `dy`, chứa `<textPath>` bên trong:
  ```html
  <text id="arcLeftT1" dy="-12"><textPath href="#arcLeftPath" id="arcLeftL1"></textPath></text>
  <text id="arcLeftT2" dy="14"><textPath href="#arcLeftPath" id="arcLeftL2"></textPath></text>
  ```

---

## 5. PBR Metallic Material bị tối đen trong Three.js khi thiếu IBL Environment

- **Hiện tượng:** Các vật thể kim loại (`metalness: 0.75–0.9`) trông gần như đen đặc dù đã đặt 3–4 `DirectionalLight`.
- **Nguyên nhân:** Với PBR `MeshStandardMaterial`, phần diffuse bị nhân với `(1 - metalness)`. Nếu `scene.environment` trống, toàn bộ phản xạ môi trường mặc định là màu đen.
- **Giải pháp:** Luôn gắn `PMREMGenerator` kết hợp `RoomEnvironment` (hoặc studio softbox environment tự dựng) vào `scene.environment` để kim loại, thủy tinh, bao bì mờ có độ chuyển sắc và khối sáng trung thực.

---

## 6. Nén GLB + Nhúng Base64 cho bản Single-File không lỗi CORS

- **Kinh nghiệm:** Hai file GLB gốc nặng tổng cộng **18.7 MB** (`7.72 MB` + `10.98 MB`), tải chậm và dễ gây giật khung hình khi vào Section 2.
- **Giải pháp:** Dùng `@gltf-transform/cli optimize --compress meshopt --texture-compress webp --texture-size 1024`:
  - `bag-raw.glb` (`7.72 MB`) → `bag.glb` (**`302 KB`** — giảm 96%)
  - `cup-raw.glb` (`10.98 MB`) → `cup.glb` (**`265 KB`** — giảm 97.5%)
- Kết hợp nhúng 3 font `.woff2` (`Fraunces`, `Manrope`, `Anton` ~60 KB) + 2 GLB nén dạng base64 trực tiếp vào `index.html` (~896 KB tổng cộng): trang mở gần như tức thì, không phụ thuộc build step, không FOUT font, không lỗi CORS khi mở local.

---

## 7. Quy trình Kiểm thử Trực quan Đa Nhịp (Multi-Beat Visual QA)

- **Bài học cốt lõi:** Không bao giờ chỉ chụp 1 ảnh ở `scrollY = 0` hay chỉ tin vào `consoleErrors: []`. Cả hai lỗi nghiêm trọng nhất (`ImageBitmap` lật ngược và `<textPath>` đè chữ) đều có **0 lỗi console** và chỉ lộ ra khi chụp ảnh từng nhịp chuyển động thực tế!
- **Checklist chụp kiểm thử bắt buộc cho trang Scroll/WebGL:**
  1. Giữa splash (`0.9s`) và lúc bùng vòng (`1.45s`)
  2. Hero sau khi intro kết thúc (`scrollY = 0`)
  3. Nhịp giữa cuộn (`CREMA` outline / close-up)
  4. Nhịp cuối Section 1 (vortex + 3D spoke tags)
  5. Section 2 sau khi landing hoàn tất (`1440×900` & `390×844`)
  6. Đo thêm chỉ số runtime thực (`cachedFrames === 130`, `fontsLoaded`, `horizontalOverflow === false`).

---

## 8. Không để UI "chết" trên giao diện hiển thị & Bẫy `dataset` với chữ số

- Các thành phần hiển thị rõ trên màn hình (nút chuông thông báo, kính lúp tìm kiếm, nút `Sign In`, link điều hướng `Roastery` / `About`, CTA chính `Taste the Spiral`, click vào túi sản phẩm trung tâm) cần có tương tác thật (popover, search nhảy tới sản phẩm 3D, modal đăng nhập, tasting/order drawer + giỏ hàng live) thay vì `preventDefault()` rỗng, để trang web vừa đạt chuẩn nghệ thuật chuyển động vừa là một sản phẩm web hoàn chỉnh.
- **Bẫy DOM `dataset` với dấu gạch ngang trước chữ số:** Theo chuẩn HTML, chỉ `-a`..`-z` mới được chuyển sang camelCase trong `element.dataset`, còn dấu gạch ngang trước chữ số (`data-card-3d`) **giữ nguyên** thành `dataset['card-3d']` chứ không phải `dataset.card3d` (trả `undefined` → `Number(undefined) === NaN`). Luôn dùng `getAttribute('data-card-3d')` hoặc tránh đặt dấu `-` ngay trước chữ số trong tên attribute.

---

## 9. Làm mượt Scroll-Scrubbed Video trên chuột con lăn Windows

- **Hiện tượng:** Lăn chuột con lăn cơ trên Windows (`~100px/nấc`) ở trang chủ có cảm giác khựng / nhảy cóc frame thay vì lướt êm.
- **4 nguyên nhân & cách giải quyết triệt để:**
  1. **Thêm Smooth Scroll Damping (`smoothSc += (targetSc - smoothSc) * (1 - Math.exp(-11 * dt))`):** Nội suy độc lập tần số quét (60Hz/120Hz/144Hz) giúp mỗi nấc con lăn lướt mềm qua từng frame liên tiếp.
  2. **LRU 44 frame + Lookahead Prefetch theo hướng cuộn (±6 frame trước, ±2 frame sau):** Giải mã trước `createImageBitmap` các frame sắp tới để loại bỏ độ trễ decode bất đồng bộ khi cuộn nhanh; giữ độ phân giải capture ở `1280px` để `texImage2D` upload nhanh gần gấp đôi.
  3. **0ms Layout Thrash trong `scroll` listener:** Sự kiện `scroll` chỉ ghi `targetSc = window.scrollY` và gọi `requestTick()`; toàn bộ vẽ WebGL, 3D và `syncActiveNavLink()` chỉ chạy đúng 1 lần mỗi `requestAnimationFrame` và bỏ qua `drawArrays` khi frame & UV không đổi.
  4. **Bỏ qua Pass 1 (`WebGL → 2D drawImage`) khi `streamA <= 0.002`:** Tránh GPU readback thừa suốt 70% đoạn cuộn sau khi dòng rót đã biến mất khỏi thanh navbar.
