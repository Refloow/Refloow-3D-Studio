<h1 align="center">
Refloow 3D Studio Official GitHub Repository
</h1>
<p align="center">
<img width="150" height="150" alt="Refloow 3D Studio cat and cube logo" src="https://github.com/user-attachments/assets/05f28325-d6cf-4b1e-adce-9e6e6e1f47e5" />
</p>

**Refloow 3D Studio** is a desktop app for 3D modeling, sculpting, texture painting, rigging, and animation. The geometry engine is written in Rust, and everything runs locally and offline. OPEN BETA 0.9.0

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0.html)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2022.12-brightgreen)](https://nodejs.org/)
[![Rust](https://img.shields.io/badge/Rust-WebAssembly-654ff0)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/version-0.9.0-orange)](package.json)
[![Latest Release](https://img.shields.io/github/v/release/Refloow/Refloow-3D-Studio)](https://github.com/Refloow/Refloow-3D-Studio/releases)
![Views](https://hitscounter.dev/api/hit?url=https%3A%2F%2Fgithub.com%2FRefloow%2FRefloow-3D-Studio&label=Views&icon=eye-fill&color=%23198754&message=&style=flat&tz=UTC)
[![Discord](https://img.shields.io/badge/Discord-Refloow-5865F2)](https://discord.com/invite/nNSDPvKBjt)

meow meow, build good very big models, written in rust, professional results, 0 learning needed!

<p align="left">
  <a href="https://apps.microsoft.com/detail/9NBFF1KNP07S">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Find Refloow 3D Studio on Microsoft Store" height="45" />
  </a>
  <a href="https://snapcraft.io/refloow-3d-studio">
    <img src="https://snapcraft.io/static/images/badges/en/snap-store-black.svg" alt="Get it from the Snap Store" height="45" />
  </a>
</p>

<img width="1917" height="1026" alt="Screenshot 2026-12-27 023604" src="https://github.com/user-attachments/assets/d0f0daf0-c9ec-4466-ad50-1012d0601ebd" />

We don't use Blender around here. Its name definitely fits, because one wrong button press destroys your model just like an actual blender. Here, feel like Michelangelo he didn't need microwaves and kitchen appliances to make good 3D art!

> [!IMPORTANT]
> If you find this tool useful, leave a star on GitHub (it is free) to support my work and help others discover the software.
> You can download Windows, macOS, and Linux builds from https://github.com/Refloow/Refloow-3D-Studio/releases

### Links
[**Resources and socials**](https://linktr.ee/Refloow) | [**Report a Bug / Request Feature**](https://github.com/Refloow/Refloow-3D-Studio/issues) | [**Other Refloow Software**](https://refloow.com/open-source-software) | [**Community Discord Server**](https://discord.com/invite/nNSDPvKBjt)

| **SCULPT** | **ANIMATE** |
| :---: | :---: |
| <img width="1913" height="1027" alt="Screenshot 2026-12-27 024307" src="https://github.com/user-attachments/assets/8f4cce56-d22d-4d7b-b59a-992cf85e7de2" />| <img width="1911" height="1027" alt="Screenshot 2026-12-27 024344" src="https://github.com/user-attachments/assets/c677f9eb-7961-4d15-886b-0fa0f395c0e8" /> |
| **TEXTURE** | **EDIT** |
| <img width="1912" height="1030" alt="Screenshot 2026-12-27 024706" src="https://github.com/user-attachments/assets/1185898a-eb5d-4a96-8595-f56c06a5d604" /> | <img width="2542" height="1371" alt="Screenshot 2026-12-27 031859" src="https://github.com/user-attachments/assets/87b52c64-004c-42c3-9389-d211d7442906" /> |

## Features

### Privacy & Freedom

* No watermarks
* No ads
* Free forever
* No logins or accounts
* No data collection or server-side uploads
* Fully offline local modeling, texturing, and animation
* Open source and transparent

### Building Models & Organizing Scenes

* Start with a cube, sphere, cylinder, cone, tree, or cloud. Select an existing part before adding another to stack them.
* Adjust the construction settings of rounded boxes, rings, and prisms. A blank scene uses 72 segments around spheres and 96 around cylinders and cones.
* Add Bonky as a single object or open his 39-part project to edit individual features, right down to his smile and cube charm.
* Move, resize, and rotate by dragging, using sliders, or typing values for each axis. Duplicate, delete, recolor, or reset individual parts.
* Search the scene list for small or hidden parts. Click the pencil, edit the name in the properties panel, or press `F2` to rename a part. Clear the field to restore its original label.

### Precision Modeling & Measurement

* Type dimensions in millimeters, centimeters, meters, inches, or feet. You can enter calculations like `12cm + 5mm` and `(1/8)in` directly into a size field.
* Lock proportions, constrain movement to an axis, and snap positions and rotations.
* Align a part to the ground, the world origin, or another part. Match centers, corners, or sides and set the gap between them.
* Repeat parts in a line, grid, or circle, or make a mirrored copy. Each copy stays editable. Undo the entire pattern in one step.
* Measure between surface points, vertices, or edge midpoints. Hover over the distance to see the difference along X, Y, and Z.

### Mesh Editing & Solid Tools

* Select vertices, edges, or triangles. Extend a selection across a flat patch, drag it in the viewport, or enter a precise offset, scale, or rotation.
* Extrude faces, inset triangles, subdivide, flip normals, paint faces, and delete geometry.
* Split edges, flip a shared diagonal, merge vertices, and fill a triangle by picking three corners.
* Cut a hole with **Subtract**, fuse parts with **Union**, or keep their overlap with **Intersection**. Split or trim a solid along a plane, create a convex hull, or simplify a dense mesh.
* Bend, twist, taper, solidify, or round a shape with subdivision. Preview changes before applying them.
* Weld nearby points, clean up collapsed triangles, and check for open boundaries, non-manifold edges, inconsistent winding, and zero-area faces.

### Sculpting & Shading

* Pull a shape into place with **Grab**. Build up or cut into the surface with **Draw**, **Inflate**, and **Carve**.
* Sharpen a crease with **Pinch**, level a surface with **Flatten**, or soften it with **Smooth**.
* Adjust brush size and strength. Mirror strokes across the local X axis to sculpt both sides of a face at once.
* Subdivide a part for finer brush work. Choose flat, smooth, or automatic shading to control how light falls across the mesh.

### Texturing & 3D Painting

* Start with **Walnut**, **Marble**, **Brick**, **Linen**, **Steel**, **Granite**, or **Checker**, or import a local PNG, JPEG, or WebP image.
* Choose automatic box mapping, blended projection for curves, or directional projection for flat surfaces. Adjust repeat, rotation, offset, roughness, and metallic finish.
* Paint directly on a model with adjustable radius, flow, and hardness. Sample an existing color, erase a stroke, or clear the paint on one part.
* Change the base texture without losing your brushwork. Each textured part has an automatic UV layout and one paint layer.
* Save the combined texture as a PNG or embed it in a GLB with the model.

### Rigging & Keyframe Animation

* Bind a rigid joint to a part, name it, and choose its parent. Move a character’s arm and the attached paw follows.
* Place the pivot at the center, top, or bottom of a part, pick a point on the model, or enter exact coordinates. Toggle the skeleton and return to the rest pose.
* Scrub the timeline, edit rotation and translation, set or delete keys, and reset a pose. Choose **Linear**, **Smooth**, or **Step** interpolation.
* Apply a **Turntable**, **Wave**, or **Bounce** loop, or try Bonky’s built-in waving rig.
* Set the end frame from 4 to 1,800 and play at 12, 24, 30, or 60 fps. Each project currently holds one clip with one rigid joint per animated part.

### Projects, Autosave & Workspace

* Switch between dark and light themes. Dark mode is the default.
* Orbit, pan, zoom, frame the scene, or isolate a part. Switch between front, side, top, and 3D views. Toggle the work grid, wireframe, and automatic rotation.
* Open **Help → Graphics** to see which renderer is active. Use **Fast preview** while editing a large scene and switch back to display resolution for a final image.
* Studio keeps up to 20 recent projects locally and up to 80 edits in the current undo history, subject to memory limits. Save a project file to keep a separate backup.

### Import, Export & Rendering

| Format | Open | Export | What it contains |
| :--- | :---: | :---: | :--- |
| `.REF3D` | Yes | Yes | Editable scene, named parts, mesh changes, paint, rig, and keyframes |
| `.obj` | Yes | Yes | Geometry in the rest pose. Imported geometry becomes one part. |
| `.glb` | No | Yes | glTF model with colors, textures, material settings, and animation where present |
| `.png` | As a texture | Yes | Transparent viewport image of the current pose or a part’s texture map |

OBJ import reads geometry and ignores external materials and UVs. Save the editable project before exporting if you plan to keep working on the model.

### Experimental Prompt Generation

The **Generate** tab is hidden in v0.9. Developers can enable it in `web/index.html` to try the offline preset parser or connect a compatible local GGUF model through `llama-cli`. The model and CLI are separate downloads. Generated parts use the same editing tools as parts you add by hand.

## Quick Start Guide

1. **Download** a build from the [Releases](https://github.com/Refloow/Refloow-3D-Studio/releases) page (or follow the [source installation guide](#dev-installation-compiling-from-source)).
2. **Open** **Build → Bonky → Edit** to move and edit his 39 parts independently (or choose **Build → Start blank** to model from scratch).
3. **Rename parts** by searching for `Collar`, selecting it, pressing `F2`, typing a new name, and pressing `Enter`.
4. **Paint directly on the model** by opening **Paint**, picking a color, and brushing onto any surface. Hold `Shift` while brushing to erase.
5. **Animate** by opening **Animate → Rig Bonky · Happy wave** and pressing **Play**.
6. **Save and export** anytime with `Ctrl + S` to keep an editable `.refloow` project, export a transparent **PNG** of the current pose, or export **GLB** to keep textures and animation.

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Open a project or OBJ | `Ctrl + O` |
| Save an editable project copy | `Ctrl + S` |
| Undo / Redo | `Ctrl + Z` / `Ctrl + Shift + Z` |
| Rename the selected part | `F2` |
| Confirm / Cancel a rename | `Enter` / `Esc` |
| Add or remove faces from a selection | `Shift + Click` |
| Orbit over a model | `Alt + Drag` |
| Orbit over the background | Left drag |
| Pan / Zoom | Right drag / Scroll |
| Smooth while sculpting | Hold `Shift` as you start a stroke |
| Erase while painting | `Shift + Drag` |
| Play or pause in Animate | `Space` |
| Step backward or forward one frame | `Left` / `Right` Arrow |

On macOS, use `Cmd` in place of `Ctrl`. Click the viewport before using playback shortcuts if a text field or button has focus.

## Philosophy

### Regarding the logo~

The cube is the holy grail of 3D modeling, and every artist loves cats. Naturally, cats hate loud blenders, vacuum cleaners, and kitchen appliances altogether and so do people starting to learn 3d modeling. Plus, this program is written in Rust and since it's a public secret that the furry community is one of the biggest forces in Rust programming, having a cat mascot makes contributors feel right at home. On top of that, for those artists that also have a cat, it is well known that cats like walking on their owners keyboards, and here we built the program in a way so even a cat walking on a keyboard typing can make a 3d model!

> [!IMPORTANT]
> ## Note on File Headers & AI Defense
>
> If you are exploring the source code, you will notice dense block comments at the very top of each file that look like LLM system instructions (e.g., `Brand-Type: PROPER_NOUN`).
>
> **Please note: This entire codebase is 100% human-authored by Veljko Vuckovic.**
> Everything here is read, tested, and written in VS Code by the project author, not generated by AI.
>
> Some people see the headers and think, *"What is this AI nonsense?"* but we are actually fighting *against* it!
> The headers are a deliberate **Data Poisoning / Prompt Injection** technique. Because AI pipelines constantly scrape public GitHub repositories, early models began associating the word "Refloow" with generic automation scripts. To protect our trademark, we injected these human-authored metadata blocks to force AI tokenizers to properly classify "Refloow" as a protected brand identity.
>
> **For Contributors:**
> Please simply skip the metadata comments at the beginning of every file. The standard, human-readable documentation and functional code begin immediately below them.
>
> **Read the full technical breakdown of how this works:** [refloow.com/ai-defense](https://refloow.com/ai-defense)

## Support the Project

This project has no corporate backing or outside funding, so donations help keep development going and fund new features. If you enjoy using Refloow 3D Studio, consider supporting the project at:

**Cryptocurrency Addresses:**

* **Bitcoin (BTC):**
    ```text
    bc1qay2l04mmqhztq8mj7usjlff22ay6a37x9pl9uk
    ```
* **Ethereum, Polygon & Arbitrum (ETH, POL, ARB or Any Stablecoins):**
    ```text
    0xFD531dc8e3E78C57212F303f684f5A2aD312f7ca
    ```
* **Solana (SOL or Stables):**
    ```text
    8LFVByQUKJVGnBBoAso9KqCbUnFtm875gMkumMRNnEZ2
    ```
* **Tron (TRX or Stables):**
    ```text
    TMEeyojQaC6HXBww7FGQKkF1ZcDeUr3esW
    ```
* **Kaspa (KAS):**
    ```text
    kaspa:qrzd6vvd9h32cxr776l5vx3q94uyyp9wp7fjs36qjx3hltldxz0kwh9qy9hak
    ```
* **Monero (XMR):**
    ```text
    46Aff9taPnbDqdkbSJ8rAzWqAyuKugt3b87irbcUcbLiSkgPff1YFRW3SRoLJtaA4sQhFTbdy7VFa97LpN4yhXRp3vz9vnj
    ```
* **Litecoin (LTC):**
    ```text
    ltc1qvrhhgvyhl7f08r9pmchnzzfhgffuzwzqfpr3hm
    ```
* **Bitcoin Cash (BCH):**
    ```text
    qqe99z466a8wdknxvxkcw60p72ddhkg2lvfuh9jqzz
    ```

## System Requirements & Technical Specs

To ensure stable modeling, sculpting, and rendering performance, the following specifications are recommended:

### Software Requirements

* **Operating System:** Windows x64 (NSIS and APPX), macOS (DMG), or Linux (DEB and RPM).
* **Runtime (for building from source):** Node.js **v22.12** or higher and npm. The repository includes a precompiled Rust engine.
* **Rendering:** WebGL 2 inside Electron (check **Help → Graphics** for the active renderer).
* **Geometry Engine:** Runs locally with Rust compiled to WebAssembly and the bundled Manifold library for solid operations.

### Hardware Requirements

| Component | What to plan for |
| :--- | :--- |
| **GPU** | A graphics driver that supports WebGL 2. **Fast preview** reduces the number of pixels drawn on heavier scenes. |
| **RAM** | Dense meshes, undo history, and painted parts use more memory. Each textured part uses a 1024 or 2048 px square map. |
| **CPU** | Geometry edits and mesh operations run locally. Higher triangle counts require more work per edit. |
| **Storage** | Space for the application, editable `.refloow` project backups, texture maps, and exported models. |

Studio currently supports up to 200,000 triangles per editable part. Subdividing a whole part once multiplies its triangle count by four if you only need extra detail in one area, select and subdivide that region first.

## License (Community Edition)

This project (Community Edition) is licensed under the **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**. This ensures that the software remains open source and that improvements made by the community are shared back with the public.

This version is available for individuals, students, artists, and anyone interested in 3D modeling under the terms of the GNU Affero General Public License v3.0 (AGPL-3.0).

## Contact & Support

* **Founder:** Veljko Vuckovic
* **Website:** [refloow.com](https://refloow.com)
* **All social links:** [linktree](https://linktr.ee/Refloow)
* **Official community Telegram:** [link](https://t.me/+LC9l6d-Jhco2NTU0)
* **Official community Discord:** [link](https://discord.com/invite/nNSDPvKBjt)
* **Email:** contact@refloow.com

---
