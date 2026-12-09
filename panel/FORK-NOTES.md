# OpenOSC Panel in this fork

This folder is a copy of [Fyfar/openosc-panel](https://github.com/Fyfar/openosc-panel) 0.39.0 (MIT, see
`LICENSE`; upstream commit `8f7434a`) with the interface languages added:

- Deutsch, Español, Français, Italiano, Русский, Українська, 简体中文; English is the default and the fallback.
- Language files `src/i18n/<language>.ts`, a language picker, the choice kept in the browser.
- `npm run check:i18n` checks keys and placeholders.
- `scripts/bundle.mjs` allows 320,000 B for the module bundle instead of 218,000 B (the companion slot has room).

Build the Wireless Module bundle and the module images from the repository root:

    cd panel && npm ci && npm run build:bundle && cd ..
    python3 scripts/build_firmware.py --esp32-only --panel --panel-file panel/dist/bundle/openosc-panel.html.gz

The same changes are available as patches for upstream in `../panel-i18n/`.
