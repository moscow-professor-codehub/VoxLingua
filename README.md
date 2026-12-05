# VoxLingua

License: MIT Rust Version Linux CLI

VoxLingua is an offline speech-to-text dictation tool built in Rust.
It supports Russian, English and Ukrainian, works entirely locally (no cloud),
and offers two recording modes: continuous dictation and hold-to-talk.

## Features

- 🎙️ Offline ASR — models run locally via `tinyasr`, no network required.
- 🌍 Multilingual — Russian, English, Ukrainian, plus auto-detect mode.
- ⌨️ Hold-to-talk — hold Space to speak, release to recognize.
- 🔁 Continuous mode — real-time partial transcription until Ctrl+C.
- 🧠 VAD — Silero VAD (`silero_vad.onnx`) filters silence.
- 📦 Single binary — models loaded from `models/` next to the binary.
- 🐧 Linux-friendly — uses `arecord` (ALSA) for microphone capture.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/moscow-professor-codehub/voxlingua.git
cd voxlingua
```

### 2. Install system dependencies

```bash
sudo apt install alsa-utils
```

### 3. Build

```bash
cargo build --release
```

### 4. Place models

Put `en-ru-uk.tzf` and `silero_vad.onnx` into `./models/` (or next to the binary):

```
voxlingua/
├── models/
│   ├── en-ru-uk.tzf
│   └── silero_vad.onnx
└── target/release/dictation
```

### 5. Run

```bash
./target/release/dictation
```

## Usage

1. **Select language** — `1` Russian, `2` English, `3` Auto (ru + en + uk), `0` Exit.
2. **Select mode**:
   - `1` — Continuous recording (Ctrl+C to stop).
   - `2` — Hold Space to talk (release to recognize, `Q` to go back).
3. **Speak** — partial results appear live; committed text is printed on finish.

## Command-line Arguments

None — the application is interactive (TUI) only.

## File Format / Data Layout

- `en-ru-uk.tzf` — ASR model bundle.
- `silero_vad.onnx` — voice activity detection model.
- Model lookup order: next to binary → `./models/` → `../models/` → fallback `models`.

## License and Attribution

Distributed under the MIT License.
When you use or distribute this code, you must retain the original copyright notice
and mention the author.

Author: @moscow_professor

For the full license text, see the LICENSE file.

## Connect with the author

- Telegram: t.me/moscow_professor

If you have any issues or suggestions, feel free to open an Issue on GitHub.
Happy dictating! 🎙️
