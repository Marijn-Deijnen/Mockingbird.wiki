# AI Assistant

Mockingbird includes an optional Ollama integration that adds two AI-powered features:

- **AI Prompt panel** — describe what you want the voice to say; the AI rewrites it as natural spoken text
- **Auto-naming** — after each generation, the AI suggests a short filename (up to 5 words)

All AI features are fully local — Ollama runs on your machine, no cloud API required.

---

## Setup

### 1. Install Ollama

Download and install [Ollama](https://ollama.com) for Windows. Start it — it runs as a background service on `localhost:11434` by default.

### 2. Pull a model

In a terminal:

```bash
ollama pull gemma3
```

Any small instruction-following model works well. Larger models produce more natural rewrites but are slower.

### 3. Connect in Mockingbird

1. Open the **Settings** tab
2. Under **AI Assistant (Ollama)**, enter your host (`127.0.0.1`) and port (`11434`)
3. Click **Connect** — Mockingbird fetches your available models
4. Select a model from the dropdown
5. Toggle **Enable AI features** on

### 4. Show the prompt panel

Enable **Show AI Prompt panel** in **General Settings** to display the AI input box on the Generate tab.

---

## AI Prompt Panel

Once enabled, a text area appears on the Generate tab above the main text box.

**Workflow:**
1. Type a description of what you want the voice to say (e.g. `a friendly greeting for a podcast intro`)
2. Click **Ask AI**
3. The AI rewrites it as natural spoken text and fills the main text box
4. Click **Generate** to synthesise

The AI Prompt panel is a shortcut — you can always type text directly into the main text box instead.

---

## System Prompt

The **AI System Prompt** in Settings controls the instructions Ollama receives with every request. The default is:

```
You are a TTS assistant. Rewrite the user's input as natural spoken text for a voice called "{voice_name}". Return only the words to be spoken.
```

### {voice_name} placeholder

`{voice_name}` is automatically replaced with the display name of the currently selected voice at the time of each request. This lets you give the AI context about the character or personality of the voice.

**Example:** if your voice is named `Calm British Female` and someone types `announce a product launch`, the AI receives:

```
You are a TTS assistant. Rewrite the user's input as natural spoken text for a voice called "Calm British Female". Return only the words to be spoken.

announce a product launch
```

### Customising the system prompt

You can edit the system prompt freely. Some ideas:

```
Keep all responses under 30 words. Return only the spoken text.
```

```
You are writing lines for {voice_name}, a narrator in an audiobook. Write in a formal, literary style.
```

```
Rewrite the input as casual, conversational speech. No filler words. Return only the line.
```

---

## Style Prefix

The **Style prefix** in General Settings is separate from the AI system prompt — it controls the VoxCPM2 model's tone directly, not the AI rewrite step.

Set it to a comma-separated description:

```
cheerful, slightly faster
```

This is prepended to the final text as `(cheerful, slightly faster)Your text here` before synthesis. It works whether you use the AI Prompt panel or type text manually.

**Combining both:**
- Use the **system prompt** to shape how the AI writes the text
- Use the **style prefix** to shape how VoxCPM2 delivers it

---

## Auto-Naming

After every generation, Mockingbird sends the spoken text to Ollama and asks for a short filename suggestion (up to 5 words). The output file is automatically renamed if a valid suggestion is returned.

This happens silently in the background and does not block the UI. If Ollama is unavailable or the request fails, the timestamped filename is kept.

Auto-naming uses the same Ollama connection as the AI Prompt panel and requires **Enable AI features** to be on.
