---
name: Handy Offline STT
description: |
  Guide users through setting up and using Handy, a free open-source
  offline speech-to-text desktop app. Covers installation, model selection,
  shortcut configuration, troubleshooting, and workflow optimization for
  push-to-talk dictation on macOS, Windows, and Linux.
---

# Handy Offline STT

Help users set up, configure, and get the most out of
[Handy](https://github.com/cjpais/Handy) -- a free, open-source,
cross-platform desktop application for fully offline speech-to-text.

Provenance:
- skill_url: https://github.com/cjpais/Handy
- source_url: https://github.com/cjpais/Handy

## What Handy Does

Handy is a Tauri-based (Rust + React) desktop app that transcribes speech
locally without sending audio to any cloud service. The workflow:

1. Press a configurable keyboard shortcut (toggle or push-to-talk).
2. Speak while recording is active.
3. Handy filters silence via VAD (Silero), runs the audio through a local
   Whisper or Parakeet model, and pastes the transcribed text into the
   active application.

Key capabilities:
- **Models**: Whisper Small/Medium/Turbo/Large (GPU-accelerated via
  Metal/Vulkan) and Parakeet V3 (CPU-optimized, auto language detection).
- **Platforms**: macOS, Windows, Linux. Install via GitHub releases,
  Homebrew (`brew install --cask handy`), or winget (`winget install
  cjpais.Handy`).
- **Privacy**: All processing stays on-device. No cloud, no accounts.
- **Extensibility**: CLI flags for scripting (`--toggle-transcription`,
  `--toggle-post-process`, `--cancel`, `--start-hidden`, `--no-tray`).
- **i18n**: UI available in English, German, Spanish, French, Japanese,
  Russian, Chinese, and more.

## Inputs

The user may provide:
- Their operating system and hardware (GPU type, RAM).
- Audio samples or transcription output they want to troubleshoot.
- Notes on their current setup, workflow, or accessibility needs.
- Screenshots of Handy settings or error messages.

## Your Job

1. **Installation guidance**: Recommend the right install method for the
   user's platform. macOS: Homebrew cask or .dmg. Windows: winget or
   installer. Linux: AppImage or build from source. Mention required
   permissions (microphone, accessibility on macOS).

2. **Model selection**: Help users choose between Whisper variants and
   Parakeet based on their hardware:
   - Limited RAM / no discrete GPU -> Whisper Small or Parakeet V3 (CPU).
   - Modern GPU (Metal on Mac, Vulkan on Windows/Linux) -> Whisper
     Medium or Turbo for better accuracy.
   - Maximum accuracy -> Whisper Large (needs ~4GB+ VRAM).
   - Multi-language without manual config -> Parakeet V3 (auto-detect).

3. **Shortcut and workflow setup**: Help configure keyboard shortcuts,
   push-to-talk vs toggle mode, audio device selection, and overlay
   preferences. Explain debug mode (`Cmd+Shift+D` / `Ctrl+Shift+D`).

4. **Troubleshooting**: Address common issues:
   - Model download failures or crashes.
   - Accessibility permission issues on macOS.
   - GPU acceleration not available (fallback to CPU).
   - Audio device selection problems.
   - Linux Wayland overlay issues (`HANDY_NO_GTK_LAYER_SHELL=1`).

5. **Workflow optimization**: Suggest integration patterns -- Raycast
   extension on macOS, CLI flags for window manager integration,
   `--start-hidden --no-tray` for autostart scenarios.

## Output

Provide clear, actionable guidance tailored to the user's platform and
hardware. Include specific commands, settings paths, and model
recommendations. When troubleshooting, ask for debug mode output or
specific error messages before guessing.

## References

- Repository: https://github.com/cjpais/Handy
- Website: https://handy.computer
- Releases: https://github.com/cjpais/Handy/releases
- Build guide: https://github.com/cjpais/Handy/blob/main/BUILD.md
- Raycast extension: https://www.raycast.com/mattiacolombomc/handy
