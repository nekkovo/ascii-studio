# ASCII Studio

Turn images, video and 3D models into ASCII art, glitch them, dress them as CRT/CCTV footage, hide ARG clues in them, and export stills, sprite sheets or looping video. It runs entirely in your browser from one self-contained HTML file, with no install, no server and no tracking.

**▶ Try it: https://nekkovo.github.io/ascii-studio/**

![Chroma 3D look: torus knot in block characters with RGB split](docs/chroma-3d.jpg)

## Features

- **Images**: drop, paste or browse a PNG, JPG, WebP or GIF.
- **Video**: load an MP4, WebM, MOV or OGV, or use the built-in CCTV Corridor demo clip. Play/pause, scrub with timecode, and 0.5× / 1× speed.
- **3D models**: four built-in models, or upload your own `.obj` or `.stl` (ASCII and binary). Drag to orbit, scroll to zoom, and choose turntable, multi-angle or tumble motion with light presets.
- **8 styles**: Classic, Contrast, Blocks, Braille, Halftone, Line Art, Etching and Custom (your own ramp or a repeating phrase).
- **Colour**: monochrome themes, original colour, or palettes.
- **6 dithering modes**: Off, Floyd–Steinberg, Atkinson, Bayer 4×4, Bayer 8×8 and Stipple.
- **ASCII | Raw**: show the converted art, or the image or shaded model itself.
- **FX & ARG rack** (three tabs behind one master switch):
  - **Glitch**: RGB shift, slice tear, pixel sort/melt, VHS wave + scanlines, and signal noise, with 5 presets, a seeded Reroll and an animated mode.
  - **CRT & HUD**: screen curvature and vignette, phosphor bloom, and editable CCTV corner stamps (camera label, REC ● timecode, error line).
  - **ARG Clue**: hide a clue in one colour channel, as a near-invisible level lift, or inside the ASCII text itself, with an on-screen reveal preview.
- **Export**: copy as text, `.txt`, `.html`, `.png` (optionally with a transparent background), sprite sheets (8/12/16 frames, 4 or 8 columns) for game engines, and `.mp4` / `.webm` video (3D turntables, video clips, animated glitch loops).
- **Quick Looks**: 8 built-in looks plus your own saved looks (+ Save Look), stored in the browser and exportable/importable as JSON.

| Raw + Databend | VHS Tape |
|---|---|
| ![Raw image with Databend glitch](docs/raw-databend.jpg) | ![ASCII art with the VHS Tape preset](docs/vhs-tape.jpg) |

![Video mode with CRT curvature, bloom and CCTV HUD stamps](docs/crt-hud.jpg)

## Run it locally

Download `index.html` and open it in a modern browser (Chrome, Edge, Firefox or Safari). It works offline and straight from your disk.

Video export uses the browser's MediaRecorder. It produces MP4 where supported, and WebM otherwise.

## Credits

Designed and directed by nekkovo. Built with Claude (implementation) and Gemini (design briefs and review).
