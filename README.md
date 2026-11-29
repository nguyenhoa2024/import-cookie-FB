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

- Import cookie header hoặc JSON.
- Xem và tìm kiếm cookie trên Facebook.
- Hiện/ẩn giá trị cookie.
- Sao chép hoặc xóa từng cookie.
- Xóa cookie Facebook sau khi xác nhận.
- Export cookie thành JSON.
- Reload tab Facebook sau khi áp dụng cookie.

## Permission rationale

- `cookies`: required to read, create/update, and remove cookies on supported Facebook domains.
- `activeTab`: grants temporary access to the tab where the user invokes the extension, so the extension can identify the active page and reload it after a cookie change.
- Facebook host permissions: limit cookie operations to `facebook.com` and its subdomains.

The extension does not request the `storage` permission because the current source code does not use the Chrome Storage API.

## Privacy and security

Cookie values are sensitive authentication data. The current source code processes cookies locally through Chrome APIs and does not include a remote cookie-upload endpoint or analytics SDK. Exported JSON files are saved to the user's device.

Use only with accounts you own or are authorized to manage. Never share session cookies or exported cookie files.

Privacy policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)

## Updating

Download and extract the new version. Open `chrome://extensions` and press **Reload**. If using a different folder, load the new folder containing `manifest.json`.
