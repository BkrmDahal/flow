> [!IMPORTANT]
> **This project is archived and no longer maintained.** Flow has been replaced by **[tools.rpy3.com/flow](https://tools.rpy3.com/flow)** — please go there for the latest version.

<p align="center">
  <img src="docs/images/appicon.png" alt="Flow Logo" width="128" height="128" style="border-radius: 28px; box-shadow: 0 4px 20px rgba(0,0,0,0.3);" />
</p>

<h1 align="center">Flow</h1>

<p align="center">
  <strong>The Privacy-First, 100% Local AI Copilot & Voice Dictation Workspace for macOS</strong>
</p>

<p align="center">
  <a href="https://github.com/BkrmDahal/flow/releases/download/v0.7.0/Flow-Installer.dmg">
    <img src="https://img.shields.io/badge/Download%20for%20macOS-Universal%20DMG-007AFF?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS" />
  </a>
</p>

<p align="center">
  <strong>Flow</strong> is a native desktop command center that seamlessly fuses a multi-turn agentic AI chat workspace (<strong>Cowork</strong>) and instantaneous, push-to-talk disfluency-free dictation refinement (<strong>Flow</strong>) directly into your daily macOS workflow. Designed with a strict <strong>privacy-first philosophy</strong>, Flow is engineered to run <strong>100% locally on-device</strong> using local voice transcription (Whisper.cpp) and local LLMs (managed llama.cpp, LM Studio, Ollama)—keeping all your voice logs, transcripts, workspace files, and code strictly on your machine, while giving you the full flexibility to connect cloud LLMs and remote transcription APIs as you wish.
</p>

---


## 🖥️ Visual Preview

### 🤖 Cowork — AI Agent Workspace
A powerful, multi-turn chat workspace powered by LLMs with robust agentic tool-calling capabilities. Check live execution blocks, run custom bash analysis, view auto-refinement states, load skills, and track step-by-step progress via the interactive Todo checklist panel:
<p align="center">
  <img src="docs/images/cowork_workspace.png" alt="Cowork Agent Workspace" width="90%" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.5);" />
</p>

### 🎙️ Flow — Voice Recorder & Refiner
Use it in any app! Just press the global hotkey to instantly record, transcribe, and refine text. Features real-time audio statistics, live word counters, inline transcript editing, and instant LLM-powered refinement actions:
<p align="center">
  <img src="docs/images/main_window.png" alt="Flow Voice Dictation" width="90%" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.5);" />
</p>

### ☁️ Quick Ask — Floating Agent HUD
Hold a hotkey and **speak** (or type) a request to the agent in a floating popup — without switching apps. It sees your current screen, can act across apps, asks before each step, and streams the answer right where you're working. Tap the hotkey (instead of holding) to open it with context-aware suggestions:
<p align="center">
  <img src="docs/images/quick_ask_hud.png" alt="Quick Ask HUD" width="75%" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.5);" />
</p>

**Just say (or type) things like:**

| Intent | Example |
| --- | --- |
| 🔎 **Ask about your screen** | *"Summarize this page"* · *"Explain this code"* · *"What does this error mean?"* |
| ✍️ **Write & rewrite** | *"Reply to this email"* · *"Make this more concise"* · *"Fix grammar and tone"* |
| 🚀 **Do things across apps** | *"Save this as a note"* · *"Draft a reply in Mail"* · *"Open this link in my browser"* |
| ⚡ **Quick answers** | *"What's 15% of 240?"* · *"Convert 30°C to °F"* · *"Define 'idempotent'"* |

The same popup flows smoothly through **Listening → Transcribing → Thinking → Answer** — copy the response, hit **+** for a new chat, or **open in app** to continue in the full Cowork window.

### 🍏 Native Menu Bar Integration
A pinwheel status-bar widget that shows live state (idle / recording / transcribing) and one-tap commands. The dropdown lists your active shortcuts and quick actions:

- **Hotkey hints** — *Hold ⌥ Right Option and speak* (dictation), *Double-tap ⌥ Right Option to fix grammar*, and *Hold ⌘ Right Command to ask the agent* (Quick Ask).
- **Open Quick Ask** — launches the floating Quick Ask HUD as a plain chat.
- **Show Flow** — brings the main window to the front.
- **Quit Flow** — ⌘Q.

<p align="center">
  <img src="docs/images/menubar_menu.png" alt="macOS Menu Bar" width="55%" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.5);" />
</p>

### ⚙️ Premium Settings & Customization
<p align="center">
  <table border="0" cellpadding="5" cellspacing="5" width="100%">
    <tr>
      <th align="center" width="50%">💻 General & Bash Approvals</th>
      <th align="center" width="50%">🦙 Local LLM (llama.cpp)</th>
    </tr>
    <tr>
      <td valign="top" align="center">
        <img src="docs/images/settings_general.png" alt="General Settings" width="100%" style="border-radius: 6px; box-shadow: 0 2px 10px rgba(0,0,0,0.4);" />
        <br/><em>Configure allowed commands and Python executable paths</em>
      </td>
      <td valign="top" align="center">
        <img src="docs/images/settings_llm.png" alt="LLM Settings" width="100%" style="border-radius: 6px; box-shadow: 0 2px 10px rgba(0,0,0,0.4);" />
        <br/><em>Manage local llama.cpp server and download GGUF models</em>
      </td>
    </tr>
    <tr>
      <th align="center" colspan="2" style="padding-top: 15px;">🎙️ Voice & Transcription Settings</th>
    </tr>
    <tr>
      <td align="center" colspan="2">
        <img src="docs/images/settings_voice.png" alt="Voice Settings" width="80%" style="border-radius: 6px; box-shadow: 0 2px 10px rgba(0,0,0,0.4);" />
        <br/><em>Select transcription provider (on-device/cloud) and set global hotkeys</em>
      </td>
    </tr>
  </table>
</p>

---

## ✨ Features

### 🛡️ Privacy-First & 100% Local Execution
Flow is designed from the ground up to respect your privacy and secure your data:
- **Zero Cloud Leakage** — Keep all your voice logs, dictation transcripts, workspace files, and agent logs strictly on your local disk.
- **On-Device Speech-to-Text** — Bundled native `whisper.cpp` transcription runs fully offline with zero external API calls.
- **Managed Local LLM Server** — Flow can download, start, stop, and configure a local `llama.cpp` server to run open-source GGUF models directly on your Mac.
- **Opt-In Cloud Flexibility** — Complete compatibility with cloud providers (Anthropic Claude, OpenAI, Google Gemini, OpenRouter) if and only if you choose to configure their API keys.

### 🤖 Cowork — AI Agent Workspace
A full-featured, multi-turn chat workspace powered by LLMs with agentic tool-calling capabilities:
- **Streaming responses** with live token rendering and smooth fading sidebar text overflow.
- **File attachments** — upload images, PDFs, CSVs, and text documents directly into the conversation.
- **Agent Planning & Todo List** — multi-step planning loops with `todo_write` integration for robust execution.
- **Structured System Prompt** — Pi-inspired composable prompt builder that dynamically injects identity, environment context (date, OS, working directory, Python path), tool guidance, safety guardrails, and mode-specific instructions.
- **Dynamic Tool use** — the agent can autonomously:
  - Read, write, and create files (`file_read`, `file_write`)
  - Execute shell commands with sandboxed approval (`command`)
  - Plan and track multi-step work via a todo list (`todo_write`)
  - Capture screenshots (`screen_capture`)
  - Search the web (`web_search`, `web_read`)
  - Persist key facts across sessions (`memory_read`, `memory_write`)
  - Load custom skills into context (`skill_load`)
- **Session management** — create, list, load, and delete chat sessions with responsive UI layout.
- **Customizable system prompt** — edit the base prompt directly from the Toolkit UI (or via `~/.flow/system_prompt.md`). Tool guidance, planning rules, safety guardrails, and environment context are automatically composed on every turn.
- **Smart output truncation** — head+tail pattern (4KB) ensures the agent sees both the start and end of long tool outputs.

### 🎙️ Flow — Voice Recorder & Transcript Refiner
Record voice notes and transcribe them with configurable speech-to-text providers:
- **One-click record/stop** with high-quality audio capture (M4A) and real-time listening indicators.
- **Text & Voice Switching** — flexible input interface allowing you to toggle between typing directly into the transcript area or using the microphone to capture voice.
- **Inline Editing with Auto-Save** — modify transcriptions directly in the viewport; edits are auto-saved on-blur to ensure a friction-free experience.
- **Local STT** — bundled `whisper.cpp` (fully offline, no API key required).
- **Cloud STT** — OpenAI Whisper, Deepgram.
- **Transcript refinement** via LLM (streaming):
  - **Clean** — fix grammar, punctuation, and disfluencies
  - **Summarize** — condense to 2-3 sentences
  - **Bullet points** — extract key points
  - **Custom prompt** — your own instruction
- **Auto-refine on stop** — optionally refine every transcript automatically after recording.
- **Transcript library** — save, browse, search, and delete past transcriptions.

### ⌨️ System-wide Dictation & Text Processing
- **Global hotkey** (configurable modifier) for instant dictation from any app.
- **Double-tap hotkey** — grabs selected text and fixes grammar/spelling via LLM.
- **Native macOS overlay** — visual recording indicator with live status.
- **Menu bar icon** — pinwheel status indicator (idle / recording / transcribing).

### ☁️ Quick Ask — Floating Agent HUD
A second, dedicated push-to-talk hotkey that opens a floating, always-on-top popup (the **HUD**) instead of pasting text. It runs the full Cowork agent right where you are, so you never have to leave your current app.

- **Hold to talk, tap for suggestions** — hold the configurable hotkey to speak a request; a quick tap opens the HUD with context-aware action chips for what's on screen. Also available from the menu bar (**Open Quick Ask**).
- **One unified popup** — the same window flows smoothly from **Listening** (live waveform, with ✕ cancel / ✓ send) → **Transcribing** → **Thinking** (current-step pill) → **streamed answer**. Pre-warmed so it appears instantly and never steals focus from your current app.
- **Acts from on-screen context** — reads the frontmost app and your text selection, and attaches a **screenshot** when the request needs to see the screen (e.g. "summarize this page", "what does this error mean?"). Simple questions skip the screenshot for a fast, lightweight reply.
- **Works across apps** — can drive other apps via macOS automation (`osascript` / `open`) to gather what it needs and bring the result back.
- **Approve, then keep working** — when a step needs a command, the HUD shows a compact **Needs approval** card; approve and the agent continues. Cross-app automation is pre-allowed per HUD session so multi-step tasks flow with minimal friction.
- **Conversation, not one-shot** — type follow-ups in the HUD, **copy** any response, start a fresh chat with **+**, or **open in app** to continue the same session in the full Cowork window.
- **Vision-aware suggestions** — with an image-capable model, the tap-to-open chips reflect what's actually on your screen; otherwise it falls back to a static capability menu.

**What you can ask it:**
- *Ask about your screen* — "Summarize this page", "Explain this code", "What does this error mean?"
- *Write & rewrite* — "Reply to this email", "Make this more concise", "Fix grammar and tone"
- *Do things across apps* — "Save this as a note", "Draft a reply in Mail", "Open this link in my browser"
- *Quick answers* — "What's 15% of 240?", "Convert 30°C to °F", "Define 'idempotent'"

> Quick Ask needs **Microphone** (to talk), **Screen Recording** (to see the screen), and **Accessibility** (to read the selection and act across apps). Grant them from Settings → **HUD & Quick Ask**.

### 🧩 Reusable Skills & Snippets
- **Skills** — reusable instruction sets the agent can load into context at runtime to guide specialized behaviors (customizable via the Toolkit).
- **Snippets** — trigger/expansion text replacements applied to transcriptions.
- Full CRUD from the Settings/Toolkit UI.

### 🦙 Local LLM Support (llama.cpp)
- **Managed llama-server** — Flow can download, start, and stop a local llama.cpp inference server.
- **One-click GGUF download** from Hugging Face with progress tracking.
- **Model picker** — native file dialog for local `.gguf` files.
- Auto-detection of served models via `/v1/models`.

### ☁️ Multi-Provider LLM Support
- **Local / OpenAI-compatible** — LM Studio, Ollama, llama.cpp, or any `/v1/chat/completions` endpoint.
- **Anthropic** (Claude).
- **OpenAI** (GPT-4o, etc.).
- **Google Gemini**.
- **OpenRouter**.
- **Custom cloud endpoint** with configurable base URL + API key.
- Automatic provider fallback: primary → fallback → legacy agent config.

### 🛡️ Security & Permissions Guardrails
- **Accessibility & Screen Recording Permissions** — Checked and requested natively on macOS with user warnings.
- **Microphone Permissions Warning Bar** — Displays a clear visual warning banner if microphone access is denied or restricted, with a manual trigger to Open System Settings to resolve.
- **Sandboxed Command Execution** — Shell commands run by the agent require **explicit user approval** via a frontend dialog.
- Configurable **allow/block lists** persisted in `~/.flow/exec-approvals.json` (Blocked patterns are automatically denied; allowed patterns are auto-approved).

---

## 🏗️ Architecture

```
flow/
├── main.go                    # Wails app entry point
├── wails.json                 # Wails project configuration
├── flow.sh                    # Dev, build, DMG, sign, and utility CLI
├── dequarantine.sh            # macOS Gatekeeper quarantine removal
│
├── docs/                      # Project documentation and assets
│   └── images/                # Visual screenshots and UI preview gallery
│
├── backend/                   # Go backend (Wails-bound)
│   ├── app.go                 # App struct, Startup/Shutdown lifecycle
│   ├── agentapp.go            # Cowork streaming & session CRUD
│   ├── flow.go                # Voice recording, transcription, transcript CRUD
│   ├── flow_refine.go         # LLM-powered transcript refinement (streaming)
│   ├── dictation.go           # System-wide dictation hotkey setup
│   ├── settings.go            # Settings load/save, LLM client management
│   ├── models.go              # OpenAI-compatible /v1/models listing
│   ├── llama.go               # Managed llama.cpp server + GGUF download
│   ├── plugins.go             # Skills CRUD (Wails facades)
│   ├── snippets.go            # Snippets CRUD (Wails facades)
│   └── internal/
│       ├── agent/             # Agentic loop: multi-turn tool-calling, structured prompt builder
│       ├── config/            # Config bootstrap, load/save, exec approvals
│       ├── llm/               # LLM client abstraction (Anthropic, OpenAI)
│       ├── llamacpp/          # llama-server process manager
│       ├── parser/            # Content parsing utilities
│       ├── plugins/           # Skills store (file-backed)
│       ├── session/           # Session persistence (JSONL-based)
│       ├── snippets/          # Snippets store (file-backed)
│       ├── speech/            # STT (Whisper, Deepgram, local), dictation, menu bar, overlay
│       ├── streaming/         # Stream manager, file attachments, content builder
│       └── tools/             # Tool registry + implementations (file, command, memory, todo, web, skill, screen)
│
├── frontend/                  # Svelte + Vite frontend
│   └── src/
│       ├── App.svelte         # Root app shell with tab navigation
│       ├── main.js            # Svelte mount point
│       ├── app.css            # Global styles
│       └── components/
│           ├── CoworkWorkspace.svelte   # Cowork agent chat UI
│           ├── FlowPanel.svelte         # Voice recorder & transcript viewer
│           ├── FlowRefineMenu.svelte    # Refinement action picker
│           ├── AgentWorkspace.svelte     # Cowork workspace panel
│           ├── AgentSidebar.svelte       # Cowork sidebar panel
│           ├── AgentInfoPanel.svelte     # Cowork task info panel
│           ├── AgentFileCard.svelte      # File card in Cowork workspace
│           ├── AgentWelcome.svelte       # Cowork welcome panel
│           ├── SettingsModal.svelte      # Full settings UI
│           ├── SkillToolkitPanel.svelte  # Skills & commands manager
│           ├── LoadingSpinner.svelte     # Loading indicator
│           └── TypingIndicator.svelte    # Chat typing animation
│
└── scripts/
    ├── sign.sh                # Apple code signing, notarization & stapling
    ├── release.sh             # GitHub release automation
    ├── fetch-llama-server.sh  # Download pre-built llama-server binary
    └── fetch-whisper-cli.sh   # Download pre-built whisper.cpp CLI
```

---

## 🚀 Prerequisites

- **macOS** (Apple Silicon or Intel)
- **Go** 1.24+
- **Node.js** 18+ and npm
- **Wails CLI** v2 — install with `go install github.com/wailsapp/wails/v2/cmd/wails@latest`

---

## 💻 Development

Start the app in live development mode with hot-reloading for the Svelte frontend:

```bash
wails dev
```

Or use the project script:

```bash
./flow.sh dev
```

---

## 📦 Build

### Production App (Apple Silicon)

```bash
./flow.sh build
# → build/bin/Flow.app
```

### Universal Binary (Intel + Apple Silicon)

```bash
./flow.sh universal
```

### DMG Installer

```bash
./flow.sh dmg
# → build/Flow-Installer.dmg
```

### Code Signing & Notarization

```bash
./flow.sh sign
```

Requires an Apple Developer account and the signing environment variables configured in `scripts/sign.sh`.

---

### All at once

```bash
./flow.sh build && ./flow.sh universal && ./flow.sh dmg && ./flow.sh sign
```
## 🩺 Doctor

Check if your system has all the Wails development dependencies:

```bash
./flow.sh doctor
```

---

## ⚙️ Configuration

All configuration lives in `~/.flow/`:

| File | Purpose |
|------|---------|
| `config.json` | App settings (providers, API keys, hotkey, STT config) |
| `system_prompt.md` | Unified editable system prompt (customizable via Toolkit UI) |
| `exec-approvals.json` | Allowed/blocked shell command patterns |
| `flow.log` | Application log file |
| `flow/` | Saved Flow transcripts (JSON) |
| `cowork/` | Cowork session data |
| `llamacpp/` | Managed llama-server binary and downloaded GGUF models |
| `plugins/` | Skills store |
| `snippets.json` | Snippets store (JSON) |
| `memory/` | Agent persistent memory |

---

## 🍎 macOS Gatekeeper & "Damaged App" Fix

If you are transferring a locally built, unsigned binary between machines and encounter a Gatekeeper quarantine warning, simply remove the attribute via:
```bash
xattr -d com.apple.quarantine /Applications/Flow.app
```

---

## 📄 License

MIT License

