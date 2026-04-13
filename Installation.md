# Installation

## Option A — Pre-built Executable (Recommended)

1. Go to the [Releases page](https://github.com/Marijn-Deijnen/Mockingbird/releases/latest)
2. Download the latest `Mockingbird-vX.X.X.zip`
3. Extract the zip to any folder
4. Run `Mockingbird.exe`

No Python, no dependencies, no install required.

> **First launch:** Mockingbird downloads the VoxCPM2 model weights (~2 GB) automatically and caches them locally. This only happens once. An internet connection is required for this step only.

---

## Option B — Run from Source

### Requirements

- Windows 10 or 11
- Python 3.11 or later
- Git

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/Marijn-Deijnen/Mockingbird.git
cd Mockingbird
```

**2. Install PyTorch**

For GPU acceleration (recommended — significantly faster generation):

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

For CPU only (slower, but no CUDA required):

```bash
pip install torch torchvision torchaudio
```

**3. Install remaining dependencies**

```bash
pip install pyqt6 voxcpm soundfile requests imageio-ffmpeg
```

> FFmpeg is bundled via `imageio-ffmpeg` — no separate system install required.

**4. Run**

```bash
python main.py
```

---

## Optional: Ollama (AI Assistant)

The AI assistant features (prompt generation, auto-naming, and custom system prompts) require [Ollama](https://ollama.com) to be installed and running locally. Ollama is entirely optional — all core voice cloning features work without it.

See [AI Assistant](AI-Assistant) for setup details.

---

## GPU vs CPU

| | GPU (CUDA) | CPU |
|---|---|---|
| Generation speed | Fast (seconds) | Slow (minutes) |
| VRAM required | ~4 GB+ recommended | — |
| Setup | Requires CUDA-compatible GPU | Works on any machine |

Mockingbird detects CUDA automatically and uses it when available. No manual configuration needed.
