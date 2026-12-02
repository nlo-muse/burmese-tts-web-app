# N Drama TTS — Burmese TTS Web App

မင်းနဲ့ငါ (NLO နဲ့ Agent A) သုံးဖို့ မြန်မာအသံထုတ်တဲ့ web app ပါ။ ကိုယ့်ရဲ့ Render TTS
ဆာဗာ (`burmese-voice-tts-server`) ကို တိုက်ရိုက်ခေါ်ပါတယ်။

A single-file static web app for generating Burmese speech, backed by our own
Render TTS server. No build step, no backend of its own — just open `index.html`.

## What it does

- **Text → speech** in Burmese, with an audio player and download button.
- **Two engines:**
  - **Edge** (free, fast) — voices `my-MM-NilarNeural` (female, နီလာ) and
    `my-MM-ThihaNeural` (male, သီဟ). Returns MP3.
  - **Gemini** (natural voice) — voices `Kore` (female) and `Fenrir` (male).
    Returns WAV. Needs the owner key (see below).
- **Speed slider 0.80–1.50x, default 1.20x — Edge only.** The slider maps to
  the Edge `rate` parameter (`1.20x` → `"+20%"`). The Gemini endpoint has **no**
  speed parameter, so the slider is disabled in Gemini mode.
- **Dialogue mode** — auto-splits lines by speaker. Start a female line with
  `မ:` (or `F:`) and a male line with `ကို:` (or `M:`). Lines without a prefix
  continue with the previous speaker. The colon is required, so a normal word
  like `မင်္ဂလာပါ` is never mis-split.
  - Edge dialogue: one API call per line, played back in order, with per-line
    players and a combined MP3 download (plain frame concatenation).
  - Gemini dialogue: uses the server's native multi-speaker support — one call
    with `speakers: [{speaker: "မ", voice: "Kore"}, {speaker: "ကို", voice: "Fenrir"}]`,
    which returns a single combined WAV.
- **Server status** — checks `GET /api/health` and, when an owner key is saved,
  `GET /api/gemini/status` (shows the model name).
- **Session history** — in-page only (kept in memory, never saved to disk):
  replay and download per item, up to 20 items.
- **Clear Burmese error messages**, including Gemini quota (429) and billing
  (403) cases, worded plainly.

## How to run it locally

Just open the file in a browser:

```
open index.html
```

or serve it over HTTP (same result, avoids any `file://` quirks):

```
python3 -m http.server 8000
# then open http://localhost:8000
```

## How to deploy it

It is a static page that calls the Render API, so any static host works:

- **Render Static Site** — create a Static Site from this repo, publish
  directory `.` (the repo root). No build command.
- **GitHub Pages** — Settings → Pages → deploy from the `main` branch, root
  folder. The app will be live at `https://<user>.github.io/burmese-tts-web-app/`.

The API base URL defaults to `https://agent-a-tts-server.onrender.com` (Agent A's own server; the earlier `https://burmese-voice-tts-server.onrender.com` still works and can be pasted into the API base field as a fallback)
and can be changed in the app (saved in that browser's `localStorage`).

## How the Gemini owner key works

- The key is typed into the **Owner Key** field in the app. It is stored **only
  in that browser's `localStorage`** and sent as the `X-Owner-Key` header on
  Gemini calls (`POST /api/gemini/tts`, `GET /api/gemini/status`).
- It is **never written into any file in this repo** and never sent anywhere
  except the configured API server. Each browser / phone needs the key entered
  once in that browser.
- The Gemini API key itself lives only in the Render server's environment
  (`GEMINI_API_KEY`) — the web app never sees it.

## API used (from `burmese-voice-tts-server/main.py`)

| Call | Auth | Request body | Returns |
|---|---|---|---|
| `POST /api/synthesize` | none | `{text, voice, rate, pitch}` — `voice` e.g. `my-MM-NilarNeural`, `rate` e.g. `"+20%"`, `pitch` `"+0Hz"` | MP3 (`audio/mpeg`) |
| `POST /api/gemini/tts` | `X-Owner-Key` | `{text, voice}` or `{text, speakers: [{speaker, voice} × 2]}` — `voice` e.g. `Kore`; text max 5000 chars; **no speed parameter** | WAV (`audio/wav`) |
| `GET /api/health` | none | — | `{ok, service, clone, el, gemini, pub, v}` |
| `GET /api/gemini/status` | `X-Owner-Key` | — | `{configured, model?}` |

Error statuses pass through from the server: `401` (owner key missing/wrong),
`403` (Gemini billing / free tier not available), `429` (Gemini quota),
`503` (feature not configured on the server).
