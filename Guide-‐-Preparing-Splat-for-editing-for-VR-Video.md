# Comprehensive Guide: Rendering Gaussian Splats to VR 180 3D Video

This guide covers the complete end-to-end workflow for taking a Gaussian splat from After Effects (using the irrealix plugin) and rendering it into a true, distortion-free **Stereoscopic VR 180 3D** video ready for Meta Quest or YouTube VR.

---

## Phase 1: Dual-Camera Setup in After Effects

### Step 1: Create the Working Scene Comp
1. Create a **New Composition** (`Ctrl+N` / `Cmd+N`).
2. Set **Width:** `3840`, **Height:** `2160` (16:9 4K).
3. Name it **`Splat_Scene_Comp`**.

### Step 2: Set Up the Gaussian Splat Layer
1. Create a **New Solid** (`Layer > New > Solid`) named `Splat Layer`.
2. Apply **Effect > irrealix > Gaussian Splatting**.
3. Point the plugin to your `.ply` asset layer in the timeline.
4. Turn **OFF** the eye icon on the raw `.ply` file layer. Leave `[Splat Layer]` set to **Parent: None** and **3D Switch: OFF** (irrealix tracks the active camera natively).

### Step 3: Build the Stereo Camera Rig
1. **Create the Controller Null:**
   * Go to **Layer > New > Null Object** and name it **`Master Cam Controller`**.
   * Turn **ON** its **3D Layer switch**.
2. **Create Left & Right Cameras:**
   * Go to **Layer > New > Camera** (Two-Node Camera, wide focal length e.g., $12\text{mm} - 15\text{mm}$ / $110^\circ - 120^\circ$ FOV). Name it **`Camera_Left`**.
   * Duplicate it (`Ctrl+D` / `Cmd+D`) and rename to **`Camera_Right`**.
   * Parent **both** cameras to **`Master Cam Controller`**.
3. **Offset the X Positions (Inter-pupillary Distance):**
   * Select a camera and press **`P`** to reveal Position `[X, Y, Z]`.
   * With default center at `1920`:
     * Set **`Camera_Left` X Position:** **`1916.85`**
     * Set **`Camera_Right` X Position:** **`1923.15`**
4. Animate your move by keyframing **`Master Cam Controller`**'s Position and Y-Rotation.

---

## Phase 2: Exporting Individual Eyes

1. **Export Left Eye:**
   * Turn **ON** `Camera_Left` eye icon / Turn **OFF** `Camera_Right`.
   * Go to **Composition > Add to Render Queue** (`Ctrl+M` / `Cmd+M`).
   * Export as **QuickTime (ProRes 422 HQ)** named **`Left_Eye_Render.mov`**.
2. **Export Right Eye:**
   * Turn **OFF** `Camera_Left` / Turn **ON** `Camera_Right`.
   * Go to **Composition > Add to Render Queue**.
   * Export as **QuickTime (ProRes 422 HQ)** named **`Right_Eye_Render.mov`**.

---

## Phase 3: Combining into a 2:1 Side-by-Side (SBS) Master

To prevent the **"drain hole / polar pinching"** distortion when looking up or down in VR 180, your 16:9 eye renders must sit inside a true $2:1$ equirectangular canvas with vertical padding (letterboxing).

1. Create a **New Composition** (`Ctrl+N` / `Cmd+N`).
   * **Width:** `7680` *(Double of 3840)*
   * **Height:** `3840` *(True $2:1$ VR 180 canvas ratio)*
   * Name it **`VR180_SideBySide_Master`**.
2. Drag `Left_Eye_Render.mov` and `Right_Eye_Render.mov` into this timeline.
3. Select each layer, press **`P`**, and set exact coordinates:
   * **`Left_Eye_Render.mov` Position:** **`[ 1920 , 1920 ]`** *(Centers left video in the left half)*
   * **`Right_Eye_Render.mov` Position:** **`[ 5760 , 1920 ]`** *(Centers right video in the right half)*
   *(Note: The black bars on the top and bottom pad out the poles so the image doesn't get sucked into a funnel overhead).*
4. Export this composition via **Render Queue** or **Adobe Media Encoder** as **ProRes 422 HQ** or high-bitrate **H.265/HEVC** named **`Splat_VR180_Master.mp4`**.

---

## Phase 4: Tagging VR Properties in Premiere Pro

1. Open **Premiere Pro**, start a new project, and import `Splat_VR180_Master.mp4`.
2. Right-click the clip in the Project Panel $\rightarrow$ **Modify > VR Properties...**:
   * **Projection:** `Equirectangular`
   * **Frame Layout:** **`Stereoscopic - Side by Side`**
   * **Captured Horizontal View:** **`180`**
   * **Captured Vertical View:** **`180`**
3. Right-click the clip again $\rightarrow$ **New Sequence from Clip**.
4. Go to **File > Export > Media...** (`Ctrl+M` / `Cmd+M`):
   * **Format:** **`H.265 (HEVC)`** (or H.264).
   * Under the **Video** tab, scroll to **VR Video**:
     * Check **☑️ Video is VR**
     * **Frame Layout:** **`Stereoscopic Side-by-Side`**
     * **Horizontal Captured View:** **`180`**
     * **Vertical Captured View:** **`180`**
   * Confirm output resolution reads **`7680 x 3840`**.
5. Click **Export**.

---

## Phase 5: Viewing on VR Headsets & YouTube

* **YouTube VR:** Upload the final file directly to YouTube. Give high-res $8\text{K}/5.7\text{K}$ encodes up to an hour to process spatial projections—YouTube will then display it as an immersive VR 180 3D dome.
* **Meta Quest (Local File):** Transfer the `.mp4` into your Quest's `Movies` folder via USB. In the Quest player, if it ever opens flat, tap the player options menu and switch view mode to **`180° Side-by-Side`**.