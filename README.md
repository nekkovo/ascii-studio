<div align="center">

# ▚ ASCII STUDIO

### A pocket signal lab: images, video, 3D and webcam in, glowing type out.

**[▶ Launch the live studio](https://nekkovo.github.io/ascii-studio/)** · runs in your browser · nothing to install

![version](https://img.shields.io/badge/build-R13-22c55e?style=flat-square&labelColor=0b0d10)
![mobile ready](https://img.shields.io/badge/phone%20%26%20tablet-ready-22c55e?style=flat-square&labelColor=0b0d10)
![single file](https://img.shields.io/badge/single%20file-index.html-e8edf5?style=flat-square&labelColor=0b0d10)
![dependencies](https://img.shields.io/badge/dependencies-0-e8edf5?style=flat-square&labelColor=0b0d10)
![privacy](https://img.shields.io/badge/uploads-never%20leave%20your%20machine-22c55e?style=flat-square&labelColor=0b0d10)

![ASCII Studio running: a CCTV feed as green phosphor ASCII on a curved CRT with HUD telemetry, while a hidden red clue flares up only as the rolling scan bar passes over it](docs/hero.gif)

<sub>Live in the studio: a CCTV feed on a phosphor CRT, with a hidden clue that only appears while the rolling scan bar passes over it.</sub>

</div>

---

ASCII Studio turns photos, video clips, 3D models, image sequences and your live webcam into text art. You can then glitch it, push it through a curved CRT, stamp it with found-footage telemetry, and **hide encrypted messages that move, flash and assemble across frames**. Export the result as a still, a vector SVG, an animated GIF, a looping video or a game-ready sprite sheet.

It's a single HTML file. There's no build step, no account and no upload, and once it has loaded it works offline on desktop, iPhone, Android and iPad.

<br>

## ◆ What's new in R13: living clues

A hidden message no longer has to sit still. Choose a **Motion** in the ARG panel and the clue behaves over time, on the stage and in every video, GIF and sprite sheet you export.

![Four ARG motion modes looping side by side on the same 3D scene: Flash blinks the clue for two frames, Stream compiles it from scrambled glyphs, Split shows it in [1/2] and [2/2] pieces, and Scan reveals it under a sweeping beam](docs/arg-motion.gif)

| Motion | What players experience |
|---|---|
| **Static** | The clue is always there (the classic behaviour). |
| **Flash** | A subliminal frame: the clue exists on only 1–2 frames every ~2 s, or on the beat when Audio reactive is on. Players have to pause on exactly the right frame. |
| **Stream** | Write `ERR_04 \| 0x9F2A \| MEET_AT_7` and the segments take turns. Without `\|`, the clue **compiles** out of scrambled hex glyphs, locking left to right like a decoder catching the signal. |
| **Split** | The encoded clue is cut into `[1/3]`, `[2/3]`, `[3/3]` pieces spread across the loop, so nobody can read it from a single screenshot. |
| **Scan** | The clue only exists under a sweeping beam, with a phosphor trail behind it. With the CRT rolling bar on, it rides the bar exactly. |

Every frame is calculated from time alone, so the live preview, MP4, GIF and sprite sheet always hide the same thing in the same frame, and the loops repeat seamlessly. **Copy key** writes down the motion too, including every segment or `[k/N]` chunk, so your puzzle notes stay complete.

<br>

## ◆ R12: studio power tools

<table>
<tr>
<td width="50%" valign="top">

- 🔗 **Share links:** *Copy link* puts your whole look into the URL. Anyone who opens it gets the same settings, while your own images, videos and fonts stay on your device. Links are validated before anything is applied.
- ↶ **Undo / redo:** a 40-step history, where a slider drag counts as one step.
- 🧘 **Zen mode:** press <kbd>F</kbd> to hide the console and show only the art, for presenting or screen recording.
- ✒️ **SVG export:** true vector output with text rows, halftone circles and etched paths. It matches the canvas pixel for pixel.
- 🎞️ **Animated GIF:** a GIF encoder written from scratch (no libraries), with a 256-colour palette, LZW compression, looping and transparency.

</td>
<td width="50%" valign="top">

- 🔍 **Verify as player:** see your frame the way a puzzle-solver would, with single-channel views, greyscale and a contrast-boosted Invert+. It only affects the stage and never touches an export.
- 🖼️ **Image sequences:** select or drop several images and they play as an animation, sorted by file name. Export them as a sprite sheet, GIF or video.
- 🔊 **Audio reactive:** play a track or open the mic, and loudness drives RGB split, tears, noise, CRT jitter and bloom.
- ⚡ **Smooth dragging:** the stage drops to 1× while you drag a slider or orbit a model (an FX frame goes from 43 ms to 4 ms), then snaps back to crisp.

</td>
</tr>
</table>

![Three views of the same frame: what everyone sees, where nothing is visible; the Blue view, revealing a classified-dossier clue hidden at +6 in the blue channel; and Invert+, revealing a +5 levels clue](docs/verify.jpg)
<sub><b>Verify as player:</b> both clues are invisible in the normal view. The Blue view exposes the +6 channel clue, and Invert+ exposes the +5 levels clue.</sub>

<table>
<tr>
<td width="50%"><img src="docs/gif-export.gif" alt="A torus knot in block characters with RGB split, spinning in a seamless loop"><br><sub><b>Made by the built-in GIF encoder:</b> one seamless 3D turn, 480 px at 12 fps.</sub></td>
<td width="50%" valign="top">

**⌨️ Shortcuts**

| Key | Action |
|---|---|
| <kbd>Ctrl/⌘</kbd> <kbd>Z</kbd> | Undo |
| <kbd>Ctrl/⌘</kbd> <kbd>Shift</kbd> <kbd>Z</kbd> · <kbd>Ctrl</kbd> <kbd>Y</kbd> | Redo |
| <kbd>Space</kbd> | Play or pause the 3D turntable, video or sequence |
| <kbd>F</kbd> | Zen mode on/off (<kbd>Esc</kbd> exits) |

</td>
</tr>
</table>

<details>
<summary><b>R11 highlights: the studio fits in your pocket</b></summary>
<br>

![ASCII Studio on three phones: a CCTV feed on a green phosphor CRT, the FX rack open on CRT & HUD, and a 3D blueprint model in the expanded stage](docs/mobile.jpg)

| | |
|---|---|
| **Stage-first layout** | On phones and portrait iPads the canvas stays pinned on top and the controls scroll underneath. iPad landscape and phones held sideways get a side-by-side layout. |
| **Jump bar + Expand** | One-tap pills (01 Source → 06 Export) jump to any section. **Expand** grows the stage to about ¾ of the screen. |
| **Touch gestures** | Finger-sized controls; in 3D, one finger orbits and two fingers pinch to zoom. |
| **Flip camera** | Live Cam switches between front and rear cameras. |
| **Notch-safe** | Full-height `100dvh` layout with safe-area padding. |
</details>

<details>
<summary><b>R10 highlights</b></summary>
<br>

| | |
|---|---|
| **Screen motion** | H-sync jitter, a rolling scan bar and phosphor flicker/drift on the CRT, played back identically in every export. |
| **Backdrops** | Any image behind your art (Cover, Contain or Tile, 10–100% opacity). |
| **Custom clue fonts** | Mono, Stencil, Serif, or any `.ttf` / `.otf` / `.woff` you upload. |
| **Box-free isoluminant clue** | Feathered, anti-aliased edges with no visible box. |
| **New look** | A black, white and silver studio with terminal-green signal lights. |
</details>

<br>

## ◆ The ARG lab

Built for alternate-reality-game and puzzle designers. Each message goes through four stages, and then you can check it the way a player would:

```
  PLAINTEXT ─▶ CIPHER ────────────▶ LAYOUT ────────────▶ STEALTH / ILLUSION ────────▶ MOTION
  "meet at     Caesar·ROT · Atbash   Centered · Stencil   Channel · Levels · Inject    Static · Flash
   sector 7"   Hex · Binary · Morse  Dossier · Tiled      Squint · Anamorphic Slit     Stream · Split
               A1Z26 · Pigpen        Pigpen vector        Isoluminant colour           Scan
                                                                    │
                                       VERIFY AS PLAYER ◀───────────┘   Red · Green · Blue · Gray · Invert+
```

<table>
<tr>
<td width="50%"><img src="docs/arg-dossier.jpg" alt="ROT13 clue in a classified-dossier layout, revealed in green over a halftone image"><br><sub><b>Classified Dossier:</b> a ROT13 clue with header, file ID and barcode, shown with <i>Preview clue</i> on.</sub></td>
<td width="50%"><img src="docs/arg-pigpen.jpg" alt="Pigpen cipher glyphs drawn as vectors over a halftone image"><br><sub><b>Pigpen Vector:</b> real Pigpen glyphs drawn as vector shapes, not a font.</sub></td>
</tr>
</table>

![Left: a sunset with a red/green clue reading MEET AT SECTOR 7. Right: the same frame in greyscale, where the clue disappears](docs/iso-pair.jpg)
<sub><b>Isoluminant:</b> the clue changes hue but not brightness. In colour it's readable; in greyscale (right) it disappears.</sub>

- **Stealth methods:** a ±6 nudge to one colour channel, a near-invisible level lift, or the clue woven into the ASCII characters themselves, so it survives `.txt`, `.html` and `.svg`.
- **Optical illusions:**
  - **Squint:** static up close; it reads when you blur your eyes.
  - **Anamorphic Slit:** a barcode that becomes readable when you tilt the screen almost flat.
  - **Isoluminant:** colour-only text that vanishes in greyscale.
- **Motion:** Flash, Stream, Split and Scan make clues that only exist across time.
- **Copy key** puts a ready-to-paste puzzle note on the clipboard: plaintext, cipher, encoded text, layout, method and motion.

<br>

## ◆ Everything else

<table>
<tr>
<td width="50%" valign="top">

**▸ Five inputs**
- **Image:** drag, paste or browse.
- **Image sequence:** several images at once become an animation.
- **Video:** MP4, WebM or MOV with scrub and half-speed, plus a *CCTV Corridor* demo clip.
- **3D:** built-in models or your own `.obj` / `.stl`, with orbit, turntable and studio lighting.
- **Live Cam:** your webcam as a live ASCII monitor, with mirror, freeze and front/rear switching.

**▸ Eight ways to draw**
- Classic, Contrast, Blocks, Braille, Halftone, Line Art, Etching and Custom (your own character ramp or phrase).
- Mono themes, original colour or curated palettes, over a solid colour or an image backdrop.
- Five dithering modes. Bayer and Stipple stay stable in motion, so turntables don't shimmer.
- **Raw** mode skips the glyphs and runs every effect on the image itself.

</td>
<td width="50%" valign="top">

**▸ The FX rack**
- **Glitch:** RGB split, slice tear, pixel sort/melt, VHS wobble, scanlines and noise, with presets, a seeded *Reroll* and audio reactivity.
- **CRT:** curved glass with bezel and rim light, aperture grille, phosphor bloom, H-sync jitter, rolling bar and flicker.
- **HUD:** camera ID, a REC badge with an `HH:MM:SS:FF` timecode, a status tag and a signal meter. Its colours follow your theme, or you can pick your own.

**▸ Exports**
- Text, `.txt`, `.html`, `.png` and vector `.svg`, with an optional transparent background.
- **Animated `.gif`** and **sprite sheets** for 3D turns, video, sequences and animated FX or clues, ready for Unity, Godot or Unreal.
- **Video** (`.mp4` / `.webm`) with everything baked in.

**▸ Looks & sharing**
- Eight built-in Quick Looks. Save your own, back them up as JSON, or share a look as a link.

</td>
</tr>
</table>

<br>

## ◆ Gallery

| Phosphor CRT + HUD + screen motion | Raw 3D over an image backdrop | ASCII 3D over the same backdrop |
|---|---|---|
| ![Green phosphor CCTV frame on a curved CRT](docs/motion.jpg) | ![Glossy torus knot over a synthwave sunset backdrop](docs/backdrop-3d.jpg) | ![Halftone 3D model in green dots over a synthwave sunset](docs/backdrop-ascii.jpg) |
| **Theme-matched HUD** | **3D with chromatic glitch** | **Raw image + Databend** |
| ![Phosphor-green CRT with matching HUD](docs/phosphor-hud.jpg) | ![Torus knot in block characters with RGB split](docs/chroma-3d.jpg) | ![Glitched 3D spheres scene](docs/raw-databend.jpg) |

<br>

## ◆ Who it's for

> - 🎮 **Indie game devs:** transparent PNGs, GIFs and sprite sheets that drop straight into your engine.
> - 🕵️ **ARG and puzzle designers:** cipher, lay out, hide and animate a clue, then check it the way a player would before you publish.
> - 📼 **Artists, musicians and VJs:** glitchy, audio-reactive, retro-terminal loops with real CRT glow.
> - 🖥️ **Anyone who misses old monitors and found footage.**

<br>

## ◆ Quick start

1. Open the **[live studio](https://nekkovo.github.io/ascii-studio/)** on any device, or download `index.html` and open it in Chrome, Edge, Firefox or Safari.
   On a phone, *Add to Home Screen* puts it one tap away.
2. Pick **Image**, **Video** or **3D Model** at the top and try a sample.
3. Choose a style or a Quick Look, then turn on **05 // FX & ARG** and start breaking things.
4. Export from **06 // Export**, or press **Copy link** to share the look.

<details>
<summary><b>Live Cam or Mic won't start when I open the file locally</b></summary>
<br>

Most browsers only allow the camera and microphone on `https://` or `localhost` pages. The live site works as-is. For a local copy, run `python -m http.server` in the folder and open `http://localhost:8000`.
</details>

<details>
<summary><b>Under the hood</b></summary>
<br>

- Vanilla JavaScript and Canvas 2D in a single file, with no frameworks, CDNs or web fonts.
- A software 3D rasteriser with studio lighting, used for both ASCII and Raw renders.
- The post-processing order is Glitch → HUD → CRT (screen motion → barrel → grille → bloom) → ARG. Every effect is resolution-relative, so the preview, 4K PNGs, sprite frames and videos match.
- ARG motion is a pure function of (clock, fps, loop length), so every export is deterministic and loops cleanly; re-exporting the same GIF gives a byte-identical file.
- The GIF encoder is built in: a median-cut palette per frame and variable-width LZW. Video export uses `MediaRecorder` frame by frame, so clips come out at the length you chose.
- Saved looks, imported JSON and share links all go through the same validator before they're applied.
- The responsive layout is pure CSS (breakpoints at 1140 / 959 / 600 / 360 px, `pointer: coarse` touch sizing). 3D gestures track pointers by `pointerId`, so orbit and pinch work with mouse, pen or fingers.
</details>

<br>

---

<div align="center">
<sub>Designed and directed by <b>nekkovo</b> · built with Claude (implementation) and Gemini (design briefs and review)</sub>
</div>
