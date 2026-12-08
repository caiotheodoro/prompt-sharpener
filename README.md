<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
    <img src="docs/assets/mark-light.svg" alt="" width="77" height="72" align="absmiddle">
  </picture>
  &nbsp;Prompt Sharpener
</h1>

<p align="center"><strong>A tiny desktop overlay that turns rough AI prompts into precise instructions before you send them.</strong></p>

<p align="center">
  <a href="https://github.com/caiotheodoro/prompt-sharpener/releases"><img src="https://img.shields.io/github/v/release/caiotheodoro/prompt-sharpener?style=flat-square&amp;labelColor=111111&amp;color=666660" alt="latest release"></a>
  <a href="#installation"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-666660?style=flat-square&amp;labelColor=111111" alt="platform: Windows, macOS, Linux"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-666660?style=flat-square&amp;labelColor=111111" alt="license: MIT"></a>
</p>

<p align="center"><a href="#installation"><strong>Install</strong></a> · <a href="#how-it-works">How it works</a> · <a href="#providers">Providers</a> · <a href="#ollama-local-mode">Local mode</a> · <a href="#development">Development</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <img src="docs/assets/hero-light.svg" alt="The rough prompt &quot;fix this&quot; in a text field on the left, the Prompt Sharpener mark in the middle, and a review box on the right with rows for task, scope and constraints." width="880">
  </picture>
</p>

Prompt Sharpener sits in the background, waits for a global shortcut, reads the text you are already writing in Cursor, Claude Code, Codex, a terminal, or an editor, then opens a small review box with a sharpened version of the prompt. Accept it to replace the original text, or discard it and keep writing.

The goal is simple: keep your flow, but make every prompt clearer before it reaches the model.

<table>
  <tr>
    <td>
      <img width="1046" height="475" alt="image" src="https://github.com/user-attachments/assets/5bac9e89-62ab-4bf6-bea6-d583acb928bf" />
    </td>
    <td>
      <img width="398" height="476" alt="image" src="https://github.com/user-attachments/assets/3011672b-8646-4ad0-8c21-af5cfd49a755" />
    </td>
  </tr>
</table>

## Installation

Download the latest release for your platform from GitHub Releases:

```text
https://github.com/caiotheodoro/prompt-sharpener/releases
```

Release artifacts are built for:

- Windows
- macOS
- Linux

Notes:

- macOS builds are unsigned unless a signed/notarized build is provided in a future release.
- Windows builds are unsigned unless a code-signing certificate is added later.
- Linux users may need system WebKit/AppIndicator libraries depending on their distribution.

## How It Works

1. Select or focus the prompt text you want to improve.
2. Press the global shortcut.
3. Prompt Sharpener copies the current text and sends it to your selected model provider.
4. A compact overlay shows the improved prompt.
5. Accept to replace the original text, or discard to leave it unchanged.

Default shortcuts:

- Windows and Linux: `Ctrl+Alt+P`
- macOS: `Cmd+Alt+P`

## Why It Exists

Coding assistants are sensitive to prompt quality. A prompt like:

```text
fix this
```

usually makes the model guess. Prompt Sharpener rewrites it into something more explicit: task, scope, constraints, output format, and success criteria. It is especially useful when you are moving quickly inside agent tools and do not want to stop to manually polish every instruction.

## Capabilities

- Global shortcut overlay for sharpening selected text.
- Works with coding assistants, terminals, and normal editors.
- Accept/discard flow so you can review before replacing anything.
- Terminal mode for Claude Code, Codex, shells, and other prompt inputs where selection replacement is unreliable.
- Editor mode for Cursor, VS Code, and text fields where normal paste replaces selected text.
- Resizable result window for long prompts.
- Tray menu and settings window.
- Cloud and local model providers:
  - Anthropic Claude
  - OpenAI
  - Google Gemini
  - Ollama running locally
- Local-first option with Ollama and Qwen3 models.
- API keys stored locally through Tauri's app store.

## Providers

| Provider | Models exposed by default | Best for |
| --- | --- | --- |
| Anthropic | Haiku 4.5, Sonnet 4.6 | Strong instruction following and prompt rewriting |
| OpenAI | GPT-5.4 Nano, GPT-5.4 Mini | Low-latency cloud sharpening |
| Google Gemini | Gemini 2.5 Flash-Lite, Gemini 3 Flash | Fast cloud sharpening with generous model options |
| Ollama | Qwen3 1.7B, Qwen3 4B, Qwen3 8B | Local, private, no API key required |

## Ollama Local Mode

Ollama mode talks to the local OpenAI-compatible endpoint:

```text
http://localhost:11434/v1/chat/completions
```

Install Ollama from:

```text
https://ollama.com
```

Then pull the default model:

```bash
ollama pull qwen3:1.7b
```

Recommended local lineup:

| Model | Use case |
| --- | --- |
| `qwen3:1.7b` | Default local model, very fast, runs on most machines |
| `qwen3:4b` | Better quality if you have more RAM |
| `qwen3:8b` | Best local quality among the built-in presets |

The settings page includes a status check button that verifies whether Ollama is reachable.

## Accept Target Modes

Prompt Sharpener supports two replacement strategies:

- `Terminal`: clears the current prompt input and pastes the improved prompt. Use this for Claude Code, Codex, shells, and terminal UIs.
- `Editor`: pastes normally so the selected text is replaced by the target app. Use this for Cursor, VS Code, or regular text editors.

## Linux Requirements

<details>
<summary>System packages for a local build, and the optional xdotool fallback</summary>

For development or local builds on Ubuntu/Debian-style systems:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential \
  curl \
  wget \
  file \
  libwebkit2gtk-4.1-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev \
  libxdo-dev \
  libssl-dev
```

`xdotool` is optional. The app uses it only as a Linux fallback for cursor-based overlay placement:

```bash
sudo apt-get install -y xdotool
```

</details>

## Development

<details>
<summary>Install, run and build commands</summary>

Install dependencies:

```bash
pnpm install
```

Run the frontend dev server:

```bash
pnpm dev
```

Run Tauri in development:

```bash
pnpm tauri dev
```

Build the frontend:

```bash
pnpm build
```

Build the desktop app:

```bash
pnpm tauri build
```

Windows cross-build from WSL, as used during development:

```bash
CI=false npx tauri build --target x86_64-pc-windows-gnu --no-bundle
```

</details>

## Security

- API keys are stored locally through Tauri's app store.
- Do not commit `.env`, `.env.local`, `.cursor`, local debug logs, or Tauri target directories.
- Ollama mode keeps prompt sharpening local, assuming your selected model is installed and running locally.

## Status

Prompt Sharpener is early, practical software. It already handles the main loop: select, sharpen, review, accept. The next step is making releases smoother and expanding platform-specific polish.

## License

MIT. See [LICENSE](LICENSE).
