<p align="center">
  <img src="./assets/icon.webp" width="104" alt="Duo Mockup Studio">
</p>

<h1 align="center">Duo Mockup Studio</h1>

<p align="center">
  A lightweight 3D mockup studio for foldable devices, built for designers.
</p>

<p align="center">
  <strong>English</strong> &nbsp; / &nbsp; <a href="./README.zh-Hans.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest/download/Duo-Mockup-Studio-v1.0.0-arm64.dmg"><img src="./assets/mac-en.png" alt="Download for macOS" width="256"></a>
  <br>
  <sub>Apple Silicon · macOS 13 or later · <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest">Release notes</a> · <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest/download/Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256">SHA-256</a></sub>
</p>

![The Solstice clock design spanning both halves of a device in Book posture](./assets/hero.png)

## One design, from phone to laptop

Watch the cover screen open into a tablet, turn upright and fold into a laptop. This 10-second clip comes straight from the **Posture Showcase** preset.

[![Animated preview of the Posture Showcase export](./assets/showcase.gif)](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-demo.mp4)

[Download the original MP4](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-demo.mp4) · 1080p · 60 fps

## Work with your own screens

- **Replace a set of designs.** Drop in three files in any order. Duo matches them to **Cover Portrait**, **Inner Landscape** and **Inner Portrait** by size and aspect ratio. It asks for your input only if a match is unclear or multiple files match the same screen. Separate Tent artwork stays in place.
- **Clear all artwork.** Click **Clear All** next to **Manage Artwork** to remove all designs and screen recordings, including separate Tent artwork. Press ⌘Z to undo a clear or a batch replacement.
- **Set the angle.** Drag the hinge, orbit with the view gizmo or enter exact rotation values. Compare closed and open devices side by side.
- **Prepare a presentation.** Copy a transparent PNG, export several postures at once or render a video. The editing controls stay out of the frame.

![The macOS editor with the view gizmo, posture toolbar and inspector](./assets/editor.png)

## Six device postures

Closed and Tent now share the same portrait cover artwork by default. To use a landscape design in Tent, enable **Separate Tent Artwork** under **Manage Artwork → Cover**. Turning it off keeps the landscape file for later. The four other postures use the inner display.

| Closed | Tent | Landscape |
| :---: | :---: | :---: |
| ![Closed](./assets/closed.png) | ![Tent](./assets/tent.png) | ![Landscape](./assets/landscape.png) |
| **Book** | **Portrait** | **Laptop** |
| ![Book](./assets/book.png) | ![Portrait](./assets/portrait.png) | ![Laptop](./assets/laptop.png) |

## Motion presets

| Preset | Default length | Motion |
| --- | ---: | --- |
| Elegant Unfold | 4 s | Start on the cover and ease into a flat, front-facing view. |
| Sway | 6 s | Sweep 25° to either side and return to the starting angle. |
| Orbit | 8 s | Turn through 360° at constant speed. |
| Posture Showcase | 10 s | Open from the left, turn upright and fold into a laptop. |

Also available in the motion picker are Float, Rotate, Half Fold, Dolly In and Compare Postures. Use Fixed Camera to keep the device still while a screen recording plays.

## Shortcuts

| Action | Gesture or shortcut |
| --- | --- |
| Fold or unfold | Drag the device |
| Rotate freely / constrain to one axis | Hold Space / Space + ⇧ and drag |
| Roll / switch to a standard view | Drag the navigation ring / click an axis tip |
| Zoom / fit | Scroll or pinch / ⌘0 |
| Return to front view | Double-click the canvas |
| Play or pause video | Tap Space |
| Copy transparent PNG / copy with background | ⌘C / ⇧⌘C |
| Paste artwork / export | ⌘V / ⌘E |
| Undo / redo | ⌘Z / ⇧⌘Z |
| Clean preview / cancel | Tab / Esc |
| Settings | ⌘, |

## Installation

Duo Mockup Studio v1.0.0 runs on Apple Silicon Macs with macOS 13 or later. This build is signed ad hoc and has not been notarized by Apple. Gatekeeper may prevent it from opening.

1. Download the [macOS disk image](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-arm64.dmg) and its [SHA-256 file](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256) to the same folder.
2. In that folder, run `shasum -a 256 -c Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256` in Terminal and check for `OK`.
3. Open the verified DMG and drag Duo Mockup Studio into Applications.

## Release notes

This build adds **Clear All** and one-step batch replacement. It also fixes washed-out colors in H.264 and HEVC video exports so they more closely match the image preview.

[Version 1.0.0](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/tag/v1.0.0) · [Changelog](./CHANGELOG.md)

## Feedback

[Open an issue](https://github.com/ux-zuoyin/Duo-Mockup-Studio/issues) with your macOS version, Mac chip and steps to reproduce the problem. Remove private designs and file paths before sharing screenshots.

---

© 2026 [Zuoyin](https://zuoyindesign.cn) · Duo Mockup Studio

3D models supplied by [UnknownOrigin](https://sketchfab.com/UnknownOrigin) on Sketchfab · [Night Sky](https://sketchfab.com/3d-models/apple-iphone-duo-fold-night-sky-2026-animated-8dc41fb71bba4b99aa60f8186793f849) · [Star White](https://sketchfab.com/3d-models/apple-iphone-duo-fold-star-white-2026-animated-240492141edd4594ae13082a7fcbbb29) · [Model license](https://sketchfab.com/licenses)

Permission to distribute the models within this app remains unconfirmed. The models remain the property of their rights holders. Extracting, reproducing, republishing, retransmitting, redistributing or otherwise using them as standalone files is prohibited. These are unofficial device visualizations. Apple is not affiliated with this project.
