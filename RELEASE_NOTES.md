# KefayPay JU — Modern Open Payments 7.4.0 update

## Changes
- Replaced the unavailable `@interledger/open-payments` `^8.3.0` dependency with the explicitly published `7.4.0` release.
- Fixed QR camera initialization so the video element is mounted before ZXing attaches to it.
- Added camera permission / HTTPS guidance and a clearer error message.
- Kept QR scanning review-first: scanning fills the payment form but never submits a payment automatically.
- Updated the visual canvas to the pale mint and blue-grey style in the supplied screenshots, with white panels and teal accents.
- Kept language and appearance controls on the dashboard home page only.
- Updated README with install, camera, deployment, and Open Payments demo limitations.

## Install
Run these commands from the extracted project root:

```bash
npm install
npm run dev
```

Use `http://localhost:5173` locally. Camera access works on localhost and HTTPS origins; on Render/Vercel use the deployed HTTPS URL and allow camera permission.

## Open Payments status
The SDK dependency is pinned to 7.4.0. This package does not claim to make live transfers: a genuine transfer still needs an Open Payments-enabled wallet provider, wallet and key configuration, GNAP grants, consent/redirect handling, quote creation, and outgoing-payment creation. The included payment endpoint remains demo-only.
