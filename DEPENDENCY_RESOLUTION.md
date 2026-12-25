# Pinned dependency resolution

The workspace replays [storytold/soundcraft](https://github.com/storytold/soundcraft) at `ec56f1882eddb4d624ae23f07ee0e931a9683087` (`v0.21.0`).

- `storytold/craft-libs` pinned at `abe14c9628064da59e386335f6ae2a4ecc97b016` (includes `craft-ui`, `craft-audio`, `craft-midi`, `craft-audio-dsp`, `craft-atomic`, `craft-aaf`, `craft-scraft-format`, `craft-host`, `craft-keymap`, `craft-menu`, `craft-theme`, `craft-window`, `craft-automation`, `craft-control`).
- `storytold/egui` family pinned at `c4550042e06a4bb43b2c453464b21e247e295dff` (`0.37`).
- `storytold/winit` pinned at `3fd7ae64762f82a73b78bd24f453f82c4291067d`.
- `storytold/cpal` pinned at `46a1628163deed5c3304e042897cf061df6e6ab1`.
- Legacy converter dependency: RustCrypto `sha2 = "=0.10.9"` (already present in `Cargo.lock`), MIT OR Apache-2.0.
- `craft-update` self-update checks and startup polling are disabled in AudioStrike (`crates/ui-egui/src/updates_ui.rs` and `apps/soundcraft/src/main.rs`).
- Declared MSRV: Rust `1.95` (edition `2024`).
