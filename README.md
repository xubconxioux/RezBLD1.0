# Resume Builder

AI-powered resume builder with voice input, version control, timeline visualization, and CV export.

## Development

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Build

```bash
npm run build
npm run preview   # preview the production build locally
```

---

## How to deploy on Vercel

### Option A — Vercel CLI (fastest)

```bash
npm install -g vercel
vercel login
vercel --prod
```

Accept all defaults. Vercel auto-detects Vite and uses the `vercel.json` settings already in this repo.

### Option B — Vercel Dashboard

1. Push this folder to a GitHub/GitLab/Bitbucket repository.
2. Go to https://vercel.com/new and import the repo.
3. Framework preset: **Vite** (auto-detected).
4. Build command: `npm run build` (pre-filled).
5. Output directory: `dist` (pre-filled).
6. Click **Deploy**.

No environment variables are required — the Anthropic API is called directly from the browser using the `anthropic-dangerous-direct-browser-access` header (see Known Issues below).

---

## Known issues still remaining

### 1. Anthropic API key is client-side exposed
`extractVoiceIntent`, `callClaude`, and `callGuide` all call `https://api.anthropic.com/v1/messages` directly from the browser using `anthropic-dangerous-direct-browser-access: true`. This means **your API key must either be omitted (relying on the artifact runner) or hardcoded in client JS** — neither is production-safe.

**Production fix:** Create a thin backend proxy (a Vercel serverless function at `api/claude.js`) that injects the key server-side:

```js
// api/claude.js
export default async function handler(req, res) {
  const upstream = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'anthropic-version': '2023-06-01',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
    },
    body: JSON.stringify(req.body),
  })
  const data = await upstream.json()
  res.status(upstream.status).json(data)
}
```

Then set `ANTHROPIC_API_KEY` in Vercel environment variables and change the fetch URLs in `src/App.jsx` from `https://api.anthropic.com/v1/messages` to `/api/claude`.

### 2. window.print() blocked in embedded iframes
The Print button opens a new popup window and calls `window.print()` on it. This works in a normal browser tab but is blocked when the app is embedded in a sandboxed iframe. The popup approach already handles this for Claude's artifact renderer; no issue on a real deployment.

### 3. Speech Recognition is Chrome/Edge only
`window.SpeechRecognition` is not supported in Firefox or Safari. The app detects this and falls back to text input. Consider `whisper.js` or a server-side transcription endpoint for broader browser support.

### 4. Large bundle size (~900 KB uncompressed)
The entire app is a single `App.jsx` file (~3800 lines). Vite will bundle it into one chunk around 300–400 KB gzipped. For better performance, split the timeline, CV editor, and guided voice wizard into lazy-loaded chunks using `React.lazy` + `Suspense`.

### 5. LocalStorage is the only persistence
User data lives in `localStorage` under the key `rb_save_v1`. Clearing browser data loses everything. For a real product, add a backend save endpoint (Supabase, PlanetScale, etc.) or export-to-file functionality.

### 6. No authentication
The app has no user accounts. Any user on the deployed URL shares no data with others (data is localStorage-only per browser), but there's no login, no saved resumes per user, and no sharing capability.
