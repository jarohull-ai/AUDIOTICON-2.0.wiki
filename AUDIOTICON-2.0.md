# AUDIOTICON 2.0 — Native Offline Director Workstation

[![Rust 2021](https://img.shields.io/badge/Rust-2021%20Edition-DEA584?logo=rust&logoColor=white)](Architecture)
[![Qt 6](https://img.shields.io/badge/Qt-6.8%2B%20QuickControls2-41CD52?logo=qt&logoColor=white)](Director-Workstation-UX)
[![Linux Desktop](https://img.shields.io/badge/Platform-Linux%20x86__64-FCC624?logo=linux&logoColor=black)](Build-Guide)
[![License: MIT / Apache-2.0](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-blue.svg)](Licensing)
[![Local-First](https://img.shields.io/badge/Security-100%25%20Offline%20%2F%20No%20Cloud-success)](Model-Import-Security)
[![Milestone M19](https://img.shields.io/badge/Milestone-M19%20Model%20Hub%20Implemented-brightgreen)](Roadmap)

Welcome to the central architectural and operational documentation page for **Audioticon 2.0**.

Audioticon 2.0 is a professional, native Linux workstation engineered for audiobook production, neural speech synthesis, multi-track audio playback, and broadcast audio mastering. It completely departs from fragile web-wrapper and Electron stacks, providing a high-performance **Rust domain runtime** bound via zero-copy typed FFI to an **uncluttered Qt Quick / C++17 Director Workstation interface**.

---

## 1. Core Architectural Philosophy

Audioticon 2.0 is built around strict engineering boundaries designed to guarantee deterministic execution, user privacy, and zero audio latency:

1. **100% Offline & Local-First:**
   - **No Background HTTP Server:** No Node.js, Express, or Actix-web server running on localhost.
   - **No Embedded Browsers:** Zero `QWebEngineView`, Electron, Tauri, or CEF runtimes.
   - **Zero Silent Telemetry:** No user scripts, prompts, or audio files ever leave the machine.
2. **Explicit User Consent & Sandbox Boundaries:**
   - External network connections occur **strictly on demand** when the user requests a remote voice model.
   - Downloads are preceded by a **Glass Consent Modal** displaying author, license, payload size, file list, and cryptographic checksum.
   - Staging is isolated: downloaded models are verified against SHA-256 hashes in a temporary staging directory before being committed to active storage.
3. **Deterministic Memory Safety & Zero ABI Drift:**
   - All inter-language communication between C++17 and Rust is mediated by `cxx`, enforcing compile-time type verification, value semantics, and zero unchecked pointer arithmetic.
4. **Accurate Diagnostic Truth:**
   - If an audio model, FFmpeg binary, or ALSA/Pulse device is absent, the system reports explicit diagnostic states. It never produces dummy audio or displays artificial success indicators.

---

## 2. System Architecture

Audioticon 2.0 operates as a dual-layer desktop application running within a single native operating system process:

```mermaid
flowchart TD
    subgraph UI ["Qt 6 / C++17 Presentation Layer"]
        QML["Qt Quick / QML Liquid Glass Shell<br/>(Adaptive 780x560 to 4K)"]
        Ctrl["Director & Hub Controllers<br/>(C++ State Machines & QAudioSink)"]
        QML <--> Ctrl
    end

    subgraph FFI ["Typed Memory Bridge (cxx)"]
        Bridge["Zero-Overhead FFI Protocol<br/>(Value Semantics, No Raw Pointers)"]
        Ctrl <--> Bridge
    end

    subgraph Engine ["Rust Domain Core (backend/crates/)"]
        Bridge <--> Core["Audioticon Core Runtime"]
        Core --> TTS["Piper TTS Worker Thread<br/>(ONNX Runtime Engine)"]
        Core --> Audio["Multi-Track Mixer & EBU R128 Loudness"]
        Core --> Catalog["Model Hub Catalog & SHA-256 Validator"]
        Core --> Staging["Secure Staging & Import Engine"]
    end
```

### Component Breakdown
- **Domain Engine (`backend/crates/`):** Implemented in pure Rust. Handles neural TTS model execution, phoneme parsing, WAV generation, multi-track audio normalization, and local file validation.
- **FFI Boundary (`backend/crates/ffi/`):** Powered by the `cxx` crate. Generates C++ header bindings (`cxx.h`) providing typed structs and safe functions.
- **Director Shell (`ui/src/`):** Implemented in C++17 and Qt 6.8+ QuickControls2. Provides responsive state management, audio playback via `QAudioSink`, and real-time audio telemetry.

---

## 3. Director Workstation UX

The user experience is designed around the **Director Workstation** design language:
- **Liquid Glass Aesthetic:** High-contrast dark glass cards (`#0A0F18`), semi-transparent overlays (`rgba(16, 26, 44, 0.75)`), cyan accents (`#00F2FE` / `#4FACFE`), and subtle border glows.
- **Adaptive Screen Scaling:** Guaranteed layout integrity without clipping across three standardized form factors:
  - **Compact (`780×560`):** Single-column layout for netbooks and constrained displays.
  - **Standard (`1180×850`):** Multi-column desktop and laptop layout with persistent telemetry.
  - **Broadcast (`1920×1080`):** Full widescreen Director Workstation with dedicated inspectors.
- **100% Polish & English Internationalization:** Every UI string is dynamically localized (503 translation keys) with real-time language toggling.
- **System Doctor & First-Run Wizard:** Integrated diagnostic engine that scans for audio runtimes, dependencies, and configured storage paths on startup.

---

## 4. Model Hub & Security Architecture

The **Model Hub** (Milestone M19) provides an offline-first management suite for speech synthesis, voice cloning, and audio models:

| Source | Discovery Mode | Network Requirement | Verification |
|---|---|---|---|
| **Local Models** | Automatic XDG filesystem scan | Completely Offline | Metadata schema & file integrity check |
| **Curated Presets** | Embedded metadata manifest | On-demand explicit fetch | Cryptographic SHA-256 checksum verification |
| **Hugging Face / GitHub** | User-specified remote URL | On-demand explicit fetch | User consent modal + staging isolation |

### Security Invariants
- **No Background Polling:** The Model Hub never polls remote servers for updates or catalog refreshes.
- **Atomic Staging Directory:** Remote archives are unpacked into `$XDG_DATA_HOME/audioticon/models/.staging/<uuid>/`. If verification fails or the user cancels, the staging directory is immediately purged.
- **Zero Runtime Dependencies on External Cloud:** Once imported, voice models are loaded directly into memory from the local filesystem.

---

## 5. Feature Implementation Matrix

| Subsystem | Milestone | Current Status | Architecture Notes |
|---|---|:---:|---|
| **Safe Rust ↔ Qt FFI Bridge** | M4 / M17 | **Implemented** | Memory safe via `cxx` DTOs |
| **Piper Neural TTS Engine** | M7 / M9 | **Implemented** | Local ONNX execution via background worker thread |
| **Low-Latency Audio Playback** | M8 | **Implemented** | `QAudioSink` PCM/WAV playback with seek & pause |
| **System Doctor Diagnostics** | M13 / M16 | **Implemented** | Pre-flight validation of FFmpeg, Sox, and XDG paths |
| **First-Run Onboarding Wizard** | M13 / M16 | **Implemented** | Responsive wizard with automatic dependency resolution |
| **Full Bilingual i18n (PL / EN)**| M16 | **Implemented** | 503 keys, zero untranslated UI elements |
| **Adaptive Director Workstation**| M16 | **Implemented** | Fluid responsive layouts (780×560 to 4K) |
| **Model Hub & Staging Integration**| M19 | **Implemented** | Catalog, metadata extraction, and consent modal |
| **TTS Parameter Sliders & Cache**| M20 | *In Progress* | Fine-grained rate, pitch, pause control & cache key |
| **Custom Directives & TOML** | M21 | *Planned* | User-defined script tags and emoji markup |
| **VoiceLab Character Profiles** | M22 | *Planned* | Character-to-voice assignment matrix |
| **Whisper STT (ASR Integration)**| M23 | *Planned* | Local offline transcription via `whisper.cpp` |
| **Local LLM Script Directing** | M24 | *Planned* | Autonomous script markup via local GGUF models |
| **Mastering Suite Polish** | M25 | *Planned* | Broadcast audio mastering profiles & themes |

---

## 6. Quick Start: Build & Execution

### System Requirements
- **OS:** Linux x86_64 (Arch Linux, Ubuntu 24.04 LTS, Fedora 40+)
- **Compiler:** Rust 1.80+ (Cargo 2021 edition), GCC 13+ or Clang 17+ (C++17)
- **Framework:** Qt 6.8+ (Qt Quick, Qt QuickControls2, Qt Multimedia)
- **Audio Utilities:** FFmpeg 6.0+, SoX, ALSA / PulseAudio / PipeWire

### 1. Build Rust Domain Engine
```bash
cd backend
cargo build --release --workspace
cargo test --workspace
```

### 2. Build Qt 6 Presentation Shell
```bash
cd ../ui
qmake6 agent-console.pro -spec linux-g++ CONFIG+=release
make -j$(nproc)
```

### 3. Run Test Suite
```bash
# Backend unit & integration tests (221 tests)
cargo test --workspace

# UI offscreen headless tests (40 tests)
cd ui/build-tests && ./tests -platform offscreen
```

### 4. Launch Audioticon 2.0
```bash
./ui/build-release/astra-agent-console
```

---

## 7. XDG Data & Directory Layout

Audioticon 2.0 adheres strictly to the **XDG Base Directory Specification**:

| Path | Purpose | Behavior |
|---|---|---|
| `$XDG_DATA_HOME/audioticon/models/` | Voice models (`.onnx`, `.json`, `.bin`) | Scanned on startup by Model Catalog |
| `$XDG_DATA_HOME/audioticon/models/.staging/` | Atomic staging directory | Isolated download destination; purged on cancel |
| `$XDG_CONFIG_HOME/audioticon/settings.json` | User configuration | Persists active model, language, and audio device |
| `$XDG_CACHE_HOME/audioticon/audio/` | Generated WAV & PCM audio cache | Deterministic cache keyed by script & model hash |

---

## 8. Complete Wiki Documentation Index

Navigate to specialized documentation chapters for detailed implementation guides:

| Section | Topic | Documentation Link | Description |
|---|---|---|---|
| **Fundamentals** | Overview | [Overview](Overview) | Philosophy, history, and architectural invariants |
| | Architecture | [Architecture](Architecture) | Detailed Rust core, `cxx` FFI bridge, and Qt Quick breakdown |
| | Director UX | [Director Workstation UX](Director-Workstation-UX) | Design language, liquid glass styling, and responsive scaling |
| **Development** | Build Guide | [Build Guide](Build-Guide) | Complete compilation and packaging instructions |
| | Setup Guide | [Development Setup](Development-Setup) | Setting up an IDE, toolchains, and debugging tools |
| | Testing Suite | [Testing](Testing) | Offscreen UI tests, Rust unit tests, and FFI validation |
| | Distribution | [Release & Distribution](Release-and-Distribution) | Packaging Linux binaries, AppImages, and tarballs |
| **Models & Audio** | Model Hub | [Model Hub](Model-Hub) | Catalog architecture, model discovery, and UI controls |
| | Security | [Model Import Security](Model-Import-Security) | Consent modals, network boundaries, and hash checking |
| | Speech Synthesis | [Piper TTS](Piper-TTS) | Piper ONNX runtime, phoneme mapping, and streaming |
| | Speech Recognition| [Whisper ASR](Whisper-ASR) | *Planned* architectural design for local speech-to-text |
| | Local LLM | [Local LLM](Local-LLM) | *Planned* local script directing using GGUF models |
| | Character Lab | [VoiceLab](VoiceLab) | *Planned* multi-voice character casting system |
| **Reference** | Runtime Data | [XDG Paths & Runtime Data](XDG-Paths-and-Runtime-Data) | Directory structure and filesystem conventions |
| | Troubleshooting | [Troubleshooting](Troubleshooting) | ALSA/Pulse audio fixes, missing codecs, and coredump debugging |
| | Licensing | [Licensing](Licensing) | MIT / Apache-2.0 dual license and model datasets |
| | Roadmap | [Roadmap](Roadmap) | Milestone breakdown from M0 through M25 |
| | Governance | [Contributing](Contributing) | Development workflow and PR submission rules |
| | Security | [Security Policy](Security-Policy) | Private vulnerability disclosure procedure |

---

*Audioticon 2.0 — Engineered for private, high-fidelity neural audio production.*
*GitHub Repository: [jarohull-ai/AUDIOTICON-2.0](https://github.com/jarohull-ai/AUDIOTICON-2.0)*
