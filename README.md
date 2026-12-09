# MotionAI

AI-powered motion-template studio: scan After Effects templates, generate configs and previews, and render customised motion videos.

Live demo: https://motion-ai-three.vercel.app

## What it is

MotionAI lets you browse a library of motion templates, edit their text, colours and other fields, preview the result, and render a finished video. The backend scans template projects, extracts editable fields, generates AI-assisted configs and previews, and handles rendering and voice sync.

## Stack

- Frontend: React + Vite (`frontend_new`, with an earlier `frontend` version)
- Backend: Node.js + Express (`backend`)
- AI: OpenAI, for config generation and previews

## How to run

```bash
# Backend
cd backend
npm install
cp .env.example .env   # fill in the API keys
npm run dev

# Frontend (in a second terminal)
cd frontend_new
npm install
npm run dev
```

Then open the frontend dev server in a browser and pick a template to customise.
