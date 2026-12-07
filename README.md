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
- **Voice styles (အသံပုံစံ) — 20 modes, Gemini only.** A dropdown in the
  TTS tab (default သဘာဝ). See the list below.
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

### အသံပုံစံ ၂၀ မျိုး (Voice styles — Gemini only)

The TTS tab has an **အသံပုံစံ** dropdown (default **သဘာဝ**). The style is
saved in the browser with the other preferences.

| # | ပုံစံ | What it does (Gemini) |
|---|---|---|
| 1 | သဘာဝ | Natural — no style applied |
| 2 | ရုပ်ရှင် ဇာတ်လမ်းပြော | Dramatic movie narrator |
| 3 | ဟာသ | Humorous, playful |
| 4 | တည်ငြိမ် | Calm, steady |
| 5 | ထိတ်လန့် | Shocked, startled |
| 6 | ခြောက်ခြား | Spooky, eerie, hushed |
| 7 | သတင်းကြေငြာ | Professional news anchor |
| 8 | တင်ဆက်သူ | Energetic TV show host |
| 9 | ပျော်ရွှင် | Happy, joyful |
| 10 | ဝမ်းနည်း | Sad, sorrowful |
| 11 | ဒေါသ | Angry |
| 12 | စိတ်လှုပ်ရှား | Excited, high-energy |
| 13 | တိတ်တိတ်လေး | Whisper, soft |
| 14 | နူးညံ့ | Gentle, soft |
| 15 | လေးနက် | Serious, solemn |
| 16 | ကြောက်ရွံ့ | Fearful, frightened |
| 17 | ချစ်ခင် | Warm, affectionate, loving |
| 18 | သနားစာနာ | Empathetic, compassionate |
| 19 | ကဗျာဆန် | Lyrical poet, slow and musical |
| 20 | စကားပြောပုံစံ | Casual, friendly conversation |

**How the style is applied (Gemini):** the app calls Google directly with
`gemini-2.5-flash-preview-tts` via `generateContent`, which has no
`speech_metadata.style` field (that field exists only on the newer Gemini
3.8 Interactions API). So for this endpoint the style is sent as an English
instruction: **single-speaker** — the instruction is prepended to the text
(e.g. `Read like a dramatic movie narrator: …`), the spoken content itself
staying Burmese; **dialogue mode** — the instruction goes in the
`generateContent` `systemInstruction` field instead, so it can never be
spoken as dialogue and can never break the `မ:` / `ကို:` speaker parsing.
The chosen style is also shown in the result/history line (e.g. `ပုံစံ: ဟာသ`).

**Edge has no styles.** The server's `POST /api/synthesize` takes only
`{text, voice, rate, pitch}` and the server calls Edge TTS without a style,
and the `my-MM` voices do not support SSML styles — so the style is omitted
for Edge on every mode, and the app shows a note under the picker when Edge
is selected. (No additional Edge styles were found in the server code or the
Gemini docs that would change this.)

**Caveat — style is best-effort and untested end-to-end:** the current
Gemini docs page documents style via `speech_metadata.style` on the 3.8
Interactions API, and notes that 3.8 models treat text as a verbatim
transcript — a "Say in … tone:" prefix can be read aloud as content on
those models. The prepend-instruction approach is the documented mechanism
for the earlier preview models (the docs page itself notes stage directions
used to be embedded in plain text), and it is what this app uses for the
2.5 endpoint, but the delivery should be checked by ear on the first real
test with a key — especially for dialogue mode, where `systemInstruction`
handling by the 2.5 TTS endpoint has not been verified.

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
| `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=API_KEY` (Google, direct) | Gemini API key (query param) | `{contents: [{parts: [{text}]}], generationConfig: {responseModalities: ["AUDIO"], speechConfig: {voiceConfig: {prebuiltVoiceConfig: {voiceName}}}}}` — single speaker; dialogue uses `speechConfig: {multiSpeakerVoiceConfig: {speakerVoiceConfigs: [{speaker, voiceConfig: {prebuiltVoiceConfig: {voiceName}}} × 2]}}` with `မ:` / `ကို:` lines in the text; text max 5000 chars; **no speed parameter**. **Voice style:** single-speaker prepends an English style instruction to the text (e.g. `Read like a dramatic movie narrator:`); dialogue puts it in `systemInstruction` instead | `candidates[0].content.parts[].inlineData` — base64 audio. `2.5-flash-preview-tts` returns raw PCM (`audio/L16`, 24 kHz mono 16-bit), which the app wraps client-side into a WAV; a `audio/wav` mime type is used as-is |
| `GET /api/health` (Render server) | none | — | `{ok, service, clone, el, gemini, pub, v}` |
| Live WebSocket `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=API_KEY` (Google, direct) | Gemini API key (query param) | `setup` (model, voice, Burmese system instruction, transcriptions) then `realtimeInput` audio chunks (16 kHz PCM) | 24 kHz PCM audio in `serverContent.modelTurn` + input/output transcriptions |

Error statuses: Google's REST API answers `400` (API key not valid),
`403` (billing / free tier not available) and `429` (quota) with
`{error: {code, message, status}}`; the Render server answers its own
errors as `{detail: ...}`. The app reads both shapes.

## Spoken-text normalization (added 2026-12-07)

Before any text reaches a TTS engine (Edge single/dialogue, Gemini
single/dialogue), the app now normalizes the **spoken** copy of the text.
The textarea and history snippets always keep the user's original text;
only what the voices actually read is changed. A collapsible
**အသံထွက်မည့် စာသား** preview under the textarea shows the exact normalized
text live, so it can be checked before generating. Both options are saved
in the browser prefs.

- **ဂဏန်းများကို စကားပြောအတိုင်း ဖတ်ပါ** (on by default) — Arabic and Burmese
  digits become spoken Burmese words instead of being read digit-by-digit
  or skipped: `၂၀၀၀`/`2000` → နှစ်ထောင်, `၂၈` → နှစ်ဆယ့်ရှစ်, `101` → တစ်ရာ့တစ်,
  `115` → တစ်ရာ့တစ်ဆယ့်ငါး, `1.5` → တစ်ဒဿမငါး, `50%` → ငါးဆယ် ရာခိုင်နှုန်း.
  Magnitudes ဆယ်/ရာ/ထောင်/သောင်း/သိန်း/သန်း/ကုဋေ with the `့` linker when a
  lower part follows (e.g. `2500` → နှစ်ထောင့်ငါးရာ).
- **စာရေးဟန်ကို စကားပြောဟန် ပြောင်းပါ** (off by default) — safe formal→spoken
  replacements: ဖြစ်ပါသည်→ဖြစ်ပါတယ်, ပါသည်→ပါတယ်, ဖြစ်သည်→ဖြစ်တယ်, နေသည်→နေတယ်,
  ၏→ရဲ့, ၍→ပြီး, နှင့်→နဲ့, တွင်→မှာ, သို့မဟုတ်→ဒါမှမဟုတ်, and များ→တွေ only as a
  standalone plural marker (guarded so words like များစွာ are untouched).
- **Segment pause gaps** — when dialogue segments play back-to-back, the
  player now waits between segments based on the finished segment's ending
  punctuation: `။` → 260 ms, `၊` → 160 ms, otherwise 120 ms, so lines
  breathe naturally instead of running together.

Ideas adapted from two open-source Burmese skill repos found via Gemini:
[IsaacTalb/burmese-content-skills](https://github.com/IsaacTalb/burmese-content-skills)
(MIT — natural spoken-style Burmese writing rules) and
[sanlinhtik3/thalika-voice-clone](https://github.com/sanlinhtik3/thalika-voice-clone)
(Apache-2.0 — Burmese pronunciation normalization and the punctuation
pause rules above).
