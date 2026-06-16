# devX · Video Downloader — Frontend

React (Vite) frontend for the devX video downloader. The backend lives at
[youtube-backend](https://github.com/ABHINAY2025/youtube-backend) and is
deployed as a Hugging Face Docker Space.

## Develop

```bash
npm install
npm run dev          # http://localhost:5173 (proxies /api -> localhost:7860)
```

## Build

```bash
npm run build        # outputs to dist/
```

## Deploy standalone (e.g. Vercel / Netlify)

The backend already serves this build in the monolith deploy. To host the
frontend separately, set the backend URL at build time:

```bash
# .env
VITE_API_BASE=https://marripelli-youtube-backend.hf.space
```

Then `npm run build` and deploy `dist/`. The backend has CORS enabled.
