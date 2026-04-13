# Building from Source

This page describes how to build the standalone `Mockingbird.exe` from the source code using PyInstaller.

---

## Prerequisites

- Windows 10 or 11
- Python 3.11+
- A working GPU (CUDA) environment is recommended for the build to match the intended runtime

---

## Quick Build

Run the build script from the project root:

```bash
build.bat
```

This will:
1. Install PyInstaller into the current Python environment
2. Run PyInstaller with `mockingbird.spec`
3. Output the build to `dist\Mockingbird\Mockingbird.exe`

---

## Build Spec

The build is configured in `mockingbird.spec`. Key details:

- **voxcpm source files** are kept as `.py` files on disk (not compiled into the archive) because TorchScript requires `inspect.getsource()` to work at runtime
- **Python runtime DLLs** are explicitly bundled to ensure the exe works outside the build environment
- **FFmpeg** is bundled via `imageio-ffmpeg` — no separate system install needed
- **libsndfile** is bundled via `soundfile`
- Console window is hidden (`console=False`)

### Excluded packages

The spec excludes large packages that are not needed at runtime to keep the build size down:

`tkinter`, `matplotlib`, `pandas`, `PIL`, `IPython`, `boto3`, `grpc`, `sphinx`, and others.

---

## Output

After a successful build:

```
dist/
└── Mockingbird/
    ├── Mockingbird.exe
    ├── _internal/
    │   ├── torch/
    │   ├── voxcpm/
    │   └── ...
    └── ...
```

Zip the `dist/Mockingbird/` folder for distribution.

---

## Notes

- The VoxCPM2 model weights are **not** bundled — they are downloaded at first launch (~2 GB)
- The build environment's PyTorch version determines whether the exe uses GPU or CPU. Build with a CUDA PyTorch install for GPU support.
- If you see missing DLL errors on another machine, check that the Python runtime DLLs (`python3*.dll`, `vcruntime*.dll`) are present in the output directory
