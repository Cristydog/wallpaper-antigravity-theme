---
name: dark-glass-wallpaper-theme
description: >-
  Tạo và cài đặt theme Dark Glass kèm wallpaper cho Antigravity theo đúng gu cá nhân
  của người dùng (chữ trắng sáng trên nền kính tối trong suốt, hình nền phủ đều toàn
  khung Chat ở mức dịu mắt dễ đọc, Home sáng rõ 100%). Dùng khi người dùng gửi ảnh
  và yêu cầu làm theme / cài wallpaper cho Antigravity.
---

# Dark Glass Wallpaper Theme (Gu cá nhân)

Skill này ghi lại công thức chuẩn để tạo theme giao diện tối trong suốt (Dark Glass) kèm hình nền cho Antigravity trên máy người dùng (**Asus OLED 14 — `2880 × 1800`, tỷ lệ `16:10`**).

## 1. Chuẩn bị & Kiểm tra ảnh Wallpaper

- **Hướng ảnh & Độ phân giải:** Ưu tiên ảnh **khổ ngang** tỷ lệ `16:10` (chuẩn `2880 × 1800`, tối thiểu `1920 × 1200`) để không bị phóng to/mờ khi hiển thị full màn hình (`object-cover`). Nếu người dùng gửi ảnh dọc và yêu cầu lật ngang, xoay ảnh sang `16:10` / `16:9` trước khi gắn vào theme.
- **Định dạng & Dung lượng:** `.jpg`, `.jpeg`, `.png`, hoặc `.webp` (`<= 4 MiB`). Không làm ảnh động trừ khi người dùng yêu cầu rõ.
- **Xử lý logo / watermark:** Nếu ảnh có logo nhỏ ở góc (ví dụ góc dưới phải), tự động xóa sạch logo bằng cách nội suy nền xung quanh trước khi lưu vào `assets/`.

## 2. Công thức Màu & Kính trong suốt (`themes/<id>.json`)

Luôn dùng **`"mode": "dark"`** với các thông số chuẩn sau (chỉnh mã hex `background`, `primary`, `cardBorder`, `syntax` theo tông màu chủ đạo của ảnh):

- **Chữ & Nền gốc:**
  - `background`: Tông tối sâu lấy theo ảnh (ví dụ `#08111e`, `#060c0b`).
  - `foreground`: Trắng sáng độ tương phản cao (`#f0f7ff`).
  - `primary`: Màu nhấn nổi bật nhất trong ảnh; `primaryForeground` tối/sáng tương phản `>= 4.5:1`.
  - `codeForeground`: Màu sáng dịu hài hòa với `primary` (ví dụ `#a5d8ff`).
- **Hiệu ứng kính trong suốt (`#rrggbbaa`):**
  - `sidebar`: Nền tối mờ ~38% opacity (ví dụ `#07101c60`).
  - `card`: Nền tối mờ ~36% opacity (ví dụ `#0b17285c`).
  - `border` / `cardBorder`: Viền mảnh bán trong suốt (`~15%–27%` opacity).
  - `*Strong`: Phiên bản đậm hơn (`~85%` opacity, ví dụ `#07101cd9`, `#0b1728d9`) phòng khi bật Strong contrast.

## 3. Quy tắc hiển thị Wallpaper (Quan trọng)

- **Màn hình Home (`wallpapers.home`):** `opacity: 1` (sáng rõ 100%).
- **Màn hình Chat (`wallpapers.chat`):**
  - Đặt **`opacity: 0.35`** (có thể tăng nhẹ lên `0.40` nếu ảnh gốc rất tối) để phủ tối **đồng đều toàn bộ màn hình Chat** trên nền `background` tối.
  - **KHÔNG** dùng `wallpapers.chatColumn` (không tạo khung/cột che riêng vùng đọc chữ ở giữa).

```json
"wallpapers": {
  "home": {
    "src": "assets/<wallpaper>.jpg",
    "rendering": "auto",
    "opacity": 1
  },
  "chat": {
    "src": "assets/<wallpaper>.jpg",
    "rendering": "auto",
    "opacity": 0.35
  }
}
```

## 4. Đóng gói & Hướng dẫn áp dụng

1. Lưu plugin tại `~/.gemini/config/plugins/<theme-id>/`:
   - `plugin.json` (`name`, `description`)
   - `themes/<theme-id>.json`
   - `assets/<wallpaper>.jpg`
2. Sau khi tạo xong, luôn gửi link `[<Display Name>](customization://<theme-id>)` và hướng dẫn người dùng bấm **Apply** ở mục **Themes** (hoặc chọn trong **Settings > Appearance > Preset**).
