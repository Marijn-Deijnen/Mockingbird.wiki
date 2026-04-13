# Voice Management

## Adding a Voice

1. Go to the **Voices** tab
2. Click **Add Voice**
3. Select a `.wav` or `.mp3` file from your computer
4. Give it a display name
5. The voice appears in the list and is immediately available in the Generate tab

### Tips for good reference audio

- **Duration:** 5–30 seconds works well. Longer clips are not necessarily better.
- **Quality:** Clean audio with minimal background noise produces the most consistent cloning results
- **Content:** The reference audio determines the voice's timbre, accent, and speaking style — choose a clip that represents how you want the cloned voice to sound
- **Format:** `.wav` is used directly; `.mp3` files are automatically converted to `.wav` via the bundled FFmpeg

---

## Renaming a Voice

1. Go to the **Voices** tab
2. Click the voice name or the rename button next to it
3. Type a new name and confirm

The new name appears immediately in the voice selector on the Generate tab.

---

## Deleting a Voice

1. Go to the **Voices** tab
2. Click the delete button next to the voice
3. Confirm the deletion

> **Note:** Deleting a voice removes it from the list and deletes the reference audio file. Library entries that used this voice are not deleted — they retain the voice path reference, but the file will no longer be accessible for re-generation.

---

## Per-Voice Settings

Each voice stores its own generation settings independently:

- CFG Value
- Inference Steps
- Use Denoiser

When you switch voices in the Generate tab, these settings are restored automatically to their last saved values for that voice. If a voice has never had settings saved, the defaults are used (`CFG 2.0`, `10 steps`, denoiser off).

Settings are saved automatically whenever you change them — no manual save required.

---

## Supported Formats

| Format | Support |
|---|---|
| `.wav` | Native — used directly |
| `.mp3` | Converted to `.wav` automatically via FFmpeg on first use |

Other formats (`.flac`, `.ogg`, etc.) are not currently supported.
