# FB Cookie Manager

Chrome Manifest V3 extension for locally managing cookies on `facebook.com`.

## 🇻🇳 HƯỚNG DẪN CÀI ĐẶT

> **Dành cho Google Chrome trên Windows/macOS.** Bản GitHub này cài bằng **Load unpacked**.

### 1. Tải extension

Mở repository:

**https://github.com/nguyenhoa2024/import-cookie-FB**

Bấm **Code → Download ZIP**.

### 2. Giải nén

Giải nén ZIP. Thư mục extension phải chứa trực tiếp file `manifest.json` và thư mục `src`.

### 3. Cài đặt

1. Mở `chrome://extensions`.
2. Bật **Developer mode / Chế độ nhà phát triển**.
3. Chọn **Load unpacked / Tải tiện ích đã giải nén**.
4. Chọn thư mục chứa trực tiếp `manifest.json`.
5. Ghim FB Cookie Manager trên thanh công cụ Chrome.

### 4. Sử dụng

Mở một tab Facebook rồi bấm biểu tượng FB Cookie Manager.

## Features

- Import cookie header hoặc JSON (hoặc chuỗi `uid|pass|cookie|token`).
- **Dọn sạch site-data Facebook (cookie, localStorage, IndexedDB, service worker, cache) trước khi nạp cookie mới** — tránh trộn phiên cũ với session mới (giảm checkpoint/khoá).
- Giữ đúng cờ `HttpOnly` cho cookie phiên (`xs`, `datr`, `fr`, `sb`) và đặt thời hạn sống dài thay vì session-cookie.
- Xem và tìm kiếm cookie trên Facebook.
- Hiện/ẩn giá trị cookie.
- Sao chép hoặc xóa từng cookie.
- Xóa cookie Facebook sau khi xác nhận.
- Export cookie thành JSON.
- Reload tab Facebook sau khi áp dụng cookie thành công.

## Permission rationale

- `cookies`: required to read, create/update, and remove cookies on supported Facebook domains.
- `activeTab`: grants temporary access to the tab where the user invokes the extension, so the extension can identify the active page and reload it after a cookie change.
- `browsingData`: clears the existing Facebook site data (cookies, localStorage, IndexedDB, service workers, cache storage) locally before a new cookie set is imported, so a freshly imported session is not mixed with leftover data from a previous session.
- Facebook host permissions: limit cookie operations to `facebook.com` and its subdomains.

The extension does not request the `storage` permission because the current source code does not use the Chrome Storage API.

## Privacy and security

Cookie values are sensitive authentication data. The current source code processes cookies locally through Chrome APIs and does not include a remote cookie-upload endpoint or analytics SDK. The `browsingData` permission is used only to clear Facebook site data on the user's own device; it does not transmit anything. Exported JSON files are saved to the user's device.

Use only with accounts you own or are authorized to manage. Never share session cookies or exported cookie files.

Privacy policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)

## Updating

Download and extract the new version. Open `chrome://extensions` and press **Reload**. If using a different folder, load the new folder containing `manifest.json`.
