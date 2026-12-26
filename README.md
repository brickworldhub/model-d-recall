# Model-D Recall

A recall sheet for the Behringer Model-D. The synth is analogue and can't store sounds, so this web app draws its front panel, lets you set every control and patch cable, and saves the result as a preset.

It doesn't control the synth: load a preset, then copy the settings to the hardware by hand.

On a tablet or computer the app shows the whole panel. On a phone held upright each section is its own page, with one more page for patch cables.

## Presets

Each preset is one JSON file in [`presets/`](presets). Anyone can load them in the app or download them from here. Only the owner of this repository can add or change them.

## Your own copy

1. Fork this repository.
2. In your fork, open Settings > Pages and publish from the `main` branch.
3. Open the app at the address GitHub gives you. To use your fork for presets, change `ARCHIVE` in `index.html`.
4. To save presets, open Preset > GitHub key and follow the link. The key stays in that browser.

Without a key, presets are saved on the device only. **Export JSON** and **Import JSON** move them by hand.

Not affiliated with Behringer.
