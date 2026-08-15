# Terminal Themes

Designless themes for terminal emulators.

## Targets

| Target | Location |
|--------|----------|
| Ghostty | [ghostty/](ghostty/) |
| iTerm2 | [iterm2/](iterm2/) |
| Kitty | [kitty/](kitty/) |
| WezTerm | [wezterm/](wezterm/) |
| Alacritty | [alacritty/](alacritty/) |
| Windows Terminal (including WSL profiles) | [windows-terminal/](windows-terminal/) |

Windows Terminal schemes are installed by copying a scheme object into the
top-level `schemes` array in its `settings.json`; see
[windows-terminal/README.md](windows-terminal/README.md) for the WSL profile
`colorScheme` example.

## ANSI Colors

Each terminal theme uses the 16-color ANSI set from the shared palette.

### Light Variant

| # | Name | Color |
|---|------|-------|
| 0 | Black | `#111111` |
| 1 | Red | `#C0000A` |
| 2 | Green | `#1E6B3C` |
| 3 | Yellow | `#7A4A00` |
| 4 | Blue | `#1050A0` |
| 5 | Magenta | `#5A2D9A` |
| 6 | Cyan | `#006E6E` |
| 7 | White | `#3A3530` |
| 8 | Bright Black | `#555050` |
| 9 | Bright Red | `#E8001A` |
| 10 | Bright Green | `#2A8A50` |
| 11 | Bright Yellow | `#9A5E00` |
| 12 | Bright Blue | `#1A6ACC` |
| 13 | Bright Magenta | `#7A40C0` |
| 14 | Bright Cyan | `#008A8A` |
| 15 | Bright White | `#6B6560` |

### Dark Variant

| # | Name | Color |
|---|------|-------|
| 0 | Black | `#181614` |
| 1 | Red | `#D71921` |
| 2 | Green | `#5AB87A` |
| 3 | Yellow | `#E8A030` |
| 4 | Blue | `#4A8FD9` |
| 5 | Magenta | `#9575CD` |
| 6 | Cyan | `#26C6C6` |
| 7 | White | `#E5DDD0` |
| 8 | Bright Black | `#3A3632` |
| 9 | Bright Red | `#FF3B3B` |
| 10 | Bright Green | `#7DD89A` |
| 11 | Bright Yellow | `#FFB84D` |
| 12 | Bright Blue | `#70ADEC` |
| 13 | Bright Magenta | `#B39DDB` |
| 14 | Bright Cyan | `#4DD9D9` |
| 15 | Bright White | `#FFFFFF` |

---

*Last updated: 2026-05-07*
