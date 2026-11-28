# Antigravity Custom Theme Mod — IDE & Tawa Rust Edition

Mod tùy biến giao diện nền động, màn hình khởi động và hiệu ứng kính mờ **kính chuẩn pixel** cho cả **Antigravity IDE** (Explorer + Code Editor + Terminal + Agent Chat iframe) lẫn bản **Antigravity classic**, chạy hoàn toàn qua **Chrome DevTools Protocol (CDP)** mà không sửa tệp cài đặt gốc (`app.asar`) của ứng dụng.

Phiên bản **IDE & Tawa Rust Edition** dùng hai tệp thực thi native gọn nhẹ (`agy-theme.exe` và `agy-theme-daemon.exe`, ~1–2 MB RAM khi chạy ngầm), không cần Node.js hay Python khi vận hành.

![Demo Antigravity IDE Custom Theme](docs/demo-ide.webp)

<details open>
<summary><b>Xem nhanh ảnh chụp thực tế (IDE &amp; Custom Theme Studio)</b></summary>

| Giao diện Antigravity IDE (Explorer + Editor + Chat đồng bộ) | Bảng Custom Theme Studio (`Dim`, `Folder & Chat`, `Blur`) |
| :---: | :---: |
| ![Antigravity IDE Preview](docs/preview-ide.png) | ![Custom Theme Studio Preview](docs/preview-studio.png) |

</details>

> Phát triển và mở rộng cho **Antigravity IDE** dựa trên mã nguồn gốc từ [antigravity-custom-theme-skill](https://github.com/giakiet22102006/antigravity-custom-theme-skill) (giấy phép MIT).

---

## Điểm mới ở bản Mod cho Antigravity IDE

- **Phủ trọn cửa sổ Antigravity IDE (`workbench.html` + OOPIF `extensionView`):** Đồng bộ hình nền / video sống giữa **Titlebar**, **Explorer (Folder)**, **Code Editor**, **Terminal canvas**, **Statusbar** và khung **Agent Chat** lồng iframe qua relay `agySyncIdeLayout` theo tọa độ thực và timestamp đồng bộ — không bị lệch khung hay nền đen đè phía sau khung Chat.
- **Thanh chỉnh riêng `Folder & Chat` (`0%` – `92%`):** Điều chỉnh độ trong suốt / phủ mờ của **Explorer Sidebar**, **Titlebar** và khung **Agent Chat** độc lập hoàn toàn với thanh **`Dim`** (độ tối nền Code Editor & Terminal).
- **Kính mờ đồng bộ (`Blur` `0px` – `16px`):** Làm mờ mượt Titlebar + Explorer + khung Chat bằng offscreen canvas & GPU layer riêng, vẫn giữ code trong Editor sắc nét và tuân thủ **0 `:has()`** + **0 rule `backdrop-filter: blur(...)`** trên DOM chính.
- **Sửa các vùng tối thừa trong IDE:** Tự động ẩn thanh Minimap đen dọc bên phải Editor, giữ nền dòng code ghim (`sticky-widget`) dễ đọc và làm trong suốt thanh tiêu đề / tab / terminal.
- **Quản lý binding bền vững khi tải / hot-reload:** Tự động gắn lại `Runtime.addBinding` (`agySaveThemeConfig`, `agyRequestLazyModule`, `agySyncIdeLayout`) khi frame nạp xong hoặc điều hướng để mọi thay đổi trong **Custom Theme Studio** luôn lưu tức thì vào `theme_config.json` và đồng bộ giữa các cửa sổ.

---

## Tính năng chính

- **4 preset cài sẵn:** `Gemini-chan Live` (`wallpapergeminichan.mp4`), `Furina Live` (`furina-bg.mp4`), `WLOP Cosmic` và `Midnight Obsidian`.
- **Chế độ Ảnh tĩnh & Video động tách biệt:** Tải ảnh (tự nén WebP) hoặc video `.mp4` / `.webm` / `.mov` riêng từ máy, lưu lịch sử đã tải, xem trước và xóa trực tiếp từng tệp.
- **3 thanh chỉnh độ trong & mờ độc lập trong Studio:**
  - `Dim` (`15%` – `92%`): Độ tối nền Code Editor & Terminal để code dễ đọc.
  - `Folder & Chat` (`0%` – `92%`): Độ trong / phủ mờ riêng của Folder Sidebar, Titlebar và khung Chat (`0%` = trong suốt hoàn toàn, mặc định `24%`).
  - `Blur` (`0px` – `16px`): Độ mờ kính cho Titlebar, Folder Sidebar và Chat.
- **Màn hình khởi động (Boot Intro) & Sketch Reveal:** Hiệu ứng Starfield kèm 4 đoạn voice Arisu-Tawa + hiệu ứng vẽ nét loang màu từ khung hình nền hiện tại.
- **Voice báo xong Task & Câu chào Custom:** Phát ngẫu nhiên âm thanh (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`) khi Agent hoàn tất tác vụ; đổi câu chào trên màn hình trống bằng bộ font Mali đóng gói ngoại tuyến.
- **Tùy biến Chat & Export/Import JSON:** Đổi kiểu khung nhập (`Synced Ornament`, `Amber Gold Double`, `Crystal Glass`, `Minimal Clean`), bong bóng chat, avatar User/Agent, sao lưu hoặc chia sẻ cấu hình nhanh dạng JSON.

---

## Yêu cầu hệ thống

1. **Antigravity / Antigravity IDE** chạy với cờ gỡ lỗi từ xa `--remote-debugging-port=0` (lệnh `install` tự động dò và thêm cờ này vào các shortcut trên Start Menu / Desktop / Taskbar cho bạn).
2. **Chạy trực tiếp trên Windows (không cần cài Rust/Node/Python):** Tải gói release kèm sẵn `target/release/agy-theme.exe` + `target/release/agy-theme-daemon.exe` hoặc tự biên dịch bằng Rust toolchain (`cargo` / `rustc`).

---

## Hướng dẫn cài đặt & sử dụng

### Cách 1: Cài nhanh trên Windows (từ Release hoặc có sẵn Rust)

1. Giải nén thư mục dự án (nếu tải zip từ GitHub Release thì giải nén giữ nguyên `target\release\agy-theme.exe` và `target\release\agy-theme-daemon.exe` vào đúng thư mục gốc repo).
2. Chạy cài đặt tự động bằng launcher hoặc PowerShell tại thư mục gốc:

```powershell
.\agy-theme.bat install
```

Hoặc:

```powershell
powershell -ExecutionPolicy Bypass -File ".\scripts\install-win.ps1"
```

> Lệnh `install` sẽ:
> - Tự build `dist/theme_payload.js` (nếu chưa có).
> - Tự gắn `--remote-debugging-port=0` vào shortcut Antigravity / Antigravity IDE (nếu thiếu).
> - Đăng ký Windows Scheduled Task `AntigravityCustomTheme` để tự chạy ngầm `agy-theme-daemon.exe` mỗi khi đăng nhập (và khởi chạy daemon ngay lập tức).

3. **Khởi động lại Antigravity IDE hoàn toàn** (đóng hẳn cửa sổ IDE rồi mở lại từ shortcut đã patch) để cổng CDP (`DevToolsActivePort`) kích hoạt.
4. **(Khuyên dùng cho Antigravity IDE)** Thêm 2 dòng sau vào `settings.json` của IDE (`Ctrl+,` → Open User Settings JSON, thường ở `%APPDATA%\Antigravity IDE\User\settings.json`) để cụm nút `— ▢ ×` ở góc trên bên phải trong suốt khớp nền Titlebar và tắt minimap:

```json
{
  "editor.minimap.enabled": false,
  "window.controlsStyle": "custom"
}
```

### Cách 2: Tự build từ mã nguồn (Rust)

Yêu cầu đã cài Rust (`cargo`, `rustc` — bản ổn định Windows MSVC hoặc GNU/MinGW):

```powershell
# 1. Biên dịch binary CLI + Daemon tối ưu dung lượng (strip + LTO)
cargo build --release

# 2. Chạy kiểm tra đơn vị & tích hợp (20 tests)
cargo test

# 3. Đóng gói payload JS (dist/theme_payload.js + studio/boot/reveal.js)
.\target\release\agy-theme.exe build

# 4. Cài autostart và bật daemon nền
.\target\release\agy-theme.exe install
```

### Trên macOS / Linux

```bash
cargo build --release
./target/release/agy-theme build
bash scripts/install-unix.sh
```

Hỗ trợ `install` (LaunchAgent trên macOS / `systemd --user` trên Linux), `--foreground`, `stop`, `status` và `uninstall`.

---

## Cách dùng giao diện Studio trong IDE

1. Bấm nút **Custom theme** ở góc phải thanh Titlebar (hoặc nút trong Sidebar / Settings).
2. Trong bảng **Custom Theme Studio**:
   - Kéo **`Dim`** để chỉnh độ tối vùng code trong Code Editor & Terminal.
   - Kéo **`Folder & Chat`** để tăng/giảm độ mờ tối của Explorer Sidebar, Titlebar và khung Agent Chat (`0%` = nhìn xuyên nền rõ nhất, `24%` = dịu vừa mắt, `45%+` = tăng tương phản chữ khi nền sáng).
   - Kéo **`Blur`** để chỉnh độ nhòe kính cho Titlebar, Explorer và Chat.
   - Chọn preset ở mục **Theme** / **User Chat Bubble** / **Agent Input Box Style** hoặc nhấn **Chọn Ảnh / Video** để dùng nền riêng.
   - Dùng **Export JSON** / **Import JSON** để sao lưu config hoặc **Reset** để đưa về mặc định (`Dim 69%`, `Folder & Chat 24%`, `Blur 3px`).

---

## Các lệnh CLI thường dùng

```powershell
# Kiểm tra daemon nền, mức RAM và cổng CDP đang bám
.\target\release\agy-theme.exe status

# Kiểm tra live trên mọi cửa sổ Antigravity / IDE đang mở (báo PASS, 0 live blur, 0 :has())
.\target\release\agy-theme.exe verify

# Xem danh sách preset trong themes/themes.json
.\target\release\agy-theme.exe themes

# Build lại payload & tự hot-reload lên IDE đang mở (không cần tắt IDE)
.\target\release\agy-theme.exe build

# Chế độ dev tự động rebuild khi sửa engine/*.js hoặc themes/themes.json
.\target\release\agy-theme.exe install --watch-themes

# Tạm dừng daemon ngầm
.\target\release\agy-theme.exe stop

# Gỡ autostart, dừng daemon và trả giao diện Antigravity về nguyên bản
.\target\release\agy-theme.exe uninstall
```

---

## Cấu trúc thư mục

```text
.
├── src/
│   ├── lib.rs                 # Thư viện agy_theme và helper UTC timestamp
│   ├── main.rs                # CLI agy-theme (build, daemon, start, stop, status, install, uninstall, verify, themes)
│   ├── bin/daemon.rs          # Binary chạy ngầm agy-theme-daemon
│   ├── builder.rs             # Trình biên dịch Lazy HTTP payload -> dist/theme_payload.js + lazy modules
│   ├── media.rs               # HTTP Media Server thuần std::net (Range 206, upload MD5 64 KiB, delete_media)
│   ├── daemon.rs              # Quản lý CDP sessions, đồng bộ config/layout IDE (workbench <-> extensionView)
│   ├── cdp.rs                 # Đọc DevToolsActivePort, lọc page IDE/Antigravity, evaluate & verify_live
│   ├── ws.rs                  # RFC 6455 WebSocket client thuần Rust
│   ├── config.rs              # Lưu atomic theme_config.json và log daemon
│   ├── installer.rs           # Tự patch shortcut CDP, cài/gỡ Task Scheduler / LaunchAgent / systemd
│   ├── md5.rs                 # RFC 1321 MD5 streaming 64 KiB
│   ├── paths.rs               # Dò root repo, DevToolsActivePort và sibling binaries
│   └── sys.rs                 # Win32 / Unix PID, memory stats, working-set trim
├── tests/
│   └── integration_tests.rs   # 6 integration test (CLI, builder, HTTP media, CDP, config/MD5)
├── engine/
│   ├── core.js                # Runtime chính (workbench + extensionView layout sync, 0 :has(), 0 live blur)
│   ├── studio.js              # Giao diện Custom Theme Studio (tải lazy theo nhu cầu)
│   ├── boot.js                # Boot Intro Starfield + Arisu-Tawa Voice (tải lazy)
│   └── reveal.js              # Hiệu ứng vẽ nét loang màu Sketch Reveal (tải lazy)
├── scripts/
│   ├── install-win.ps1        # Script cài nhanh trên Windows
│   └── install-unix.sh        # Script cài nhanh trên macOS / Linux
├── themes/
│   ├── themes.json            # Khai báo 4 preset mặc định
│   ├── assets/                # Video, poster, phông chữ Mali WOFF2 và voice mặc định
│   └── user_media/            # Tệp người dùng tải lên (gitignored, giữ lại 1 file voice mẫu)
├── docs/
│   ├── demo-ide.webp          # Demo động quay trực tiếp từ Antigravity IDE
│   ├── preview-ide.png        # Ảnh minh họa Explorer + Editor + Chat đồng bộ
│   └── preview-studio.png     # Ảnh minh họa Custom Theme Studio (Dim / Folder & Chat / Blur)
├── references/
│   └── theme-schema.md        # Đặc tả schema themes.json
├── agy-theme.bat              # Launcher & menu tương tác trên Windows
├── Cargo.toml                 # Crate config (opt-level="s", LTO, strip)
└── LICENSE                    # Giấy phép MIT
```

---

## Giấy phép

Phát hành theo giấy phép **MIT** — xem chi tiết trong tệp [LICENSE](LICENSE).
