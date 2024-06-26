# Safer first dates start with a check

![license](https://img.shields.io/badge/license-MIT-green)

Our checklist before meeting someone from an app, including a photo check. This repo is a React component for readers of an online dating safety blog, with the face search widget and ai and deepfake detector widget on the page.

> Written for a real page, kept deliberately small.

## Setup

1. `npm install`
2. Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
3. `npm run dev`

```bash
npm run dev
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

`FaceSeekWidget` appends the provider's script tag to a div inside an effect and cleans up on unmount, so it plays well with route changes. The attribution line is rendered by the component, not left to you.

## Good to know

- React StrictMode mounts effects twice in development; the cleanup removes the first script so you do not get two widgets.
- The component does nothing during server rendering; use it in client-only code.

Use photos you were sent by the match, and keep the check to your own safety.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Lazy-load when scrolled into view
- TypeScript types
- A prop to hide the caption on pages that already credit FaceSeek

## See also

FaceOnLive runs a hosted face search at https://faceonlive.com/face-search-online/ if you want a ready-made service.

## License

MIT
