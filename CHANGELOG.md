# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **DigitalOcean Hermes Agent CLI skins**: `hermes/digitalocean-light.yaml` and `hermes/digitalocean-dark.yaml`, based on DigitalOcean's current web palette.

## [1.2.0] - 2026-05-19

### Added

- **Hermes Agent CLI skins**: `hermes/designless-light.yaml` and `hermes/designless-dark.yaml`, with install and activation guidance in `hermes/README.md`
- **Hermes Dashboard skins**: `web/designless-light.css` and `web/designless-dark.css`, with framework-agnostic dashboard token guidance in `web/README.md`

### Changed

- **Marketing site** (`assets/index.html`): updated target count and coverage grid to include Slack, Hermes Agent, and Hermes Dashboard app skins
- **Target inventory** (`docs/TARGETS.md`): expanded to **16** complete targets and grouped app skins together
- **VS Code package metadata**: bumped extension package version to **1.2.0** for the release tag

## [1.1.0] - 2026-05-07

### Added

- **Solid + logo wallpapers**: `wallpapers/solid-logo/{light,dark}/` (256 PNGs) — same fills as `wallpapers/solid/` with centered wordmark; generator `wallpapers/scripts/generate_solid_logo_wallpapers.py` and `make wallpapers-solid-logo`

### Changed

- **Logotype**: Inter (minimal sans) for `assets/logo-*.svg` and nav/footer logos on the marketing page; `.cloud` label inside the orange cursor, baseline-aligned with `designless`
- **Marketing site** (`assets/index.html`): loads Inter for logos; eyebrow version **v1.1.0**

## [1.0.0] - 2026-05-07

First stable release of the Designless theme system across editors, terminals, TUIs, and Slack.

### Added

- **VS Code** extension (published `.vsix` on GitHub Releases for semver tags)
- **Terminal emulators**: Ghostty, iTerm2, Kitty, WezTerm, Alacritty
- **TUI tools**: tmux, delta, eza, lazygit, fzf
- **Editors**: Neovim (Lua), Vim (Vimscript)
- **Slack** sidebar custom themes (`slack/`)
- Shared palettes in `colors/designless-light.json` and `colors/designless-dark.json`
- `Makefile` install targets with backup/restore and `env-light` / `env-dark`
- `.gitignore` for `.DS_Store`
- Linting (Markdown, YAML, JSON), VS Code theme validation, Makefile CI

### Changed

- Documentation and target inventory updated for **14** theme surfaces (Makefile-deployed targets plus manual Slack)

### Fixed

- iTerm2 path handling in Makefile (paths with spaces)
- Makefile `MAPS` delimiter (`%` instead of `|`)

## [0.0.1] - 2026-05-06

Early snapshot before stable versioning.

### Added

- Initial Designless themes across VS Code, terminals, TUIs, and editors
- Shared color palette definitions (JSON)
- Installation guide (README.md), architecture docs (docs/ARCHITECTURE.md), target manifest (docs/TARGETS.md)

[Unreleased]: https://github.com/mamercad/designless/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/mamercad/designless/releases/tag/v1.2.0
[1.1.0]: https://github.com/mamercad/designless/releases/tag/v1.1.0
[1.0.0]: https://github.com/mamercad/designless/releases/tag/v1.0.0
[0.0.1]: https://github.com/mamercad/designless/releases/tag/v0.0.1
