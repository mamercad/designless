# Windows Terminal Themes

Designless color schemes for Windows Terminal, including WSL profiles rendered
inside Windows Terminal.

## Installation

1. Open Windows Terminal **Settings**.
2. Select **Open JSON file**.
3. Copy the desired scheme object from one of these files into the top-level
   `schemes` array in `settings.json`:
   - `designless-dark.json` — Dark variant
   - `designless-light.json` — Light variant
4. Save `settings.json`, then select the scheme in a profile's **Appearance →
   Color scheme** setting.

The scheme names are `Designless Dark` and `Designless Light`.

### WSL profiles

WSL does not need a separate theme file. Set the Windows Terminal profile's
`colorScheme` property to the selected scheme name:

```json
{
  "guid": "{your-wsl-profile-guid}",
  "name": "Ubuntu",
  "source": "Windows.Terminal.Wsl",
  "colorScheme": "Designless Dark"
}
```

Use `"Designless Light"` for the light variant. The `guid` and `source` above
are examples; keep the values from your existing WSL profile.

## Files

- `designless-dark.json` — `Designless Dark` scheme
- `designless-light.json` — `Designless Light` scheme

Both files contain the complete Windows Terminal color scheme: background,
foreground, cursor, selection, and the normal and bright 16-color ANSI palette.
The values are derived from the shared palettes in
[`../../colors/`](../../colors/).
