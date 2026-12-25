# AudioStrike source attribution

The complete workstation foundation derives from [SoundCraft](https://github.com/storytold/soundcraft) at `ec56f1882eddb4d624ae23f07ee0e931a9683087` (`v0.21.0`), by the ArtCraft Team and SoundCraft contributors. Its original dual-license files and `NOTICE` are included. The AudioStrike binary identity, preferences and control env names, disabled upstream updater, legacy converter (`crates/engine/src/legacy.rs`), and branding bindings were applied on top of upstream.

No donor app icon (`assets/app-icon/`), restricted ArtCraft brand files (`docs/brand/`), upstream `.github/` workflows, or agent rule files (`AGENTS.md`, `CLAUDE.md`) are included. [UPSTREAM_ATTRIBUTION.md](UPSTREAM_ATTRIBUTION.md) is the donor's historical inventory; its rows for omitted files are not a claim that those assets ship here.

## Included first-party assets

| Path | Author and source | Terms and notes |
| --- | --- | --- |
| `assets/branding/AudioStrike.png` | Approved original AudioStrike artwork; extraction and pixel verification are recorded in `assets/branding/provenance.json` | First-party Strike suite artwork. |
| `assets/branding/AudioStrike.ico` | Deterministic multi-size ICO generated from `AudioStrike.png` | Embedded into `audiostrike.exe` via `apps/soundcraft/build.rs`. |
| `assets/branding/AudioStrike-128.rgba` | 128x128 RGBA derivative of `AudioStrike.png` | Embedded window icon via `include_bytes!` in `apps/soundcraft/src/main.rs`. |
| `assets/screenshots/audiostrike-edit.png` | Direct Windows AudioStrike screenshot of the source-generated “Midnight Groove” demo | Documentation image (captured on pre-upgrade baseline). |
| `assets/screenshots/audiostrike-track-edit.png` | Direct screenshot after renaming one track in the demo | Documentation image (captured on pre-upgrade baseline). |
| `assets/screenshots/audiostrike-mix.png` | Direct screenshot after setting that track to −8 dB and opening Mix | Documentation image (captured on pre-upgrade baseline). |

The pinned `craft-*` crates are from [storytold/craft-libs](https://github.com/storytold/craft-libs) revision `abe14c9628064da59e386335f6ae2a4ecc97b016`, MIT OR Apache-2.0. The added RustCrypto `sha2 0.10.9` is MIT OR Apache-2.0. A complete transitive binary redistribution inventory remains a release task.
