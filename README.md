# Capsule Clone

This repository contains a Vite + React frontend app in `frontend/`.

## Local development

```bash
cd frontend
npm ci
npm run dev
```

## Production build

```bash
cd frontend
npm ci
npm run build
```

## Vercel deployment

The repository is configured for Vercel using root `vercel.json`:

- Installs dependencies from `frontend/`
- Builds from `frontend/`
- Publishes `frontend/dist`
- Rewrites unknown routes to `index.html` for SPA routing
