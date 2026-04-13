# Settings Reference

All settings are found in the **Settings** tab. They are saved automatically to `config.json` in the app data directory.

---

## General Settings

These settings apply to every generation.

### Show AI Prompt panel

**Default:** On

Toggles the AI Prompt panel on the Generate tab. The panel only appears when both this setting and **Enable AI features** (in the AI Assistant section) are enabled.

### Style prefix

**Default:** _(empty)_

A comma-separated description of tone, emotion, or pace applied to every generation. The value is automatically prepended to your text as:

```
(your prefix)Your text here
```

**Examples:**

| Prefix | Effect |
|---|---|
| `cheerful, slightly faster` | Upbeat, quicker delivery |
| `calm and warm` | Relaxed, friendly tone |
| `dramatic, slow` | Emphatic, deliberate pacing |
| `whispered` | Soft, hushed voice |

Leave this empty for neutral delivery that matches the reference audio as closely as possible.

### Auto-play on complete

**Default:** Off

When enabled, generated audio plays automatically as soon as synthesis finishes — no need to click the play button.

### AI System Prompt

**Default:** `You are a TTS assistant. Rewrite the user's input as natural spoken text for a voice called "{voice_name}". Return only the words to be spoken.`

_Visible only when AI features are enabled._

The system prompt sent to Ollama with every AI request. Use this to give the AI persistent instructions about how to rewrite or style text before it reaches the TTS engine.

The placeholder `{voice_name}` is substituted at request time with the display name of the currently selected voice.

**Example custom prompts:**

```
Keep responses short and conversational. Return only the spoken text.
```

```
You are writing dialogue for {voice_name}. Match their character's personality. Return only the line of dialogue.
```

---

## AI Assistant (Ollama)

### Enable AI features

**Default:** Off

Master switch for all Ollama-powered features: the AI Prompt panel, auto-naming, and system prompt injection. Requires Ollama to be installed and running.

### Host

**Default:** `127.0.0.1`

The hostname or IP address of your Ollama instance.

### Port

**Default:** `11434`

The port Ollama is listening on.

### Connect / Model

Click **Connect** to fetch the list of available models from your Ollama instance. Select a model from the dropdown after connecting.

Recommended models for TTS text rewriting: any small, instruction-following model (e.g. `gemma3`, `llama3`, `mistral`).

---

## Voice Settings (per-voice, on Generate tab)

These settings are shown on the Generate tab rather than the Settings tab, but are saved per-voice in `config.json`.

| Setting | Range | Default | Description |
|---|---|---|---|
| **CFG Value** | 0.1 – 10.0 | 2.0 | Classifier-free guidance strength. Higher = more faithful to reference style |
| **Inference Steps** | 1 – 100 | 10 | Diffusion sampling steps. More steps = slower but potentially cleaner |
| **Use Denoiser** | On / Off | Off | Apply a post-processing denoiser to the output |
