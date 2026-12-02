# N Drama TTS — Burmese TTS Web App

မင်းနဲ့ငါ (NLO နဲ့ Agent A) သုံးဖို့ မြန်မာအသံထုတ်တဲ့ web app ပါ။ Edge အသံကို
ကိုယ့်ရဲ့ Render TTS ဆာဗာ (`agent-a-tts-server`) က ခေါ်ပြီး၊ Gemini TTS နဲ့
Live ကို Google ရဲ့ Gemini API ဆီ တိုက်ရိုက်ခေါ်ပါတယ် — Gemini အတွက် Key
တစ်ခုတည်းပဲ လိုပါတယ်။

A single-file static web app for generating Burmese speech. No build step,
no backend of its own — just open `index.html`. Edge voices come from our
own Render server; Gemini TTS and Live go straight to Google's Gemini API
with a single Gemini API key.

## What it does

- **Text → speech** in Burmese, with an audio player and download button.
- **Two engines:**
  - **Edge** (free, fast) — voices `my-MM-NilarNeural` (female, နီလာ) and
    `my-MM-ThihaNeural` (male, သီဟ). Returns MP3. Needs no key.
  - **Gemini** (natural voice) — all **30 free Gemini TTS voices** in a
    dropdown, grouped female / male with a one-word character (e.g. `Kore —
    Firm`, `Zephyr — Bright`, `Fenrir — Excitable`). Default is `Kore`;
    dialogue mode uses `Kore` + `Fenrir`. Calls Google directly
    (`gemini-2.5-flash-preview-tts`) and returns WAV. Needs the Gemini API
    key (see below).
- **Live mode** — real-time voice chat with Gemini (see below). Uses the
  same single Gemini API key.
- **Speed slider 0.80–1.50x, default 1.20x — Edge only.** The slider maps to
  the Edge `rate` parameter (`1.20x` → `"+20%"`). Google's Gemini TTS API
  has **no** speed parameter, so the slider is disabled in Gemini mode.
- **Dialogue mode** — auto-splits lines by speaker. Start a female line with
  `မ:` (or `F:`) and a male line with `ကို:` (or `M:`). Lines without a prefix
  continue with the previous speaker. The colon is required, so a normal word
  like `မင်္ဂလာပါ` is never mis-split.
  - Edge dialogue: one API call per line, played back in order, with per-line
    players and a combined MP3 download (plain frame concatenation).
  - Gemini dialogue: one direct multi-speaker call to Google with
    `multiSpeakerVoiceConfig` — speakers `မ` (`Kore`) and `ကို` (`Fenrir`),
    the text lines carrying `မ:` / `ကို:` prefixes that match those speaker
    names — which returns a single combined WAV.
- **Server status** — checks `GET /api/health` on the Render server (Edge).
  The Gemini line simply shows whether a Gemini API Key is saved in this
  browser.
- **Session history** — in-page only (kept in memory, never saved to disk):
  replay and download per item, up to 20 items.
- **Clear Burmese error messages**, including wrong key (400), billing /
  free tier not available (403), and Gemini quota (429).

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
through to the Gemini API. The dropdown defaults to `Kore`; dialogue mode
uses `Kore` (female) + `Fenrir` (male).

## One Gemini API key — for Gemini TTS and Live

- **Get a free key:** [Google AI Studio](https://aistudio.google.com) →
  **Get API key**. Paste it once in **Settings → Gemini API Key**.
- **One key powers both** Gemini TTS (direct REST call to Google) and Live
  mode (direct WebSocket to Google). There is no second key field anymore.
- **The key is stored only in that browser's `localStorage`** and is sent
  only to Google's Gemini API (`generativelanguage.googleapis.com`) — never
  to our Render server, never to any other site, and **never written into any
  file in this repo**. Each browser / phone needs the key entered once in
  that browser.
- **Edge needs no key at all.**
- Note: the old server-side Gemini path (an owner key plus
  `POST /api/gemini/tts` on the Render server) was removed — there is no
  owner key in this app anymore.

## Live mode — real-time voice chat with Gemini

The **Live** tab (next to the TTS form) is a real-time voice conversation
with Gemini, built dependency-free: a raw WebSocket plus the Web Audio API,
no SDK.

- **How it works:** the browser connects directly to Google's Live API
  (`wss://generativelanguage.googleapis.com/ws/.../BidiGenerateContent`)
  with your Gemini API key (the same single key from Settings) in the URL.
  Your mic audio is resampled to 16 kHz 16-bit PCM and streamed as base64
  chunks; Gemini's 24 kHz PCM reply is played back through an
  `AudioContext` queue. A system instruction tells Gemini to speak and reply
  in Burmese, and live transcripts (yours and Gemini's) appear as the
  conversation goes.
- **Model:** tries `gemini-live-2.5-flash-native-audio` first. If the
  connection/setup fails with a 1008 close or a model-not-found error, it
  automatically falls back once to `gemini-2.0-flash-live-001` and says so in
  the status line.
- **Free-tier limits:** Gemini TTS on the free tier allows only about 10–15
  requests per day per model — after that Google answers 429 and the app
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

It is a static page that calls our Render server (Edge) and Google's Gemini
API directly (Gemini TTS and Live), so any static host works:

- **Render Static Site** — create a Static Site from this repo, publish
  directory `.` (the repo root). No build command.
- **GitHub Pages** — Settings → Pages → deploy from the `main` branch, root
  folder. The app will be live at `https://<user>.github.io/burmese-tts-web-app/`.

The API base URL defaults to `https://agent-a-tts-server.onrender.com` (Agent A's own server; the earlier `https://burmese-voice-tts-server.onrender.com` still works and can be pasted into the API base field as a fallback)
and can be changed in the app (saved in that browser's `localStorage`).

## API used

| Call | Auth | Request | Returns |
|---|---|---|---|
| `POST /api/synthesize` (Render server) | none | `{text, voice, rate, pitch}` — `voice` e.g. `my-MM-NilarNeural`, `rate` e.g. `"+20%"`, `pitch` `"+0Hz"` | MP3 (`audio/mpeg`) |
| `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=API_KEY` (Google, direct) | Gemini API key (query param) | `{contents: [{parts: [{text}]}], generationConfig: {responseModalities: ["AUDIO"], speechConfig: {voiceConfig: {prebuiltVoiceConfig: {voiceName}}}}}` — single speaker; dialogue uses `speechConfig: {multiSpeakerVoiceConfig: {speakerVoiceConfigs: [{speaker, voiceConfig: {prebuiltVoiceConfig: {voiceName}}} × 2]}}` with `မ:` / `ကို:` lines in the text; text max 5000 chars; **no speed parameter** | `candidates[0].content.parts[].inlineData` — base64 audio. `2.5-flash-preview-tts` returns raw PCM (`audio/L16`, 24 kHz mono 16-bit), which the app wraps client-side into a WAV; a `audio/wav` mime type is used as-is |
| `GET /api/health` (Render server) | none | — | `{ok, service, clone, el, gemini, pub, v}` |
| Live WebSocket `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=API_KEY` (Google, direct) | Gemini API key (query param) | `setup` (model, voice, Burmese system instruction, transcriptions) then `realtimeInput` audio chunks (16 kHz PCM) | 24 kHz PCM audio in `serverContent.modelTurn` + input/output transcriptions |

Error statuses: Google's REST API answers `400` (API key not valid),
`403` (billing / free tier not available) and `429` (quota) with
`{error: {code, message, status}}`; the Render server answers its own
errors as `{detail: ...}`. The app reads both shapes.
