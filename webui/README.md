# Hermes WebUI Skins

Designless extension stylesheets for [Hermes WebUI](https://github.com/nesquena/hermes-webui).

Hermes WebUI is skinnable in two ways:

1. Built-in skins use the app's `data-skin` CSS-variable system.
2. Self-hosted installs can load trusted local CSS through the WebUI extension
   surface without editing the WebUI source tree.

This target uses the extension stylesheet route so Designless can live in this
repository and be installed locally.

## Files

- `designless-light.css` — warm monochrome light WebUI palette
- `designless-dark.css` — warm monochrome dark WebUI palette

Both files are derived from the canonical palettes:

- `../colors/designless-light.json`
- `../colors/designless-dark.json`

## Install

The top-level `make install` target copies these files to:

```text
~/.hermes/webui/extensions/designless-light.css
~/.hermes/webui/extensions/designless-dark.css
```

You can also copy them manually:

```sh
mkdir -p ~/.hermes/webui/extensions
cp webui/designless-light.css ~/.hermes/webui/extensions/
cp webui/designless-dark.css ~/.hermes/webui/extensions/
```

## Activate

Start Hermes WebUI with the extension directory and one stylesheet selected:

```sh
export HERMES_WEBUI_EXTENSION_DIR="$HOME/.hermes/webui/extensions"
export HERMES_WEBUI_EXTENSION_STYLESHEET_URLS=/extensions/designless-dark.css
./start.sh
```

For light mode:

```sh
export HERMES_WEBUI_EXTENSION_DIR="$HOME/.hermes/webui/extensions"
export HERMES_WEBUI_EXTENSION_STYLESHEET_URLS=/extensions/designless-light.css
./start.sh
```

If WebUI is managed by launchd, put these environment variables in the LaunchAgent
that starts `start.sh`, then restart the service.

## Verify

1. Open Hermes WebUI.
2. Use Settings → Appearance to choose the matching base theme (`Dark` for
   `designless-dark.css`, `Light` for `designless-light.css`).
3. Confirm the UI uses warm monochrome surfaces and reserves molten orange
   (`#FF4719`) for focus, active, and primary-action states.

## Upstreaming as a built-in skin

Hermes WebUI's built-in skin contract is documented in its `THEMES.md`. To
contribute Designless upstream, map these variables into a single
`data-skin="designless"` block with paired `:root` and `:root.dark` variants,
then register `Designless` in the WebUI skin picker and `/theme` command list.
