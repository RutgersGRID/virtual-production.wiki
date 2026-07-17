# Technical Guide: Immersive 360° & VR180° Production Workflows

This document outlines the end-to-end technical pipelines for capturing, processing, and editing immersive media, detailing when to utilize a streamlined single-software workflow versus a multi-tool ecosystem.

---

## 🎥 Part 1: Footage Processing & Engine Integration

Because dual-lens convertible cameras (like the Insta360 EVO) shoot in multiple configurations, initial processing depends entirely on your capture format: **360° Monoscopic** (lenses folded back-to-back) or **VR180° Stereoscopic** (lenses unfolded side-by-side).

### 1. Stitching and Exporting
Raw `.insv` or `.insp` camera files must be debayered and stitched before they can be read by video editors or game engines.

1. **Software:** Import raw files into the camera's desktop stitching utility (e.g., **Insta360 Studio**).
2. **Stabilization:** Enable **FlowState Stabilization** to lock the horizon line and ensure comfortable, motion-sickness-free viewing in headsets.
3. **Stitching Type:**
   * **For 360° Mode:** Export as a standard **Equirectangular** projection (2:1 aspect ratio, e.g., $5760 \times 2880$).
   * **For VR180° Mode:** Export as a **Stereoscopic Top-Bottom** or **Side-by-Side (SBS)** format.
4. **Codec:** Export using Apple ProRes 422 HQ (for high-fidelity editing) or a high-bitrate H.264/H.265 (minimum 100 Mbps) to preserve environmental detail.

### 2. Integration into Game Engines (Unity / Unreal)
To build an interactive, engine-based VR app using this video footage as an immersive backdrop:

#### In Unity:
* Create a **Skybox Material** and set its shader to `Skybox/Panoramic`.
* Set the **Mapping** parameter to `Latitude Longitude Layout (Equirectangular)`.
* For 3D 180° footage, change the **Image Type** from `360 Degrees` to `180 Degrees`, and toggle the **3D Layout** dropdown to match your export configuration (e.g., `Side by Side`).
* Assign a **Video Player component** to target this Skybox material or stream it onto an inverted 3D sphere geometry centered around the main VR camera rig.

#### In Unreal Engine:
* Import your media assets using the **Electra Player** or standard Media Player framework.
* Create a Material and set its shading model to **Unlit**. Use a **Media Texture** node mapped directly into the Emissive Color channel.
* For 360° content, apply this material to a large, inward-facing standard sphere mesh (`Invert Culling` checked). For 180° content, project it onto a hemispherical mesh.

---

## 🎨 Part 2: Spatial Animations & Overlays

### Section A: Layered 2D Photo Animations (Parallax Effect)
To turn traditional flat photographs or diagrams into depth-mapped, layered assets that feel native to a 3D space:

1. **Asset Preparation (Adobe Photoshop):**
   * Import your 2D asset. Use the **Object Selection Tool** to cleanly separate the subject from its background.
   * Place the subject on a transparent layer and export it as a `.png`.
   * Use **Content-Aware Fill** to patch the background layer where the subject was removed, then export the background as a separate file.
2. **Compositing in Adobe After Effects:**
   * Create a composition matching your stitched video's dimensions.
   * Navigate to **Composition > VR > VR Comp Editor** and select **Add 2D Edit** to work in an undistorted, flat workspace that automatically re-maps to an equirectangular output.
   * Toggle both layers into **3D Layers** (cube icon).
   * **Create the Parallax:** Move the background layer further away along the Z-axis ($Z > 0$) and scale it up to fill the frame. Keep your transparent subject layer closer to the virtual camera ($Z \approx 0$).
   * **Animate:** Add subtle position keyframes to the foreground layer, making it drift slowly toward the viewer to generate native stereoscopic depth.

### Section B: Importing Tilt Brush (Open Brush) Artwork
To inject stylized, room-scale 3D illustrations directly into your project environment:

1. **Exporting:** Inside Tilt Brush/Open Brush, open the standard menu panel and select **Export**. This generates a **`.gltf`** or **`.fbx`** asset inside `Documents/Tilt Brush/Exports`, preserving vertex colors and brush stroke shader paths.
2. **Optimization (Blender):** Import the file into Blender. Apply a **Decimate Modifier** to heavy paths to optimize the geometry for standalone VR hardware (like the Meta Quest). Ensure materials are set to read **Vertex Colors**, as spatial paint strokes store color values in the vertices rather than an external 2D texture map.
3. **Engine Placement:** Drag and drop your optimized `.gltf` asset into your game engine. Place the model as a child object directly under your central 360° video projection sphere. Align its transform coordinates to wrap around or highlight the real-world features visible in the background footage.

---

## 💻 Part 3: Choosing Your Production Pipeline

### 🟢 Option A: The Streamlined "Premiere Pro Only" Workflow
**Best for:** 90% of standard educational builds, including recorded lab demonstrations, field tours, and faculty talking-head videos.

You can create and deliver a complete VR project entirely inside Premiere Pro. It handles video editing, basic graphic overlays, spatial audio layout, and the encoding steps required for headset playback.

```text
[ Stitched Footage ] 
        │
        ▼
[ Premiere Pro Timeline ] ──( Cut & Mix Audio )
        │
        ▼
[ Inject VR Metadata ] ──( "Video is VR" Tag )
        │
        ▼
[ Export Final VR Video File ]