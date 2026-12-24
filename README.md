# TrueBites

A web app for finding places to eat in Melaka and planning a route to them. Restaurant entries can come from food videos: an AI pipeline drafts the details and an admin checks them before they are published. Team coursework by six students at TAR UMT.

**Live demo:** [true-bites-eta.vercel.app](https://true-bites-eta.vercel.app). The backend runs on a free plan, so the first load can be slow.

This is my mirror of the [team repository](https://github.com/TanZhengYang0912/TrueBites). The code is synced from there daily; this page is my own summary. See the team repository for everyone's work.

## What it does

- Map of restaurants sorted by distance, with routes, travel time and multi-stop trips
- Reviews with photos, helpful votes, and saved folders
- Community suggestions for new restaurants or food creators
- Admin area for restaurants, reviews, users, suggestions and AI jobs

## My part

- **Video to draft pipeline:** takes a TikTok or YouTube link, downloads the audio, transcribes it, and pulls out the restaurant's details. Nothing is published until an admin approves it.
- **Community suggestions:** the submission form, the admin review queue and batch actions.

## How it is built

| Part | Technology |
|---|---|
| Front end | React 18, Vite, Tailwind CSS, Google Maps |
| Back end | Node.js, Express |
| Data and sign-in | Supabase (PostgreSQL) |
| Video pipeline | yt-dlp, ffmpeg, and Groq for transcription and extraction |
| Hosting | Vercel (front end), Render (back end) |

Admin routes check the caller's role on the server. Service keys stay in the back end and are never sent to the browser.

## Run it

Needs Node.js 24, plus your own Supabase project and Google Maps and Groq keys. The repository does not include the full database schema: `supabase/migrations/` only covers later changes, so a new project also needs the base tables from the team.

```bash
git clone https://github.com/chunjie0213-ai/TrueBites.git
cd TrueBites
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Fill in both files. Each variable is explained there. Never put `SUPABASE_SERVICE_KEY`, `GOOGLE_API_KEY` or `GROQ_API_KEY` in a variable that starts with `VITE_`, because those are visible to everyone in the browser.

```bash
# Terminal 1: http://localhost:4000
npm ci --prefix backend
npm run dev --prefix backend

# Terminal 2: http://localhost:5173
npm ci --prefix frontend
npm run dev --prefix frontend
```

### Tests

These need no keys or online services:

```bash
npm ci --prefix backend --ignore-scripts
npm test --prefix backend
npm ci --prefix frontend
npm run test:unit --prefix frontend
npm run build --prefix frontend
```

## Limits

A student project. AI-extracted details can be wrong, which is why a person reviews them. Only process videos you are allowed to use, and follow the video platform's terms. Restaurant details may be out of date.
