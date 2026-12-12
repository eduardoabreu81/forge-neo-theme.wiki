# Changelog

See also the [releases](https://github.com/eduardoabreu81/forge-neo-theme/releases).

## v0.2.0 - Brightness, Minimal Viewer and Custom CSS

- **UI brightness slider** - lighten or darken the theme's backgrounds and panels from 50% to 150%, live. Text, accent color and your images stay as they are
- **Image preview brightness slider** - brighten or dim images in the galleries, the image viewer and PNG Info, live. Display only: saved files are not changed
- **Both sliders in the top bar** - add `fnt_ui_brightness` and `fnt_image_brightness` to Settings → User interface → Quicksettings list
- **Minimal image viewer** (off by default) - black backdrop, and the viewer's buttons only show up under the pointer. Esc and the arrow keys still work
- **Hide footer** (off by default) - removes the API / GitHub / version footer at the bottom of the page
- **Custom CSS** - paste your own CSS in Settings; it loads after the theme and every module, so it wins ties
- **Progress bar gradient** - the generation progress bar now fades from a deeper shade of your accent color to the accent itself
- **README fixes** - the accent list now matches the Settings (rose instead of "default"), and module toggles are documented as applying on Reload UI

## v0.1.0 - First Release

A modular visual theme for Forge Neo.

- **Flat, modern card design** for the native Extra Networks grid (checkpoints, LoRAs)
- **7 accent colors** plus custom hex, applied across buttons, links, tabs, sliders and every module
- **Toggleable modules**: turn each restyled component on or off in Settings, applied with a Reload UI (no server restart)
- **3 base flavors**, auto-selected for Gradio 4, SD-UX or legacy Gradio
- **Zero-conflict card styling**: steps aside when sd-civitai-browser-neo's own card theme is active
