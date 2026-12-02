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
  - **Gemini** (natural voice) — all **30 free Gemini TTS voices** in a
    dropdown, grouped female / male with a one-word character (e.g. `Kore —
    Firm`, `Zephyr — Bright`, `Fenrir — Excitable`). Default is `Kore`;
    dialogue mode still uses `Kore` + `Fenrir`. Returns WAV. Needs the
    owner key (see below). The server's Gemini TTS model is
    `gemini-3.8-flash-tts`.
- **Live mode** — real-time voice chat with Gemini (see below).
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

### The 30 Gemini voices

Female — Achernar (Soft), Aoede (Breezy), Autonoe (Bright), Callirrhoe
(Easy-going), Despina (Smooth), Erinome (Clear), Gacrux (Mature), Kore
(Firm), Laomedeia (Upbeat), Leda (Youthful), Pulcherrima (Forward), Sulafat
(Warm), Vindemiatrix (Gentle), Zephyr (Bright).

Male — Achird (Friendly), Algenib (Gravelly), Algieba (Smooth), Alnilam
(Firm), Charon (Informative), Enceladus (Breathy), Fenrir (Excitable),
Iapetus (Clear), Orus (Firm), Puck (Upbeat), Rasalgethi (Informative),
Sadachbia (Lively), Sadaltager (Knowledgeable), Schedar (Even), Umbriel
(Easy-going), Zubenelgenubi (Casual).

All 30 are Google's free prebuilt Gemini TTS voices; the names pass straight
through to the server (`POST /api/gemini/tts` takes any voice name). The
dropdown defaults to `Kore`; dialogue mode uses `Kore` (female) + `Fenrir`
(male).

## Live mode — real-time voice chat with Gemini

The **Live** tab (next to the TTS form) is a real-time voice conversation
with Gemini, built dependency-free: a raw WebSocket plus the Web Audio API,
no SDK.

- **How it works:** the browser connects directly to Google's Live API
  (`wss://generativelanguage.googleapis.com/ws/.../BidiGenerateContent`)
  with your Gemini API key in the URL. Your mic audio is resampled to 16 kHz
  16-bit PCM and streamed as base64 chunks; Gemini's 24 kHz PCM reply is
  played back through an `AudioContext` queue. A system instruction tells
  Gemini to speak and reply in Burmese, and live transcripts (yours and
  Gemini's) appear as the conversation goes.
- **Model:** tries `gemini-live-2.5-flash-native-audio` first. If the
  connection/setup fails with a 1008 close or a model-not-found error, it
  automatically falls back once to `gemini-2.0-flash-live-001` and says so in
  the status line.
- **Two different keys — do not mix them up:**
  - **Owner Key** (Settings) — unlocks Gemini TTS *through our Render
    server* (`POST /api/gemini/tts`). The Gemini API key itself stays on the
    server; the app never sees it.
  - **Gemini API Key** (Live tab) — your own Google AI Studio key, used
    *only* for the direct Live WebSocket to Google. Stored only in that
    browser's `localStorage`, never sent anywhere except the Live WebSocket
    URL, never written into any file in this repo.
- **Free-tier limits:** Gemini TTS on the free tier allows only about 10–15
  requests per day per model — after that the server answers 429 and the app
  shows its Burmese quota message ("ခဏစောင့်ပြီးမှ ပြန်စမ်းပါ"). Live usage
  counts against the same free-tier quota, so the same 429 message appears
  there too. No other numbers are promised here; Google's exact free-tier
  limits can change.
- **Errors in Burmese:** missing key, mic denied, wrong key (400), billing /
  free tier not available (403), quota (429), model not found, and connection
  failures each get a plain Burmese message. Stop closes the socket and the
  mic stream cleanly; switching back to the TTS tab stops a running Live
  session too.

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
| `POST /api/gemini/tts` | `X-Owner-Key` | `{text, voice}` or `{text, speakers: [{speaker, voice} × 2]}` — `voice` any of the 30 names above, e.g. `Kore`; text max 5000 chars; **no speed parameter**; server model `gemini-3.8-flash-tts` | WAV (`audio/wav`) |
| `GET /api/health` | none | — | `{ok, service, clone, el, gemini, pub, v}` |
| `GET /api/gemini/status` | `X-Owner-Key` | — | `{configured, model?}` |

Error statuses pass through from the server: `401` (owner key missing/wrong),
`403` (Gemini billing / free tier not available), `429` (Gemini quota),
`503` (feature not configured on the server).
