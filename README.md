# HyperFrames Video Studio

A local, open-source **AI video production studio** I built on top of [HyperFrames](https://github.com/heygen-com/hyperframes). It turns a topic, a finished script, narrated media, or a talking-head recording into a timed, animated **1080p video** — end to end, from a single browser-based workflow, running entirely on my machine.

> I designed and built this studio to take a raw idea all the way to a rendered MP4 without ever leaving the browser: write, narrate, transcribe, storyboard, compose, preview, and render.

---

## How it works (complete flow)

```mermaid
flowchart TD
    Start([Open Studio]) --> Pick{Choose a workflow}

    Pick -->|Topic or script| S1[Script to Video]
    Pick -->|Existing audio / video| C1[Catalog Showcase]
    Pick -->|Talking-head recording| T1[Talking Cut]

    %% Script to video
    S1 --> S2[Write with AI or paste a script]
    S2 --> S3[Kokoro TTS — synthesize narration]

    %% Catalog showcase
    C1 --> C2[Upload existing audio or video]

    %% Talking cut
    T1 --> T2[Upload talking-head video<br/>keep original audio + video]

    S3 --> W[Whisper — transcribe &amp; time each sentence]
    C2 --> W

    W --> SB[Build sentence-level storyboard]
    T2 --> SB

    SB --> TH[Apply a theme — type, captions, colors, transitions]
    TH --> CO[Compose scenes from 30 animated templates]
    CO --> LT[Lint &amp; optional self-heal of the composition]
    LT --> PV[HyperFrames Player — instant preview]

    PV --> Q{Happy with it?}
    Q -->|Edit storyboard| SB
    Q -->|Render| RD[Render 1080p MP4<br/>live SSE progress]

    RD --> OUT[Poster frame + gallery entry]
    OUT --> Done([Finished video])
```

### The three workflows

| Workflow | Start from | What it does |
|---|---|---|
| **Script to Video** | A topic or a finished script | Generates/accepts a script, synthesizes speech, transcribes it, builds a sentence-level storyboard, composes, previews, and renders. |
| **Catalog Showcase** | Existing audio or video | Maps each narrated sentence across the animated scene catalog. |
| **Talking Cut** | A talking-head recording | Adds timed graphic cutaways while preserving the original audio/video sync. |

---

## System architecture

```mermaid
flowchart LR
    subgraph Browser["Web Studio — Vite + React"]
        UI[Gallery + guided wizard]
    end

    subgraph Server["Pipeline API — Express + TypeScript"]
        PIPE[Script · TTS · Transcribe · Storyboard · Compose · Render]
        TPL[30 scene templates]
    end

    subgraph Local["Local runtime"]
        KOK[Kokoro TTS<br/>uv + Python 3.12]
        WSP[Whisper transcription]
        FF[ffmpeg / ffprobe]
    end

    subgraph Providers["Optional providers"]
        ANT[Anthropic]
        OAI[OpenAI-compatible]
        PEX[Pexels]
        OMI[OmiVoice]
    end

    UI <-->|REST + SSE progress| PIPE
    PIPE --> TPL
    PIPE --> KOK
    PIPE --> WSP
    PIPE --> FF
    PIPE -.-> ANT
    PIPE -.-> OAI
    PIPE -.-> PEX
    PIPE -.-> OMI
```

---

## Features

**Studio experience**
- Sora-inspired dark gallery with poster frames and muted hover playback
- Floating project launcher and a guided production wizard
- Editable sentence-level storyboard and talking-cut cutaway selection
- Instant HyperFrames Player preview and Studio handoff
- In-process MP4 rendering with live SSE progress
- Automatic ffmpeg poster-frame extraction

**Scenes &amp; themes**
- 30 animated scene templates — kinetic type, statistics, counters, lists, comparisons, charts, Pexels media, Three.js, Canvas, and HUD scenes
- 10 theme presets with configurable typography, captions, colors, and transitions

**AI &amp; voice providers**
- Anthropic-powered topic writing, storyboard polish, and composition repair
- OpenAI-compatible endpoints with live model discovery and reasoning-effort selection
- Local Kokoro TTS via a reproducible, uv-managed Python 3.12 environment
- OmiVoice voice cloning
- Uploaded audio as a provider-independent fallback
- Local Whisper transcription through HyperFrames

**Reliability**
- Pipeline validation, actionable errors, linting, and optional composition self-healing

---

## Project layout

```text
hyperframes-video-studio/
├── SKILL.md                 # skill workflow reference
├── themes/                  # reusable visual themes
└── app/
    ├── server/              # Express + TypeScript pipeline API
    │   └── src/templates/   # 30 HyperFrames scene templates
    ├── web/                 # Vite + React studio interface
    └── python/              # uv-locked Kokoro runtime
```

Projects and settings are stored **outside** the repository by default:

```text
~/HyperframesApp/projects/<project-slug>/   # rendered projects
~/.hyperframes-app/settings.json            # application settings
```

---

## Requirements

- Node.js 22+
- `ffmpeg` and `ffprobe`
- [`uv`](https://docs.astral.sh/uv/) and Python 3.12 for local Kokoro speech
- Disk space for Chromium, Whisper, and Kokoro model downloads

**Optional integrations:** Anthropic API key · OpenAI-compatible endpoint + key · Pexels API key · local OmiVoice server + reference voice

---

## Run locally

```bash
cd app
npm install
npm run setup:kokoro
npm run dev
```

Open the studio at **http://localhost:5173** — the API runs at `http://127.0.0.1:4600`.

---

## Validation

```bash
cd app
npm test
npm run typecheck
npm run build
```

The verified script-mode pipeline completes:

```text
Script → Kokoro TTS → Whisper → Storyboard → Compose → Lint → Render → MP4
```

---

## Security

- Do not commit `.env`, `.claude/settings.local.json`, or runtime settings files.
- API keys are redacted in public settings responses.
- Local settings remain plaintext on disk — protect them as credentials.
- Review generated compositions and third-party media licensing before publishing a video.

---

## License

Licensed under the [MIT License](LICENSE).
