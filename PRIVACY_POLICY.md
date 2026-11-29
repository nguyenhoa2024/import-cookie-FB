# FB Cookie Manager Privacy Policy

Last updated: 2026-11-29

FB Cookie Manager is a Chrome extension for managing Facebook cookies in the user's browser.

## Information the extension handles

When the user opens the extension on a Facebook tab, it reads cookie data associated with the Facebook page so it can display and manage those cookies. When the user explicitly imports cookie data, the extension can create or update Facebook cookies. The user can also choose to copy cookie values, delete cookies, or export the displayed cookie data as a JSON file.

Cookies may contain authentication and session information. They are sensitive data.

## Local processing

Cookie operations are performed through the Chrome Cookies API in the user's browser. The extension's current source code does not contain a remote upload endpoint, analytics SDK, or code that sends cookie values to a developer-controlled server.

Exporting creates a JSON file on the user's device. The user controls where that file is saved and whether it is shared.

## Permissions

- `cookies`: read, create/update, and remove cookies on the supported Facebook domains.
- `activeTab`: identify and reload the tab on which the user invoked the extension.
- Facebook host permissions: restrict cookie access to `facebook.com` and its subdomains.

## Data sharing and retention

The extension does not intentionally transmit cookie data to the developer or third parties. It does not maintain a developer-side database of cookie values. Exported files remain under the user's control.

## User responsibilities

Use the extension only with accounts you own or are authorized to manage. Do not share cookie values or exported cookie files. Anyone who obtains a valid session cookie may be able to access the associated account.

## Changes and contact

This policy may be updated when the extension's functionality or data practices change. For questions, contact the repository owner through:

https://github.com/nguyenhoa2024/import-cookie-FB
