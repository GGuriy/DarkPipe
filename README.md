# DarkPipe

<p align="center">
  <strong>Cross-platform, non-destructive, scene-referred video color grader built in Rust &amp; WGSL.</strong>
</p>

<p align="center">
  <a href="https://github.com/<GITHUB_USER>/DarkPipe/actions/workflows/ci.yml"><img src="https://github.com/<GITHUB_USER>/DarkPipe/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/rust-stable-orange.svg" alt="Rust">
  <img src="https://img.shields.io/badge/GPU-Vulkan%20%7C%20DX12%20%7C%20Metal-brightgreen.svg" alt="wgpu Backends">
</p>

<!-- Replace with actual screenshots once captured -->
<!-- ![DarkPipe UI](docs/assets/screenshot-ui.png) -->

**DarkPipe** brings the **scene-referred color pipeline** philosophy of *darktable* to real-time video grading — powered by **Rust**, **wgpu / WGSL compute shaders**, **egui**, and streaming **FFmpeg** I/O. It runs on Vulkan, DirectX 12, and Metal (including Apple Silicon), with zero CUDA/ROCm lock-in.

---

## Highlights

- **Fixed Scene-Referred Pipeline (Linear Rec.2020, 32-bit float):**
  - **Input Transform:** 16-bit `rgb48le` ingest with exact EOTF & gamut matrices for *sRGB / Rec.709*, *Sony S-Log3 (S-Gamut3.Cine)*, *Panasonic V-Log (V-Gamut)*, *ARRI LogC3 (AWG)*, and *Linear*.
  - **Exposure & Black Point:** linear scene exposure around `MIDDLE_GREY = 0.1845`.
  - **Color Calibration:** Bradford / CAT16 chromatic adaptation in LMS + 3×3 Channel Mixer with normalization.
  - **Tone Equalizer:** 7-zone log-EV equalizer (−6 EV to +2 EV) with smooth Gaussian weights and edge-preserving mask smoothing.
  - **Color Balance RGB:** 4-Ways Color Wheels (Global Offset, Shadows Lift, Midtones Power, Highlights Gain), pivot contrast, and perceptual Vibrance / Chroma / Saturation in **OkLab**.
  - **Tone Mapper:** darktable-inspired **Sigmoid** (contrast, skew, preserve hue) plus **Filmic** / **Neutral Clip**.
  - **3D LUT (`.cube`):** 17/33/65³ tetrahedral interpolation in WGSL (pre- or post-tone mapper).
  - **Output Polish:** Rec.2020 → sRGB/Rec.709 gamut compression, deterministic procedural film grain, and TPDF dithering.
- **GPU-Accelerated Video Scopes & Overlays:** RGB Histogram (log/linear), Luma Waveform (IRE), RGB Parade, Vectorscope (with skin-tone I-line), Split-View Before/After, Clipping/Zebra, and 8-zone False Color IRE.
- **Zero-Copy Viewport & Streaming Media Engine:** byte-bounded LRU frame cache with background prefetch, proxy scaling (`Full`, `1/2`, `1/4`), frame-accurate cancellable scrubbing, and a 3-thread bounded-channel exporter (**H.264 High 8-bit**, **H.265 10-bit**, **ProRes 422 HQ**) with audio passthrough.
- **Darktable Compatibility Bridge:** bake any `.darkpipe.json` grade into a `.cube` 3D LUT, or convert *darktable* `.xmp` styles into `.cube` via 16-bit HaldCLUT Level 8 (`darktable-cli`).
- **Bit-Accurate CPU ↔ GPU Verification:** every WGSL shader has a pure-Rust reference in `darkpipe-core`, verified to **> 132 dB PSNR** with `0` NaN/Inf pixels.

---

## Performance Benchmarks

Measured on **AMD Radeon RX 590 8 GB (Polaris, Vulkan 1.3, `Rgba32Float`)** + Ryzen 5 5500 (stress pipeline: all 8 modules + 3D LUT + GPU scopes):

| Resolution | GPU Compute (avg / p95) | Zero-Copy GUI FPS | CPU↔GPU Parity |
| :--- | :---: | :---: | :---: |
| **1080p** (1920×1080) | **1.98 ms** / 2.42 ms | **~506 FPS** | 132.07 dB PSNR (`0` NaN/Inf) |
| **4K** (3840×2160) | **16.97 ms** / 16.94 ms | **~59 FPS** | 132.07 dB PSNR (`0` NaN/Inf) |

---

## Quick Start

### Prerequisites
- **GPU:** Vulkan 1.2+, DirectX 12, or Metal (automatically falls back from `Rgba32Float` to `Rgba16Float` if needed).
- **FFmpeg & FFprobe:** available on `PATH` (full build with `libx264`, `libx265`, `prores_ks`).
- **Optional:** `darktable-cli` (only required for `.xmp → .cube` conversion).

### Download Prebuilt Binaries
Grab the latest release for **Windows (x64)**, **Linux (x64)**, or **macOS (Apple Silicon)** from the [Releases](https://github.com/<GITHUB_USER>/DarkPipe/releases) page.

### Build from Source
```bash
git clone https://github.com/<GITHUB_USER>/DarkPipe.git
cd DarkPipe
cargo build --release
```

Run the desktop GUI:
```bash
cargo run --release -p darkpipe-app
```

Run the headless CLI:
```bash
# Verify GPU vs CPU math parity
cargo run --release -p darkpipe-cli -- verify

# Run 1080p / 4K GPU benchmark
cargo run --release -p darkpipe-cli -- bench

# Render a video with a project file or quick exposure override
cargo run --release -p darkpipe-cli -- render input.mp4 -o output.mp4 --project grade.darkpipe.json --profile h265-10bit

# Bake a project into a 33x33x33 .cube 3D LUT
cargo run --release -p darkpipe-cli -- export-lut --project grade.darkpipe.json -o look.cube

# Convert a darktable .xmp style into a .cube LUT (requires darktable-cli)
cargo run --release -p darkpipe-cli -- xmp-to-cube style.xmp -o look.cube
```

---

## Keyboard Shortcuts (GUI)

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `J` / `K` / `L` | Shuttle Reverse / Stop / Forward |
| `,` / `.` | Step Backward / Forward 1 frame |
| `\` | Toggle Before / After Split-View |
| `W` | Toggle Scopes panel |
| `O` | Cycle Overlays (None / Zebra / False Color) |
| `F` | Fit viewport to window |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / Redo |
| `Ctrl+S` | Save project (`.darkpipe.json`) |

---

## Workspace Architecture

```text
DarkPipe/
├── Cargo.toml                  # Workspace manifest & strict lints
├── crates/
│   ├── darkpipe-core/          # Pure Rust color math (CPU reference), .cube, HaldCLUT, project & undo graph
│   ├── darkpipe-gpu/           # wgpu headless & GUI pipeline, WGSL compute shaders, GPU scopes & overlays
│   ├── darkpipe-media/         # ffprobe/ffmpeg streaming decoder (rgb48le), LRU cache, 3-thread exporter, darktable bridge
│   ├── darkpipe-cli/           # Headless CLI (render, bench, verify, export-lut, hald-gen, hald-to-cube, xmp-to-cube)
│   └── darkpipe-app/           # Desktop GUI (eframe/egui + zero-copy wgpu viewport, Color Wheels, timeline)
├── shaders/                    # WGSL compute shaders (embedded via include_str! & validated with naga)
└── docs/
    ├── ARCHITECTURE.md         # System architecture & data flow diagrams
    └── COLOR_MATH.md           # Mathematical specification of every pipeline stage
```

---

## License

Licensed under the [MIT License](LICENSE).
