# DITHERER

Turn any image into a dithered 2-bit picture or animated GIF, in a small palette of your choice, with a PC-98-style interface. It runs entirely in your browser: nothing is uploaded and there is nothing to install.

![Ditherer screenshot](docs/screenshot.png)

The look is inspired by the dithered GIFs on [fauux.neocities.org](https://fauux.neocities.org/).

## Features

**Palette**
- Three colours: background, lowlight and highlight, plus an optional extra ink.
- A tone ramp that decides how the colours stack from dark to light.
- 22 preset palettes. Click an active preset again to invert the picture.
- **+ Make Palette** lets you name and save your own palettes (kept in your browser).

**Dithering**
- Ordered methods:
  - Bayer matrix at 2×2, 4×4, 8×8 or 16×16.
  - Cluster dot and 45° halftone.
  - Horizontal, vertical and diagonal line screens.
  - Blue noise, gradient noise, white noise, or a plain threshold.
- Error diffusion: Floyd–Steinberg, Atkinson, Jarvis–Judice–Ninke, Stucki, Burkes, Sierra, two-row Sierra and Sierra Lite.
- Cell scale, **Pixel size** for chunky low-res blocks, bias and noise.
- **Boil** re-dithers every frame so even a still image shimmers.

**Cleaning up difficult images**
- Background removal by colour, by bright areas or by dark areas.
- Mask brush to hide or restore areas.
- Black point, white point, gamma, brightness and contrast, with auto levels.
- Equalise and an even-lighting filter for uneven light.
- Smooth, sharpen, glow and vignette.
- A pixel pencil in the palette colours to paint out stray pixels, with undo.

**GIFs**
- Add several images as frames. Animated GIFs split into frames in Chrome and Edge.
- Set how long each frame holds.
- Transitions: cut, crossfade, dither dissolve, dither wipe, fade via background.

**Animation & Effects**
- Pulse fade to black.
- Flashing colours.
- Row-tear, streak, wave and shake distortion.
- VHS tracking roll.
- TV static, which can be confined to a masked area.
- Glitch slices, scanlines and despeckle.

**Export**
- Looping GIF, or the current frame as a PNG.
- 1× to 4× pixel scaling.
- Optional transparent background.

## Using it

Open `index.html` in a modern browser, or visit the hosted copy (see below). Then:

1. Add images by dropping them onto the page, pasting them, or using **+ Add images**.
2. Pick a palette and a dither method.
3. Clean the picture up with the Brightness and Contrast and the Vignetting and Mask menus.
4. Press **Animate** to preview, then **Export**.

Keyboard shortcuts:

| Key | Action |
|---|---|
| Space | Animate / pause |
| ← / → | Previous / next frame |
| B | Pixel pencil |
| E | Unpaint |
| H | Mask − |
| R | Mask + |
| I | Pick background colour |
| [ / ] | Brush size down / up |
| Ctrl+Z | Undo |

## Hosting on GitHub Pages

1. Create a new repository on GitHub and upload everything in this folder, keeping the `fonts` and `docs` folders.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`, and save.
4. After a minute or so the tool is live at `https://<your-username>.github.io/<repository-name>/`.

To run it locally instead, open `index.html` directly, or serve the folder with any static server, for example `python3 -m http.server`.

## Files

```
index.html                         the whole app: HTML, CSS and JavaScript, no dependencies
fonts/Px437_DOS-V_re_JPN30.ttf     interface font
fonts/FONT-LICENSE.md              font credit and licence
docs/screenshot.png                screenshot for this README
LICENSE                            licence for the code
```

## Credits

- Interface font: **Px437 DOS/V re. JPN30** from [The Ultimate Oldschool PC Font Pack](https://int10h.org/oldschool-pc-fonts/) by VileR, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See `fonts/FONT-LICENSE.md`.
- Visual inspiration: [fauux.neocities.org](https://fauux.neocities.org/).

## Licence

The code is released under the MIT License (see `LICENSE`). The font keeps its own CC BY-SA 4.0 licence.
