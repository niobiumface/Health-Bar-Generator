# Health Bar Generator

Design, animate and export health bars for your game, right in the browser.

**[▶ Play in browser on itch.io](https://niobiumfafce.itch.io/health-bar-generator)**

[![Health Bar Generator V0.3: animated health bars in different styles in front of the editor](media/health-bar-generator.gif)](https://niobiumfafce.itch.io/health-bar-generator)

The whole tool is one HTML file. It has no dependencies, no build step and no account, and it never sends your work anywhere.

## Get started

1. [Open the tool on itch.io](https://niobiumfafce.itch.io/health-bar-generator), or download [`index.html`](index.html) and open it in your browser.
2. Pick a template in **Library**, or press **Surprise me**.
3. Change the layers in **Advanced** and choose a motion in **Animate**.
4. Save what your engine needs in **Export**.

Also good for mana, stamina, XP, shields, boss bars, cooldowns and loading bars.

## Features

### Design

A bar is a stack of layers: icon, label, text, frame, segments, shield, health, damage and background.

![The editor with the Fantasy template: layer list on the right, preview on the left](media/editor.png)

- Eight fills, from gradients and stripes to a color that changes with the HP
- Margin, padding, borders and six corner curves for every layer
- Hearts, stars, blocks, gaps and ticks, including half hearts
- System fonts, two built-in pixel fonts, or your own font file
- 14 icons, or your own picture
- Horizontal, vertical, slanted, right-to-left and centered bars
- Pixel art mode with palettes such as Game Boy and PICO-8
- 20 templates

### Animate and preview

Every motion plays on your own bar before you pick it. There are 16, and you can combine two.

![The Animate section with a tile for each motion and a timeline below the preview](media/animate.png)

- Timeline with single frames, scrubbing and slow motion
- All frames side by side
- Hit and Heal buttons to see how the bar reacts
- Game scenes: HUD, above an enemy, or as a boss bar

![A boss bar shown in a small pixel art cave scene](media/scene.png)

### Export

| Export | Formats |
| --- | --- |
| Image | PNG, WebP, JPG, up to 16x, or 1x, 2x and 4x in one ZIP |
| Layers | One transparent PNG per layer, or all as a ZIP with a layout file |
| Sprite sheet | PNG with JSON for Phaser and PixiJS |
| Animation | GIF, animated PNG, or single frames |
| Starter code | Godot 4, Unity, Phaser 3, HTML and CSS |
| Project | JSON, to back up and share your bars |

GIF cannot store half-transparent pixels. Use animated PNG for bars with a glow.

## Good to know

- Bars saved in the browser disappear if you clear your browser data. Save a JSON file of anything important.
- V0.3 was tested in Chrome. If something looks wrong in another browser, or the starter code causes trouble in your engine, please open an issue.

## How it works

Everything is plain HTML, CSS and JavaScript in `index.html`.

- **One renderer.** The preview, thumbnails, animations and exports all use the same canvas function, so what you see is what you save. Export size does not depend on screen scaling.
- **Flat state.** All settings live in one plain object. Undo, autosave, templates and project files are copies of it.
- **Settings from a schema.** Panels are built from `LAYERS` and `VIEWS`. To add a setting, give it a default in `DEFAULTS`, its limits or options, a row in the panel, and use it in the renderer.
- **Own encoders.** GIF, animated PNG and ZIP files are written by the tool itself.

To work on it, edit `index.html` and reload the page.
