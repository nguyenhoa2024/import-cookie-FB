# FB Cookie Manager

Chrome Manifest V3 extension for locally managing cookies on `facebook.com`.
Cài **không qua Chrome Web Store** (Load unpacked / self-host).

## 🇻🇳 HƯỚNG DẪN CÀI ĐẶT (KHÔNG QUA CHROME WEB STORE)

> Dùng cho Google Chrome / Edge / Brave (nhân Chromium) trên Windows/macOS.

### Cách 1 — Load unpacked (nhanh nhất, khuyến nghị)

1. Tải code: **Code → Download ZIP** (hoặc `git clone https://github.com/nguyenhoa2024/import-cookie-FB.git`).
2. Giải nén vào **một thư mục cố định** — **không xoá / không di chuyển** sau khi cài, vì Chrome nạp trực tiếp từ đó. Thư mục phải chứa trực tiếp `manifest.json` và thư mục `src`.
3. Mở `chrome://extensions`.
4. Bật **Developer mode / Chế độ nhà phát triển** (góc phải trên).
5. Bấm **Load unpacked / Tải tiện ích đã giải nén** → chọn thư mục chứa `manifest.json`.
6. Ghim extension lên thanh công cụ.
7. Mở tab **facebook.com** rồi bấm icon để dùng.

**Lưu ý:**
- Mỗi lần mở Chrome có thể hiện popup *"Tắt tiện ích ở chế độ nhà phát triển"* → bấm **Giữ lại / Cancel**, extension vẫn chạy. Muốn tắt hẳn popup → xem **Cách 3**.
- Sau khi cập nhật code: vào `chrome://extensions` bấm **Reload** ở ô extension.

### Cách 2 — Đóng gói `.crx`

1. `chrome://extensions` → **Pack extension**.
2. *Root directory* = thư mục chứa `manifest.json` → **Pack**.
3. Chrome tạo `import-cookie-FB.crx` + `import-cookie-FB.pem`. **Giữ file `.pem`** để các lần update sau ra cùng extension ID.

> Kéo `.crx` vào Chrome thường sẽ bị chặn *"chỉ cài được từ Chrome Web Store"*. `.crx` chỉ dùng kèm chính sách ở **Cách 3**.

### Cách 3 — Ép cài qua Group Policy / Registry (nhiều máy, bỏ hẳn nag)

Dùng khi deploy nhiều máy và muốn Chrome tự cài, không hiện cảnh báo developer mode.

1. Self-host `import-cookie-FB.crx` + một file `update.xml` (chứa extension ID + link `.crx`) trên web nội bộ của bạn.
2. Trên máy đích, thêm registry (chạy `.reg` với quyền admin):

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\ExtensionInstallForcelist]
"1"="<EXTENSION_ID>;https://<server-cua-ban>/update.xml"
```

3. Khởi động lại Chrome → extension tự cài và không bị tắt.

> Muốn ID cố định giữa các máy: thêm trường `"key"` (public key base64) vào `manifest.json`, hoặc luôn đóng gói bằng cùng một `.pem`.

## Features

- Import cookie header hoặc JSON (hoặc chuỗi `uid|pass|cookie|token`).
- Dọn sạch site-data Facebook (cookie, localStorage, IndexedDB, service worker, cache) trước khi nạp cookie mới — tránh trộn phiên cũ với session mới.
- Giữ đúng cờ `HttpOnly` cho cookie phiên (`xs`, `datr`, `fr`, `sb`) và đặt thời hạn sống dài thay vì session-cookie.
- Xem, tìm kiếm, hiện/ẩn, sao chép, xóa từng cookie.
- Export cookie thành JSON.
- Reload tab Facebook sau khi áp dụng cookie thành công.

## Permission rationale

- `cookies`: read, create/update, and remove cookies on supported Facebook domains.
- `activeTab`: identify the active tab the user invokes the extension on, and reload it after a cookie change.
- `browsingData`: clear existing Facebook site data (cookies, localStorage, IndexedDB, service workers, cache storage) locally, scoped to Facebook origins, before importing a new cookie set.
- Facebook host permissions: limit cookie operations to `facebook.com` and its subdomains.

The extension does not request the `storage` permission because the current source code does not use the Chrome Storage API.

## Privacy and security

Cookie values are sensitive authentication data. The source code processes cookies locally through Chrome APIs and does not include a remote cookie-upload endpoint or analytics SDK. The `browsingData` permission is used only to clear Facebook site data on the user's own device; it does not transmit anything. Exported JSON files are saved to the user's device.

Use only with accounts you own or are authorized to manage. Never share session cookies or exported cookie files.

Privacy policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)

## Updating

- **Load unpacked:** giải nén bản mới (ghi đè), vào `chrome://extensions` bấm **Reload**.
- **Self-host (Cách 3):** đóng gói `.crx` mới bằng đúng `.pem`, tăng `version` trong `manifest.json`, cập nhật `update.xml` → Chrome tự cập nhật.
