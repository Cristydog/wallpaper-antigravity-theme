# Wallpaper Antigravity Theme

Bộ sưu tập **Dark Glass UI Themes** (kính tối trong suốt + wallpaper) và **Skill cá nhân** dành cho Google Antigravity.

## Nội dung repo

- **`skills/dark-glass-wallpaper-theme/SKILL.md`** — Skill hướng dẫn AI tự động tạo theme Dark Glass kèm wallpaper chuẩn độ phân giải (chữ trắng sáng trên nền kính tối trong suốt, hình nền phủ đều toàn khung Chat `opacity: 0.35`, Home sáng rõ `100%`).
- **`plugins/ayaka-frost-glass/`** — Theme **Ayaka Frost Glass** (Dark Glass, tông xanh băng, ảnh `2000×1250`).
- **`plugins/zoro-rain-glass/`** — Theme **Zoro Rain Glass** (Dark Glass, tông xanh ngọc lục bảo).

## Cách cài đặt nhanh (Windows PowerShell)

```powershell
git clone https://github.com/Cristydog/wallpaper-antigravity-theme.git
cd wallpaper-antigravity-theme

# Cài Skill
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\dark-glass-wallpaper-theme" "$env:USERPROFILE\.gemini\config\skills\"

# Cài Theme Plugins
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
Copy-Item -Recurse -Force ".\plugins\ayaka-frost-glass" "$env:USERPROFILE\.gemini\config\plugins\"
Copy-Item -Recurse -Force ".\plugins\zoro-rain-glass" "$env:USERPROFILE\.gemini\config\plugins\"
```

Sau khi copy xong, mở Antigravity vào **Settings > Appearance > Preset** (hoặc trang Plugins) và nhấn **Apply** theme bạn muốn dùng.
