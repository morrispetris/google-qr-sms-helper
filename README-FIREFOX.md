# Firefox port — google-qr-sms-helper

Unofficial Firefox port of https://github.com/havenicec/google-qr-sms-helper (v1.1.0 → this port v1.1.1).
All upstream logic is unchanged except the Firefox blockers below.

## What was changed

1. **QR decoding** — Firefox has no `BarcodeDetector`. Bundled `jsQR.js`
   (jsQR 1.4.0, Apache-2.0, https://github.com/cozmo/jsQR) is loaded before
   `content.js` and used when `BarcodeDetector` is absent, with
   `inversionAttempts: "attemptBoth"`. The Chromium path is kept as-is.
   Verified locally: jsQR decodes a generated `https://g.co/verify/...` QR.
2. **Manifest** — added
   `browser_specific_settings.gecko.id` (`google-qr-sms-helper@havenicec.firefox-port`)
   and `strict_min_version: "128.0"` (128 is the first Firefox with
   `world: "MAIN"` content scripts; `declarativeNetRequest` needs 113+).
   Background is declared both ways: `service_worker` (Chrome) and
   `scripts` (Firefox event page) — each browser ignores the other key.
3. **API namespace** — `content.js` / `background.js` now prefer the
   promise-based `browser.*` namespace when present and fall back to
   `chrome.*`; the DNR rule-setup promise rejection is swallowed so a
   duplicate-rule race on startup doesn't kill the background page.

Nothing else changed: the iPad Mini UA rules (`declarativeNetRequest`
modifyHeaders), the `[3,null,4]` RPC flow in `background.js`, and
`ua_spoof.js` are upstream originals.

## Requirements

- Firefox **128 or newer** (release, ESR 128, Developer Edition or Nightly).

## Install (temporary — lasts until Firefox restarts)

1. Unzip `google-qr-sms-helper-firefox.zip` (or use this folder as-is).
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and select `manifest.json` inside the folder
   (or select the .zip itself).
4. Use it exactly as the upstream README describes: open
   https://console.cloud.google.com/ , trigger Cloud Shell → Verify, then on
   the QR page click **⚡ 一键降级到短信选择框** in the floating panel.

## Install (permanent)

Release Firefox only accepts signed add-ons. Options:

- Submit the .zip for signing at https://addons.mozilla.org/developers/
  (unlisted/self-distribution signing is enough), install the signed .xpi it
  returns; or
- Use Firefox Developer Edition / Nightly / ESR and set
  `xpinstall.signatures.required` to `false` in `about:config`, then install
  the .zip/.xpi from `about:addons` → ⚙ → Install Add-on From File.

## Known limits / not tested here

- Built and lint-checked (`web-ext lint`) in a headless Linux VM with no
  Firefox and no Google account, so the live Google verification flow itself
  has **not** been run end-to-end in Firefox. If Google serves the QR as a
  shadow-DOM / cross-origin element that `drawImage` can't read, the existing
  upstream fallbacks (regex over page text / HTML for the
  `devicephoneverification/begin` URL) still apply.
- Temporary add-ons are removed when Firefox closes — reload via
  `about:debugging` after a restart, or use the permanent route above.
