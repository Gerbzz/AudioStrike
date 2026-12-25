# SoundCraft source provenance

- Upstream: [storytold/soundcraft](https://github.com/storytold/soundcraft), commit `ec56f1882eddb4d624ae23f07ee0e931a9683087` (`v0.21.0`).
- Previous baseline: `480b0b2dd75df388d79746a035652069a9bdcbc6` (`v0.5.0`, archived on tag `archive/pre-20261225`).
- Commits pulled from upstream baseline: **+6,861 commits** (`ahead_by: 6861`, `behind_by: 0`).
- Upstream v0.21.0 now includes the mono output averaging backport (`516ef2370386782cf20c8c32fb6cebed5595c2ea` and its regression tests in `crates/playback/src/callback.rs` and `crates/playback/src/tests.rs`) and hard-link export safety checks (`crates/engine/src/io.rs`).
- This derivative includes the SoundCraft desktop and CLI applications, `crates/*`, workspace manifests and lockfile, and `xtask/*`, with AudioStrike branding/identity (`org.audiostrike.app`, `%APPDATA%\AudioStrike`, `AUDIOSTRIKE_CONFIG_DIR`), disabled upstream auto-update checks (`craft-update` inert), and the copy-based `.audiostrike` → `.scraft` legacy converter (`crates/engine/src/legacy.rs`, exposed via `audiostrike-cli migrate-legacy`).
- Excluded from the replay branch: upstream `.github/` workflows/signing keys, `AGENTS.md`, `CLAUDE.md`, `docs/brand/` ArtCraft brand marks, and `assets/app-icon/` donor app icons.
- The original `LICENSE-MIT`, `LICENSE-APACHE` and `NOTICE` are preserved. [UPSTREAM_ATTRIBUTION.md](UPSTREAM_ATTRIBUTION.md) retains the donor's historical asset inventory; [ATTRIBUTION.md](ATTRIBUTION.md) describes what this derivative includes.
- Internal package names and native `.scraft` format remain. The earlier `.audiostrike` format requires explicit copy-based CLI conversion (`audiostrike-cli migrate-legacy`).
