# Referrer Control

Chrome extension to always set the `Referer` header to `https://give-stage2.cru.org` for requests from `localhost.cru.org`.

## How it works

A single static [`declarativeNetRequest`](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) rule (`rules.json`) rewrites the header natively.

## Install (unpacked)

1. Open `chrome://extensions`
2. Enable **Developer mode** (top right)
3. Click **Load unpacked** and select this directory

## Verify it works

1. Browse a page on `localhost.cru.org:9000`
2. Open DevTools → Network, reload, click a subresource request
3. Check that its `Referer` header reads `https://give-stage2.cru.org`
