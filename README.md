# MotionAI

MotionAI is a browser-based motion graphics editor backed by Adobe After Effects. It lets someone customize a prepared template without opening After Effects themselves. Template authors decide which text, media, and design controls the browser exposes. A Windows render host applies those edits to the project and produces a downloadable video.

The repository covers the full workflow, from inspecting a source project and choosing editable layers to packaging the final MP4.

## What you can do

| Area | What MotionAI provides |
| --- | --- |
| **Template library** | Browse and search configured projects, inspect previews, and choose a starting point. The repo includes configs for examples such as 3D Slideshow, Digital Decoder, Investigation Board, and Modern QR Code. |
| **Browser editor** | Edit template-defined fields, including text and images. The editor groups fields by scene, shows validation feedback, and includes image crop and upload controls. A template can expose additional design controls through its config. |
| **Template authoring** | Scan an After Effects project to inspect compositions, layers, source media, and expression controls. Review the scan in an interactive wizard and choose the fields to expose in `config.json`. Generate still frames and short clips from rendered output for the template library. |
| **Render pipeline** | Queue a render, apply inputs to a temporary After Effects project, run Adobe's command-line renderer, and process the output with FFmpeg. The worker also supports multi-part jobs and stitching. |
| **Audio and image tools** | Backend routes cover voice processing with Whisper word timestamps and logo overlays. Upload processing includes image preparation and automatic masking. These paths have additional local dependencies. |
| **Job operations** | Poll render status and retrieve finished outputs. The backend includes startup checks, recovery for interrupted jobs, retry handling, cleanup, and admin controls. |

## How the pieces fit together

```mermaid
flowchart LR
    Template["After Effects project and licensed source media"] --> Scan["Template scanner"]
    Scan --> Wizard["Author reviews editable fields"]
    Wizard --> Config["Template config"]
    Config --> Studio["React browser studio"]
    Studio --> API["Express render API"]
    API --> Queue["File-backed job queue"]
    Queue --> Inject["After Effects applies inputs"]
    Inject --> Render["aerender renders the project"]
    Render --> FFmpeg["FFmpeg prepares the MP4"]
    FFmpeg --> Output["Preview or download"]
    Output -->|Generate a library preview| Studio
```

The template config is the contract between the editor and the renderer. It identifies the project and render composition and describes how editable fields map to the underlying project. Adding a compatible template typically starts with its After Effects project and config.

## Run locally

### Prerequisites

- A **Windows render machine** with Node.js and npm. Use **Node.js 22.12+ on a supported LTS line** for the Vite frontend.
- **Adobe After Effects** and its matching **aerender** executable. Install any fonts and plugins required by the templates you add.
- **FFmpeg** and **ffprobe**. Install them in the same directory if you plan to generate template previews.
- A source **`.aep` project** and the footage, fonts, and other assets you have permission to use. The repository contains configs and some supporting files. Supply the source projects separately.
- For optional Python features, install Python with the Windows `py` launcher. Voice timing uses `openai-whisper` and `torch`. Image masking imports `rembg` and Pillow.

### 1. Configure and start the backend

Create `backend/.env`. Substitute the full paths from your machine.

```dotenv
PORT=3001
AE_PATH=C:/path/to/Adobe After Effects/Support Files/AfterFX.com
AERENDER_PATH=C:/path/to/Adobe After Effects/Support Files/aerender.exe
FFMPEG_PATH=C:/path/to/ffmpeg/bin/ffmpeg.exe
ADMIN_TOKEN=replace-with-a-long-random-local-token
```

Keep `backend/.env` private. The render host checks for stale After Effects processes at startup, so close interactive After Effects work before starting it.

```powershell
cd backend
npm ci
npm run dev
```

Check `http://localhost:3001/api/health` before trying a render. If it reports a startup failure, check the executable paths and server logs. Keep port `3001` for the current local frontend, which references that port in both its configuration and browser code.

### 2. Start the web editor

From the repository root, open a second terminal.

```powershell
cd frontend_new
npm ci
npm run dev
```

Open `http://localhost:5174`. Choose a configured template that has a working source project, edit its fields, and start a render. The UI polls the job and links to the output when it is ready.

`npm run lint` checks the frontend. `npm run build` writes its distributable files to `frontend_new/dist`. Serve that build separately if deploying the current UI. The Express server's optional static frontend points to the older frontend build, and the current browser client needs its local API addresses configured for a remote deployment.

## Add an After Effects template

Run the following from `backend` once the environment is configured.

1. Create `templates/<Template Name>/` and add the `.aep` and its companion media. Make sure the project opens and renders in After Effects on the host.
2. Run `node scan_template.js "Template Name"` to inspect the project and emit `scan_result.txt`.
3. Run `node wizard.js "Template Name"`. Open the local URL printed by the wizard, review the proposed editable fields, and save `config.json` in the template folder.
4. Find the template in the browser and render a small test job. Confirm that the supplied values reach the right layers and the final video plays.
5. Run `node generate_previews.js` after you have a rendered MP4. The generator uses available render outputs to create still and short-video previews for the library.

## API overview

| Route | Use |
| --- | --- |
| `GET /api/health` | Check whether the backend and render environment are ready. |
| `GET /api/render/templates` | List templates from the on-disk configs. |
| `POST /api/upload` | Upload source media as multipart field `file`. |
| `DELETE /api/upload/:filename` | Remove an uploaded asset. |
| `POST /api/render/start` | Enqueue a render using `template` and `inputData`. |
| `GET /api/jobs/:id` | Read job status and the output URL when complete. |
| `GET /api/voice/status` | Check voice-processing availability. |
| `POST /api/voice/process` | Submit audio for voice processing and timing. |
| `POST /api/logo-overlay` | Add an uploaded logo to a rendered video. |
| `/outputs/:filename` | Retrieve a generated video. |

## Repository map

| Path | Role |
| --- | --- |
| [`frontend_new/`](frontend_new/) | Current React and Vite editor, including the template browser, fields editor, crop modal, preview, and render controls. |
| [`frontend/vite-project/`](frontend/vite-project/) | Earlier frontend kept in the repository. |
| [`backend/server.js`](backend/server.js) and [`backend/routes/`](backend/routes/) | Express entry point, render and upload APIs, health and job status, and admin routes. |
| [`backend/services/`](backend/services/) | Queue and workers, After Effects injection, aerender, FFmpeg, image and voice processing, and cleanup. |
| [`backend/templates/`](backend/templates/) | Template folders, configs, and available preview or supporting files. |
| [`backend/configs/`](backend/configs/) | Additional configuration examples. The template list reads from `backend/templates/`. |
| [`backend/scan_template.js`](backend/scan_template.js), [`backend/wizard.js`](backend/wizard.js), and [`backend/generate_previews.js`](backend/generate_previews.js) | Template inspection, field selection, and preview generation. |

## Hosting and asset rights

Run the current backend on a trusted render machine. The implementation serves files from local storage and expects desktop After Effects, so a static frontend deployment alone cannot render videos. For shared access, put the service behind authentication, restrict network access to job and output files, and plan how to retain and delete uploads. Use assets, fonts, footage, and After Effects templates you are licensed to use and redistribute.
