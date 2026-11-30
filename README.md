# ASCII Studio

**A pocket signal lab for turning anything into text art.**
Feed it a photo, a video clip, a 3D model or your live webcam, and it comes back as type: ASCII, Braille, halftone or etching. From there you can tear it up with glitch FX, push it through a curved CRT monitor, stamp it with security-camera telemetry and hide a secret message inside the pixels. Then export it as a still, a looping video or a game-ready sprite sheet.

Everything runs in one HTML file, right in your browser. There's nothing to install, no account and no upload: your images never leave your machine.

### **▶ [Open ASCII Studio](https://nekkovo.github.io/ascii-studio/)**

![A CCTV corridor rendered in ASCII on a curved CRT, with REC timecode and signal telemetry](docs/hero.jpg)

---

## Why it exists

Most ASCII converters stop at "image in, text out." ASCII Studio is built for people who want a mood and a finished asset, for example:

- **Indie game devs:** transparent PNGs and sprite sheets that drop straight into Unity, Godot or Unreal.
- **ARG and puzzle designers:** hide a clue in one colour channel or inside the text itself, and preview it before you publish.
- **Artists, musicians and VJs:** glitchy, retro-terminal loops with a CRT glow, exported as MP4.
- **Anyone who likes the look of old monitors and found footage.**

## What it can do

**Four kinds of input**
- **Images:** drag in, paste or browse for a PNG, JPG, WebP or GIF.
- **Video:** MP4, WebM, MOV or OGV, with play, scrub and half-speed controls. There's also a built-in *CCTV Corridor* demo clip.
- **3D models:** four procedural models, or your own `.obj` / `.stl`. Drag to orbit, scroll to zoom, and choose turntable, multi-angle or tumble motion with studio lighting presets.
- **Live Cam:** turn your webcam into a live ASCII monitor, with mirror and freeze-frame.

**Eight ways to draw**
- Classic, Contrast, Blocks, Braille, Halftone, Line Art, Etching and Custom (your own character ramp, or a phrase that fills the shape).
- Monochrome themes, original colour or curated palettes (Game Boy, Blueprint, Cyberpunk, Riso…), over a solid colour or your own backdrop image.
- Six dithering modes: Floyd–Steinberg, Atkinson, Bayer 4×4/8×8 and Stipple. The ordered and stipple modes stay stable in motion, so 3D turntables don't shimmer.
- **Raw** mode skips the text and runs the FX on the image itself.

**The FX & ARG rack**
- **Glitch:** RGB split, slice tear, pixel sort/melt, VHS wobble, scanlines and signal noise, plus five presets and a seeded *Reroll*. It can be animated.
- **CRT & HUD:** a curved glass screen with bezel and rim light, an RGB aperture grille, phosphor halation, and a full security-camera overlay. The overlay has a camera ID, a REC badge with an `HH:MM:SS:FF` timecode, a status line and a signal meter that drops as the glitch gets heavier. Its colours match your theme automatically, or you can pick your own. Screen-motion controls add H-sync jitter, a rolling scan bar and phosphor flicker, and they play back identically in every export.
- **ARG Clue:** encode a message first (Caesar/ROT, Atbash, hex or binary, Morse, A1Z26 or vector Pigpen) and set it in one of five layouts, such as a classified dossier or a tiled watermark, in a mono, stencil, serif or uploaded font. Then hide it: in the red or blue channel, as a near-invisible level lift, woven into the ASCII text, or as an optical illusion that appears when you squint, tilt the screen or view it in colour only. A reveal button shows exactly where it sits.

**Exports**
- Copy as text, `.txt`, `.html` or `.png`, optionally with a transparent background.
- Sprite sheets with 8, 12 or 16 frames in 4 or 8 columns, covering a 3D turn, a video clip or glitch frames.
- `.mp4` / `.webm` video: 3D turntables, video clips, live webcam feeds and animated glitch loops, all with your effects baked in.

**Your looks, saved**
- Eight built-in Quick Looks, such as Swiss Editorial, Phosphor CRT, VHS Glitch and Chroma 3D.
- **+ Save Look** keeps your own looks in the browser, and you can export or import the whole collection as JSON.

| Theme-matched HUD | 3D with chromatic glitch | Raw image + Databend |
|---|---|---|
| ![Phosphor-green CRT with matching HUD](docs/phosphor-hud.jpg) | ![Torus knot in block characters with RGB split](docs/chroma-3d.jpg) | ![Glitched 3D spheres scene](docs/raw-databend.jpg) |

## Quick start

1. Open the [live site](https://nekkovo.github.io/ascii-studio/), or download `index.html` and open it in Chrome, Edge, Firefox or Safari.
2. Pick **Image**, **Video** or **3D Model** at the top, then try a sample.
3. Choose a style, try a Quick Look, and turn on **05 // FX & ARG** to start breaking things.
4. Export from **06 // Export**.

**About Live Cam:** most browsers only allow the webcam on `https://` or `localhost` pages. The live site works out of the box. If you're running the file locally and the camera is blocked, run `python -m http.server` in the folder and open `http://localhost:8000`.

## Credits

Designed and directed by nekkovo. Built with Claude (implementation) and Gemini (design briefs and review).
