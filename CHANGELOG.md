# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.1] - 2026-06-17

### Changed
- Switched ghostwave-core to git dependency (github.com/ghostkellz/ghostwave v0.3.1)
- Upgraded cpal 0.16 -> 0.18, alsa 0.7 -> 0.11, jack 0.12 -> 0.13
- Updated all remaining dependencies to latest verified versions: eframe 0.29 -> 0.34, glam 0.24 -> 0.33, rand 0.8 -> 0.10, toml 0.8 -> 1.1, dirs 5 -> 6, libloading 0.8 -> 0.9, realfft 3.3 -> 3.5, vst 0.3 -> 0.4
- Migrated GUI to egui/eframe 0.34 API (Rounding -> CornerRadius, Margin integer units, painter StrokeKind, App::ui)
- Replaced multi-theme system with Tokyo Night only (Night/Moon/Storm variants)
- Removed ghoststream/video integration (will return in future release)
- Removed dead code, empty files, and unused deep-learning feature gate

### Security
- Cleared all `cargo audit` advisories. Set `nnnoiseless` to `default-features = false` and bumped `ghostwave-core` to v0.3.1 to drop the `clap`/`atty`/`ansi_term` chains (RUSTSEC-2021-0139, RUSTSEC-2024-0375, RUSTSEC-2021-0145); the eframe 0.34 upgrade drops `paste` (RUSTSEC-2024-0436).
- Added `deny.toml` for `cargo deny` checks and `docs/advisories/` tracking (accepted + resolved), kept in sync.
- Added `.github/dependabot.yml` (cargo + github-actions, weekly) and enabled Dependabot alerts / automated security fixes.

### Fixed
- Build failure from libspa-sys link conflict between ghostwave-core and ghoststream
- Fixed broken documentation links in docs/README.md (Scarlett, GhostWave, CONTRIBUTING)
- All compiler warnings resolved (was 22+)

## [0.4.0] - 2025-12-15

### Added
- IPC server for external control
- VST parameter automation
- Multi-GPU selection support
- Buffer size control with custom values
- JACK audio backend integration
- Microphone presets (Rode PodMic, SM7B, etc.)
- Professional audio effects chain (Gate, Compressor, Limiter)

## [0.3.0] - 2025-11-01

### Added
- GhostWave AI noise cancellation integration
- RTX GPU acceleration support
- PipeWire virtual device manager
- Spectrum analyzer and waveform visualizer
- Focusrite Scarlett Solo 4th Gen full hardware control

## [0.2.0] - 2025-10-01

### Added
- Basic 4-channel audio mixer
- egui-based GUI with dark theme
- RNNoise noise suppression
- VST 2.4 plugin host
- Application audio routing

## [0.1.0] - 2025-09-01

### Added
- Initial release
- Basic audio engine with cpal
- Simple channel strips with volume/pan
