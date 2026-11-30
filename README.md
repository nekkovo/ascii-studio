# ASCII Studio

Turn images and 3D models into ASCII art, glitch them, and export stills or looping video. It runs entirely in your browser from one self-contained HTML file, with no install, no server and no tracking.

**▶ Try it: https://nekkovo.github.io/ascii-studio/**

![Chroma 3D look: torus knot in block characters with RGB split](docs/chroma-3d.jpg)

## Features

- **2D images**: drop, paste or browse a PNG, JPG, WebP or GIF.
- **3D models**: four built-in models, or upload your own `.obj` or `.stl` (ASCII and binary). Drag to orbit, scroll to zoom, and choose turntable, multi-angle or tumble motion with light presets.
- **8 styles**: Classic, Contrast, Blocks, Braille, Halftone, Line Art, Etching and Custom (your own ramp or a repeating phrase).
- **Colour**: monochrome themes, original colour, or palettes.
- **6 dithering modes**: Off, Floyd–Steinberg, Atkinson, Bayer 4×4, Bayer 8×8 and Stipple.
- **ASCII | Raw**: show the converted art, or the image or shaded model itself.
- **Glitch FX rack**: RGB shift, slice tear, pixel sort/melt, VHS wave + CRT scanlines, and signal noise. It comes with 5 presets, a seeded Reroll and an animated mode.
- **Export**: copy as text, `.txt`, `.html`, `.png`, and `.mp4` / `.webm` video (360° loops in 3D, animated glitch loops in 2D).
- **8 Quick Looks**, including VHS Glitch and Chroma 3D.

| Raw + Databend | VHS Tape |
|---|---|
| ![Raw image with Databend glitch](docs/raw-databend.jpg) | ![ASCII art with the VHS Tape preset](docs/vhs-tape.jpg) |

## Run it locally

Download `index.html` and open it in a modern browser (Chrome, Edge, Firefox or Safari). It works offline and straight from your disk.

Video export uses the browser's MediaRecorder. It produces MP4 where supported, and WebM otherwise.

## Credits

Designed and directed by nekkovo. Built with Claude (implementation) and Gemini (design briefs and review).
