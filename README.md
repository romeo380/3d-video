# 3D Text Video Maker

Starter Vite + React project that provides a cloud-ready 3D text video maker using three.js + @react-three/fiber.

## What’s included

- Live preview canvas with optional background video
- 3D text controls (size, rotation)
- Canvas capture → WebM recorder (MediaRecorder)
- Notes on converting to MP4 with ffmpeg server-side

## Quick start

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Deployment

This is a frontend-only starter. For production video encoding (MP4) add a backend (Node + ffmpeg) to accept WebM blobs and transcode to MP4, then upload to S3/GCS/CDN.
