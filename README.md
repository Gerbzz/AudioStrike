<p align="center">
  <a href="https://gerbzz.github.io/AudioStrike/"><strong>AudioStrike website</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/Gerbzz/AudioStrike/releases/latest">Windows download</a>
  &nbsp; · &nbsp; <a href="https://gerbzz.github.io/AudioStrike/#ch-timeline">Gallery</a>
</p>

<p align="center">
  <a href="https://gerbzz.github.io/AudioStrike/"><img src="assets/branding/AudioStrike.png" alt="Approved AudioStrike logo" width="144" height="144" /></a>
</p>

<h1 align="center">AudioStrike</h1>

<p align="center">
  <a href="https://prowebdevsolutions.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/PWDS-logo-orange.svg">
    <img src="assets/branding/PWDS-logo.png" alt="PWDS company logo" width="120">
  </picture></a>
</p>

<p align="center">
  <strong>Shape a session, then render the mix.</strong><br/>
  Rust-native multitrack DAW and CLI with editable <code>.scraft</code> sessions, inserts and sends, VST3/CLAP hosting, and lossless WAV/FLAC bounce.
</p>

<p align="center">
  Native Rust &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; <a href="LICENSE-MIT">MIT</a> / <a href="LICENSE-APACHE">Apache-2.0</a> &nbsp; · &nbsp; <a href="https://github.com/Gerbzz/AudioStrike/actions/workflows/release-windows.yml">Windows builds</a> &nbsp; · &nbsp; <a href="UPSTREAM.md">Source provenance</a>
</p>

<p align="center">
  <a href="https://gerbzz.github.io/AudioStrike/#ch-timeline"><img src="docs/assets/audiostrike-edit.png" width="100%" alt="AudioStrike Edit workspace with the synthesized Midnight Groove session and colored waveform tracks" /></a>
</p>

<p align="center">
  <em>AudioStrike running its built-in synthesized “Midnight Groove” demo at 1600 &times; 1000. Tracks, clips, waveform previews, MIDI notes, markers, timeline, and transport are rendered natively; playback hardware was disabled for this capture.</em>
</p>

## Quick start

<p align="center">
  <img src="docs/assets/audiostrike-overview.svg" alt="Edit tracks, shape mix, bounce WAV." width="100%" />
</p>

1. Download **`AudioStrike-windows-x64.zip`** from the [latest Windows release](https://github.com/Gerbzz/AudioStrike/releases/latest) and verify its SHA-256 hash against the attached `build-manifest.json`:
   ```powershell
   Get-FileHash .\AudioStrike-windows-x64.zip -Algorithm SHA256
   ```
2. Extract the archive and open **`audiostrike.exe`**. Portable builds include `portable.txt`, storing settings and logs inside `AudioStrikeData` beside the executable (otherwise `%APPDATA%\AudioStrike`, overridable via `AUDIOSTRIKE_CONFIG_DIR`).
3. Use **`audiostrike-cli.exe`** for headless session edits, format conversion, scripting, MCP control, or offline WAV/FLAC bounce:
   ```powershell
   .\audiostrike-cli.exe run --demo --cmd 'mix.volume={"track":"Kick","db":-6}' --bounce mix.wav
   ```
4. To bring an earlier `.audiostrike` preview folder forward to `.scraft`, run an explicit copy-based conversion (leaving the original project and media untouched):
   ```powershell
   .\audiostrike-cli.exe migrate-legacy SOURCE.audiostrike OUTPUT.scraft --current-state-only
   ```
   The new session references source media by absolute path. Existing undo history stays in the old folder and requires `--current-state-only`; unsupported pan, fades, overlapping clips, mixed-channel tracks, gains, malformed input, and uncertain recovery state are refused explicitly.

## Inside the workspace

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/assets/audiostrike-track-edit.png"><img src="docs/assets/audiostrike-track-edit.png" width="100%" alt="AudioStrike Edit workspace after renaming the Kick track to Pulse Kick" /></a>
      <br/><strong>Arrange and revise tracks</strong><br/>
      Edit audio clips, MIDI notes, tempo, markers, and undo history in a native Rust <code>egui</code> workspace. Here track “Kick” was renamed in-app to “Pulse Kick”, updating both the track list and lane.
    </td>
    <td width="50%" valign="top">
      <a href="docs/assets/audiostrike-mix.png"><img src="docs/assets/audiostrike-mix.png" width="100%" alt="AudioStrike Mix workspace with Pulse Kick set to minus 8 dB" /></a>
      <br/><strong>Shape a mix</strong><br/>
      Mix view exposes Inserts A&ndash;E, pre/post-fader sends, I/O routing, pan controls, meters, and delay-compensated channel faders. Here Pulse Kick is set to &minus;8.0 dB via <code>mix.volume</code>.
    </td>
  </tr>
</table>

See [docs/SCREENSHOT_PROVENANCE.md](docs/SCREENSHOT_PROVENANCE.md) for executable hashes, source-match verification, capture commands, and image SHA-256 digests.

## Development

<details>
<summary><strong>Workspace guide</strong> · Layered Rust crates and two applications</summary>

| Package | What it does |
| --- | --- |
| [apps/soundcraft](apps/soundcraft) (`audiostrike`) | Desktop GUI shell (`eframe`/`egui 0.37` + `wgpu`), embedded AudioStrike icon resources, `%APPDATA%\AudioStrike` / portable settings. |
| [apps/soundcraft-cli](apps/soundcraft-cli) (`audiostrike-cli`) | Headless CLI: session editing, audio conversion, offline bounce, MCP server, app control, and `migrate-legacy`. |
| [crates/ui-egui](crates/ui-egui) | Edit and Mix views, transport, dialogs, Undo History, and local loopback control channel. |
| [crates/engine](crates/engine) | Command dispatch, snapshot undo, `.scraft` I/O, bounce orchestration, and `.audiostrike` legacy converter. |
| [crates/mix](crates/mix) | Parallel track mixer: inserts, pre/post-fader sends, busses, automation, plugin delay compensation, and disk streaming. |
| [crates/dsp](crates/dsp) | Built-in EQ, dynamics, reverb, delay, modulation, synths, loudness/meters, and offline AudioSuite processing. |
| [crates/playback](crates/playback) | Realtime audio and MIDI device I/O via `cpal` and `midir`. |
| [crates/model](crates/model) &amp; [crates/time](crates/time) | Plain-data `.scraft` session document and sample-index timeline representation. |
| [crates/clap-host](crates/clap-host), [crates/vst3-host](crates/vst3-host), [crates/au-host](crates/au-host) | Isolated plugin hosts bridging third-party CLAP, VST3, and macOS AUv2 plugins behind the safe DSP trait. |
| [crates/midi](crates/midi), [crates/interchange](crates/interchange), [crates/video](crates/video), [crates/ltc](crates/ltc) | Standard MIDI File &amp; MusicXML/SVG score support, AAF/OMF import, MP4/MOV/MKV video decode, and SMPTE 12M LTC sync. |
| [crates/automation](crates/automation) | Stdio JSON-RPC MCP server and control-channel client. |

</details>

<details>
<summary><strong>Build and verify on Windows</strong></summary>

Requires Rust `1.95+` (edition `2024`), `x86_64-pc-windows-msvc`, and the Windows SDK resource compiler (`rc.exe`). Pinned UI and shared media dependencies track `storytold/craft-libs` (`abe14c9628064da59e386335f6ae2a4ecc97b016`) and `storytold/egui` `0.37` (`c4550042e06a4bb43b2c453464b21e247e295dff`).

```powershell
cargo fetch --locked --target x86_64-pc-windows-msvc
cargo test --locked --offline --workspace

$env:CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS = "-C target-feature=+crt-static"
$env:AUDIOSTRIKE_REQUIRE_WINRES = "1"
cargo build --release --locked -p soundcraft -p soundcraft-cli --target x86_64-pc-windows-msvc
```

The Windows binaries are `audiostrike.exe` and `audiostrike-cli.exe`; internal `soundcraft-*` crate names and `.scraft` session files are retained for upstream source compatibility. See [PROJECT.md](PROJECT.md) and [.github/workflows/release-windows.yml](.github/workflows/release-windows.yml) for full packaging and Azure Artifact Signing steps.

</details>

## Status, provenance &amp; attribution

AudioStrike is an active **Rust workstation build** extending the [SoundCraft](https://github.com/storytold/soundcraft) Rust source at `ec56f1882eddb4d624ae23f07ee0e931a9683087` (`v0.21.0`). Windows x64 portable archives (`AudioStrike-windows-x64.zip`) and SHA-256 manifests (`build-manifest.json`) are built on GitHub-hosted Windows runners; ongoing validation continues across hardware audio devices, recording, third-party plugins, accessibility, and full format fidelity.

- **Licenses &amp; notices:** Dual-licensed under [LICENSE-MIT](LICENSE-MIT) OR [LICENSE-APACHE](LICENSE-APACHE), with upstream [NOTICE](NOTICE) preserved. A complete transitive binary notice audit remains tracked for distribution.
- **Provenance:** [UPSTREAM.md](UPSTREAM.md) records the SoundCraft baseline, [ATTRIBUTION.md](ATTRIBUTION.md) distinguishes donor source and first-party AudioStrike assets, and [DEPENDENCY_RESOLUTION.md](DEPENDENCY_RESOLUTION.md) records pinned forks.
- **Strike customizations:** Upstream auto-update checks (`craft-update`) are permanently disabled. Upstream ArtCraft brand marks, donor icons, and upstream CI workflows are excluded. The approved AudioStrike logo lives at [`assets/branding/AudioStrike.png`](assets/branding/AudioStrike.png).

Explore the other [PWDS Strike repositories](https://github.com/Gerbzz?tab=repositories&q=Strike).

### PWDS brand artwork

The company mark in this masthead is the existing [official PWDS logo](https://github.com/Gerbzz/PWDS-Website/blob/main/public/prowebdevsolutions-logo.png), with the [official orange display asset](https://prowebdevsolutions.com/images/prowebdevsolutions-logo-orange.svg) for dark backgrounds. The app logo above it remains the approved PWDS Strike suite artwork.
