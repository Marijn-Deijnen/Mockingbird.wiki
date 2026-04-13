# Usage Guide

## Navigation

Mockingbird has four tabs in the top navigation bar:

| Tab | Purpose |
|---|---|
| **Generate** | Main synthesis screen — select voice, enter text, generate audio |
| **Library** | Browse and manage all past generations |
| **Voices** | Manage your voice reference files |
| **Settings** | App-wide and AI assistant settings |

---

## Basic Workflow

```
Voices tab → Add Voice → import a .wav or .mp3, give it a name
     ↓
Generate tab → select voice → type text → Generate
     ↓
Output panel → play, rename, or save to library
     ↓
Library tab → browse, replay, or delete past generations
```

---

## The Generate Tab

### Voice Selector

The dropdown at the top lists all your imported voices. Switching voices restores that voice's saved settings (CFG value, inference steps, denoiser) automatically.

### Text Box

Type or paste the text you want the voice to speak. If the AI Prompt panel is enabled, you can use it to generate text via Ollama instead of typing manually.

### Voice Settings

| Setting | Default | Description |
|---|---|---|
| **CFG Value** | `2.0` | Classifier-free guidance strength `(0.1 – 10.0)`. Higher values produce output that more closely matches the reference voice's style |
| **Inference Steps** | `10` | Number of diffusion sampling steps. More steps can improve quality but increase generation time |
| **Use Denoiser** | Off | Apply a post-processing denoiser pass to the output audio |

Settings are saved **per voice** and restored automatically when you switch voices.

### Output Panel

After generation completes:
- The audio file is played automatically if **Auto-play on complete** is enabled in Settings
- Click the play button to listen
- Click the filename to rename it inline
- The generation is automatically saved to the Library

---

## Style Prefix

In **Settings → General Settings**, the **Style prefix** field lets you set a persistent tone/emotion/pace description that is prepended to every generation.

Examples:
- `cheerful, slightly faster`
- `calm and warm`
- `dramatic, slow`

The prefix is formatted as `(cheerful, slightly faster)Your text here` before being sent to the model. You do not need to retype it between generations.

See [AI Assistant](AI-Assistant) for how this relates to the `{voice_name}` system prompt.

---

## Library Tab

The Library records every generation with:
- The voice used
- The text that was spoken
- The generation settings
- A timestamp

From the Library you can:
- **Play** any past generation
- **Rename** the file
- **Delete** the entry and its audio file

---

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Generate | Click **Generate** button |
| Rename output | Click the filename in the output panel |
