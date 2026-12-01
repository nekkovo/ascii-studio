<div align="center">

# ▚ ASCII STUDIO

### A pocket signal lab: images, video, 3D and webcam in, glowing type out.

**[▶ Launch the live studio](https://nekkovo.github.io/ascii-studio/)** · runs in your browser · nothing to install

![version](https://img.shields.io/badge/build-R11-22c55e?style=flat-square&labelColor=0b0d10)
![mobile ready](https://img.shields.io/badge/phone%20%26%20tablet-ready-22c55e?style=flat-square&labelColor=0b0d10)
![single file](https://img.shields.io/badge/single%20file-index.html-e8edf5?style=flat-square&labelColor=0b0d10)
![dependencies](https://img.shields.io/badge/dependencies-0-e8edf5?style=flat-square&labelColor=0b0d10)
![privacy](https://img.shields.io/badge/uploads-never%20leave%20your%20machine-22c55e?style=flat-square&labelColor=0b0d10)

![ASCII Studio: a CCTV feed rendered as green phosphor ASCII on a curved CRT, with REC timecode, rolling scan bar and the green-on-black control rack](docs/hero.jpg)

</div>

---

ASCII Studio turns photos, video clips, 3D models and your live webcam into text art. You can then glitch it, push it through a curved CRT, stamp it with found-footage telemetry, and **hide encrypted messages inside the pixels**. Export the result as a still, a looping video or a game-ready sprite sheet.

It's a single HTML file. There's no build step, no account and no upload, and once it has loaded it works offline. It runs on your desktop, iPhone, Android phone or iPad.

<br>

## ◆ What's new in R11: the studio fits in your pocket

![ASCII Studio on three phones: a CCTV feed on a green phosphor CRT, the FX rack open on CRT & HUD, and a 3D blueprint model in the expanded stage](docs/mobile.jpg)

| | |
|---|---|
| **Stage-first layout** | On phones and portrait iPads the canvas stays pinned on top and the controls scroll underneath, so every tweak updates the visible art live. iPad landscape and phones held sideways get a side-by-side layout. |
| **Jump bar + Expand** | One-tap pills (01 Source → 06 Export) jump straight to any section. **Expand** grows the stage to about ¾ of the screen for close inspection, and **Split** brings the controls back. |
| **Touch gestures** | Finger-sized buttons and sliders, and sliders that don't fight vertical scrolling. In 3D, one finger orbits the model and two fingers pinch to zoom. |
| **Flip camera** | Live Cam switches between the front and rear cameras. Mirror turns off automatically for the rear camera. |
| **Notch-safe** | Full-height `100dvh` layout with safe-area padding, so nothing hides under the notch, the home bar or the address bar. |

<details>
<summary><b>R10 highlights</b></summary>
<br>

| | |
|---|---|
| **Screen motion** | H-sync jitter, a rolling scan bar and phosphor flicker/drift on the CRT. Videos and sprite sheets play them back identically every time. |
| **Backdrops** | Put any image behind your art (Cover, Contain or Tile, 10–100% opacity). ASCII glyphs float over it, and Raw renders composite on top of it. |
| **Custom clue fonts** | Set hidden messages in Mono, Stencil, Serif, or any `.ttf` / `.otf` / `.woff` you upload. |
| **Box-free isoluminant clue** | The colour-only illusion now has feathered, anti-aliased edges and no visible box. |
| **New look** | A black, white and silver studio with classic terminal-green signal lights. |
</details>

<br>

## ◆ The ARG lab

Built for alternate-reality-game and puzzle designers. Each message goes through three stages:

```
  PLAINTEXT ──▶ CIPHER ──────────────▶ LAYOUT ─────────────▶ STEALTH / ILLUSION
  "meet at      Caesar·ROT · Atbash     Centered · Stencil      Channel · Levels · ASCII Inject
   sector 7"    Hex · Binary · Morse    Dossier · Tiled         Squint · Anamorphic Slit
                A1Z26 · Pigpen          Pigpen vector           Isoluminant colour
```

<table>
<tr>
<td width="50%"><img src="docs/arg-dossier.jpg" alt="ROT13 clue in a classified-dossier layout, revealed in green over a halftone image"><br><sub><b>Classified Dossier:</b> a ROT13 clue with header, file ID and barcode, shown here with <i>Preview clue</i> on.</sub></td>
<td width="50%"><img src="docs/arg-pigpen.jpg" alt="Pigpen cipher glyphs drawn as vectors over a halftone image"><br><sub><b>Pigpen Vector:</b> real Pigpen glyphs drawn as vector shapes, not a font.</sub></td>
</tr>
</table>

![Left: a sunset with a red/green clue reading MEET AT SECTOR 7. Right: the same frame in greyscale, where the clue disappears](docs/iso-pair.jpg)
<sub><b>Isoluminant:</b> the clue changes hue but not brightness. In colour it's readable; in greyscale (right) it disappears.</sub>

- **Stealth methods:** a ±6 nudge to one colour channel, a near-invisible level lift, or the clue woven into the ASCII characters themselves. Exported PNGs keep it exact.
- **Optical illusions:**
  - **Squint:** looks like static up close and reads as a word when blurred.
  - **Anamorphic Slit:** a stretched scanline barcode that becomes readable when you tilt the screen almost flat.
  - **Isoluminant:** colour-only text that vanishes in greyscale.
- **Copy key** puts a ready-to-paste puzzle note on the clipboard: plaintext, cipher, encoded string and settings.

<br>

## ◆ Everything else

<table>
<tr>
<td width="50%" valign="top">

**▸ Four inputs**
- **Image:** drag, paste or browse.
- **Video:** MP4, WebM or MOV with scrub and half-speed, plus a *CCTV Corridor* demo clip.
- **3D:** built-in models or your own `.obj` / `.stl`, with orbit, turntable and studio lighting.
- **Live Cam:** your webcam as a live ASCII monitor, with mirror, freeze and a front/rear camera switch on phones.

**▸ Eight ways to draw**
- Classic, Contrast, Blocks, Braille, Halftone, Line Art, Etching and Custom (your own character ramp or phrase).
- Mono themes, original colour or curated palettes, over a solid colour or an image backdrop.
- Five dithering modes. Bayer and Stipple stay stable in motion, so turntables don't shimmer.
- **Raw** mode skips the glyphs and runs every effect on the image itself.

</td>
<td width="50%" valign="top">

**▸ The FX rack**
- **Glitch:** RGB split, slice tear, pixel sort/melt, VHS wobble, scanlines and noise, with five presets and a seeded *Reroll*.
- **CRT:** curved glass with bezel and rim light, aperture grille, phosphor bloom, and the new screen motion.
- **HUD:** camera ID, a REC badge with a pulsing LED and an `HH:MM:SS:FF` timecode, a status tag, and a signal meter that drops as the glitch gets heavier. Its colours follow your theme, or you can pick your own.

**▸ Exports**
- Text, `.txt`, `.html` or `.png`, with an optional transparent background.
- **Sprite sheets** of 8, 12 or 16 frames (3D turns, video or glitch loops), ready for Unity, Godot or Unreal.
- **Video** (`.mp4` / `.webm`) with all effects baked in.

**▸ Looks**
- Eight built-in Quick Looks. Save your own, and export or import the whole collection as JSON.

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

> - 🎮 **Indie game devs:** transparent PNGs and sprite sheets that drop straight into your engine.
> - 🕵️ **ARG and puzzle designers:** cipher, lay out and hide a clue, then preview it before you publish.
> - 📼 **Artists, musicians and VJs:** glitchy, retro-terminal loops with real CRT glow.
> - 🖥️ **Anyone who misses old monitors and found footage.**

<br>

## ◆ Quick start

1. Open the **[live studio](https://nekkovo.github.io/ascii-studio/)** on any device, or download `index.html` and open it in Chrome, Edge, Firefox or Safari.
   On a phone, *Add to Home Screen* puts it one tap away.
2. Pick **Image**, **Video** or **3D Model** at the top and try a sample.
3. Choose a style or a Quick Look, then turn on **05 // FX & ARG** and start breaking things.
4. Export from **06 // Export**.

<details>
<summary><b>Live Cam won't start when I open the file locally</b></summary>
<br>

Most browsers only allow the webcam on `https://` or `localhost` pages. The live site works as-is. For a local copy, run `python -m http.server` in the folder and open `http://localhost:8000`.
</details>

<details>
<summary><b>Under the hood</b></summary>
<br>

- Vanilla JavaScript and Canvas 2D in a single file, with no frameworks, CDNs or web fonts.
- A software 3D rasteriser with studio lighting, used for both ASCII and Raw renders.
- The post-processing order is Glitch → HUD → CRT (screen motion → barrel → grille → bloom) → ARG. Every effect is resolution-relative, so the preview, 4K PNGs, sprite frames and videos match.
- Video export uses `MediaRecorder` and captures frame by frame, so clips come out at the length you chose.
- Saved looks live in `localStorage` and are validated when they're imported.
- The responsive layout is pure CSS (media-query breakpoints at 1140 / 959 / 600 / 360 px, `pointer: coarse` touch sizing). 3D gestures track pointers by `pointerId`, so orbit and pinch work with mouse, pen or fingers.
</details>

<br>

---

<div align="center">
<sub>Designed and directed by <b>nekkovo</b> · built with Claude (implementation) and Gemini (design briefs and review)</sub>
</div>
