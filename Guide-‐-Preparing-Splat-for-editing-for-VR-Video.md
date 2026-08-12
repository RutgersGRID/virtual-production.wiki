# Complete Guide: Rendering Gaussian Splats to YouTube 360° VR using After Effects & irrealix

---

## Phase 1: After Effects & irrealix Setup

### Step 1: Enable Script Permissions
1. Go to **Edit > Preferences > Scripting & Expressions** (Windows) or **After Effects > Settings > Scripting & Expressions** (macOS).
2. Check **"Allow Scripts to Write Files and Access Network"**.
3. Click **OK**. *(This gives the built-in ExtendScript tool permission to write temporary stitching cache files).*

### Step 2: Create a New Composition
1. Go to **Composition > New Composition** (`Ctrl+N` / `Cmd+N`).
2. Set **Width:** `3840`, **Height:** `2160` (or `4096 x 2048`).
3. Set your **Frame Rate** and **Duration**. Name it `Working Comp`.
4. Click **OK**.

### Step 3: Create a Solid & Apply irrealix
1. Go to **Layer > New > Solid** (`Ctrl+Y` / `Cmd+Y`). Name it `Splat Layer`.
2. With the solid selected, apply **Effect > irrealix > Gaussian Splatting**.
3. In the **Effect Controls** panel, click to select your `.ply` file.

---

## Phase 2: Building the VR 360 Environment

### Step 4: Run "Add 3D Edit" in VR Comp Editor
1. Open **Window > VR Comp Editor**.
2. Click **Add 3D Edit**.
3. Set up the dialog box parameters:
   * **Select a composition:** Select `Working Comp` from the dropdown (do **not** leave on `<Blank>`).
   * **Comp Width:** `3840` or `4096`.
   * **Aspect Ratio:** `16:9` or `2:1`.
   * **Camera Settings:**
     * [x] **Use 2-node camera**
     * [x] **Use 3D null camera control** *(This automatically creates the `VR Master Cam Controller` Null)*
     * [ ] **Center camera** (Unchecked)
   * **Advanced Settings:**
     * [x] **I am using 3D plugins** *(Crucial for irrealix to render across all 6 faces of the cube map)*
     * [ ] **Use edge blending** (Unchecked)
     * [ ] **Source footage has alpha** (Unchecked)
4. Click **Add 3D Edit**.
5. Check your **Project Panel** to confirm two new compositions were generated:
   * **`Working Comp Edit`** (Your main 3D workspace)
   * **`Working Comp Output`** (Your final 360 stitched equirectangular comp)

---

## Phase 3: Workspace Verification & Camera Rigging

### Step 5: Verify Layer Hierarchy in `Working Comp Edit`
Double-click **`Working Comp Edit`** to open it. Ensure your layers are stacked in this exact top-to-bottom order:

1. **`VR Master Cam Controller`** (3D Null Layer — 3D Cube icon **ON**)
2. **`VR 3D Edit Camera`** (Two-Node Camera Layer — Parented to `VR Master Cam Controller`)
3. **`Splat Layer`** (2D Solid Layer — 3D Cube icon **OFF**)

---

### Step 6: Verify Connections (If Motion Isn't Registering)
If moving `VR Master Cam Controller` doesn't move the splat in the viewer, check these 3 settings:

1. **Comp Viewport:** Ensure the view dropdown at the bottom center of your Program Monitor is set to **Active Camera** (not *Front*, *Top*, or *Custom View*).
2. **irrealix Camera Linking:** Select `Splat Layer`, look at **Effect Controls**, and make sure the plugin's internal camera selection is set to **Active Camera** (or explicitly linked to `VR 3D Edit Camera`).
3. **Keep Native 3D OFF:** Ensure the 3D Layer switch (cube icon) on the `Splat Layer` is **turned OFF**. *(irrealix calculates 3D space internally; turning AE's native 3D layer switch on overrides the plugin's projection).*

---

## Phase 4: Animation, Preview & Render

### Step 7: Animate the Camera Move
1. Select **`VR Master Cam Controller`**.
2. Press `P` (Position) and `R` (Rotation).
3. Set keyframes to animate sweeps, orbits, or push-ins through your Gaussian splat.
4. Press `F9` (**Easy Ease**) to smooth keyframe speed curves and prevent motion sickness in VR headsets.

### Step 8: Test the 360 Viewport
1. Open **`Working Comp Output`**.
2. Click the **Toggle VR Display** icon (the small HMD headset icon at the bottom of the Comp Viewer).
3. Click and drag in the viewer to rotate in 360° space and check for seams or unrendered cube faces.

### Step 9: Render the Master File
1. Select **`Working Comp Output`** in the Project Panel.
2. Go to **Composition > Add to Adobe Media Encoder Queue**.
3. Export as **ProRes 422 HQ** or high-bitrate **H.264 / HEVC** (50+ Mbps).
4. Under Video Settings -> **VR Video**, check **Video is VR** (*Monoscopic*).
5. Render the video.

---

## Phase 5: Premiere Pro & YouTube Upload

### Step 10: Assembly & Export for YouTube
1. (Optional) Import your rendered video into Premiere Pro to edit audio, add 2D/3D titles, or make color adjustments.
2. Go to **File > Export > Media** (`Ctrl+M` / `Cmd+M`).
3. Set Format to **H.264** or **HEVC (H.265)**.
4. Scroll to the **Video** tab -> **VR Video**:
   * [x] **Video is VR**
   * **Frame Layout:** **Monoscopic**
5. Export and upload to YouTube. YouTube will process the spatial metadata automatically for 360° pan-and-tilt viewing on web/mobile and VR headset playback.