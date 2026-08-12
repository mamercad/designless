# Designless for Obsidian

Warm monochrome for Obsidian — one palette, two variants, a single molten-orange accent (`#FF4719`). Follows Obsidian's dark/light mode toggle: `.theme-dark` carries the canonical designless-dark palette, `.theme-light` carries designless-light.

## Files

- `theme.css` — the theme (dark + light variants, standard Obsidian CSS variables)
- `manifest.json` — theme manifest for the community directory
- `screenshot.png` — community directory preview image

## Install (manual)

Copy this folder into your vault and enable it:

```sh
mkdir -p /path/to/vault/.obsidian/themes/Designless
cp theme.css manifest.json /path/to/vault/.obsidian/themes/Designless/
```

Then in Obsidian: **Settings → Appearance → Themes → Designless**.

## Install (community directory)

Once registered upstream, install from **Settings → Appearance → Themes → Manage → "Designless"**.

## Notes

- The accent is reserved for focus and active states; body text stays warm cream (dark) / near-black (light) against the monochrome surfaces.
- Both variants keep body-text contrast well above WCAG AA against their canvases (`#E5DDD0` on `#090807` ≈ 14.9:1; `#111111` on `#FFFFFF` ≈ 18.9:1).
- Radius and shadows are deliberately restrained — structure over decoration.
