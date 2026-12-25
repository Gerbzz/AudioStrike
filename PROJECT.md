# AudioStrike

AudioStrike is a Rust-native digital audio workstation (DAW) in the PWDS Strike suite, built on the SoundCraft workspace foundation (`v0.21.0`). It ships a desktop GUI (`audiostrike.exe`) and a headless CLI (`audiostrike-cli.exe`) supporting editable `.scraft` sessions, multitrack editing, mixing, WAV/lossless bounce, VST3/CLAP plugin hosting, MIDI, automation, and explicit copy-based conversion from legacy `.audiostrike` projects.

## Architecture

- **Desktop app (`apps/soundcraft`, binary `audiostrike`)**: Rust + `eframe`/`egui` (`0.37`) desktop shell using `wgpu`, `rfd`, embedded AudioStrike icon resources (`apps/soundcraft/build.rs`), and isolated settings under `%APPDATA%\AudioStrike` (`AUDIOSTRIKE_CONFIG_DIR` override; `portable.txt` enables `AudioStrikeData` beside the executable).
- **CLI (`apps/soundcraft-cli`, binary `audiostrike-cli`)**: Headless session editing, audio conversion, bounce, MCP server, app control, and `migrate-legacy` converter (`SOURCE.audiostrike` -> `OUTPUT.scraft`).
- **Core crates (`crates/*`)**: Retained `soundcraft-*` internal crate names (`model`, `time`, `dsp`, `mix`, `engine`, `playback`, `automation`, `interchange`, `midi`, `ltc`, `video`, `clap-host`, `vst3-host`, `au-host`, `ui-egui`) for upstream compatibility and clean rebase/replay.
- **License**: Dual-licensed `MIT OR Apache-2.0`. Preserves upstream `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, and `UPSTREAM_ATTRIBUTION.md`.

## Upstream Baseline

- **Upstream repository**: `https://github.com/storytold/soundcraft`
- **Pinned tag / commit**: `v0.21.0` (`ec56f1882eddb4d624ae23f07ee0e931a9683087`)
- **Previous baseline**: `v0.5.0` (`480b0b2dd75df388d79746a035652069a9bdcbc6`, archived on tag `archive/pre-20261225`)
- **Pinned UI & media forks**: `storytold/craft-libs` (`abe14c9628064da59e386335f6ae2a4ecc97b016`), `storytold/egui` (`c4550042e06a4bb43b2c453464b21e247e295dff`), `storytold/winit` (`3fd7ae64762f82a73b78bd24f453f82c4291067d`), `storytold/cpal` (`46a1628163deed5c3304e042897cf061df6e6ab1`). See [UPSTREAM.md](UPSTREAM.md) and [DEPENDENCY_RESOLUTION.md](DEPENDENCY_RESOLUTION.md).

## Strike Branding & Customizations

- **Identity & icons**: Window ID `org.audiostrike.app`, product metadata `AudioStrike` / `Pro Web Dev Solutions (PWDS Strike)`, approved 512 px logo (`assets/branding/AudioStrike.png`), multi-size Windows icon (`assets/branding/AudioStrike.ico`), and embedded 128x128 RGBA window icon (`assets/branding/AudioStrike-128.rgba`). Upstream ArtCraft brand marks, icons, signing keys, and workflows are excluded.
- **Settings & portability**: `%APPDATA%\AudioStrike` on Windows (`Library/Application Support/AudioStrike` on macOS, `$XDG_CONFIG_HOME/audiostrike` on Linux), overridable via `AUDIOSTRIKE_CONFIG_DIR`. Portable builds include `portable.txt` and store data in `AudioStrikeData`.
- **No upstream auto-updates**: `craft-update` startup polling, dialogs, and restart helpers are permanently disabled (`crates/ui-egui/src/updates_ui.rs`). Updates are delivered externally through PWDS Strike Launcher / GitHub Releases.
- **Legacy migration**: Copy-based converter in `crates/engine/src/legacy.rs`, exposed via `audiostrike-cli migrate-legacy SOURCE.audiostrike OUTPUT.scraft [--current-state-only]`.
- **CLAP host metadata**: Identifies as `AudioStrike` / `PWDS Strike / AudioStrike contributors` / `https://github.com/Gerbzz/AudioStrike`.
- **Launcher metadata**: Root [strike-app.json](strike-app.json) declares canonical binary names, portable ZIP name, AppData directory, and release workflow for PWDS Strike Launcher integration.

## Build & Release

Requires Rust `1.95+` (edition `2024`) with the `x86_64-pc-windows-msvc` target and Windows SDK resource compiler (`rc.exe`).

```powershell
# Verify workspace structure
cargo metadata --no-deps

# Build release Windows x64 binaries with static CRT and required icon/VERSIONINFO resources
$env:CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS = "-C target-feature=+crt-static"
$env:AUDIOSTRIKE_REQUIRE_WINRES = "1"
cargo build --release --locked -p soundcraft -p soundcraft-cli --target x86_64-pc-windows-msvc
```

### Automated Windows Release Workflow

[.github/workflows/release-windows.yml](.github/workflows/release-windows.yml) runs on `windows-latest` on `workflow_dispatch` and `v*` tags:

1. Verifies `assets/branding/AudioStrike.png` SHA-256 against `provenance.json`, `AudioStrike.ico` header, and `AudioStrike-128.rgba` byte size.
2. Builds `audiostrike.exe` and `audiostrike-cli.exe` (`x86_64-pc-windows-msvc`, static CRT, embedded Windows resources).
3. Verifies PE machine/subsystem headers (`0x8664`, GUI subsystem `2` for `audiostrike.exe`, console subsystem `3` for `audiostrike-cli.exe`) and runs `audiostrike-cli.exe --version`.
4. Packages `AudioStrike-windows-x64.zip` (with `portable.txt`, licenses, docs, and internal `build-manifest.json`) plus top-level `build-manifest.json` with SHA-256 checksums for both binaries and the archive.
5. Uploads workflow artifacts and, on `v*` tags, publishes a GitHub Release on `Gerbzz/AudioStrike`.

For MSI + portable packaging scripts, see `packaging/windows/package.ps1`.
