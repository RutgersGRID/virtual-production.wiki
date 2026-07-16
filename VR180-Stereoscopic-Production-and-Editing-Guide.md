# Wiki: VR180 Stereoscopic Production & Editing Guide

## Overview & Expected Result
This document outlines the end-to-end technical pipeline for capturing, processing, and editing stereoscopic 3D VR180 media using side-by-side (SBS) dual-lens camera systems (e.g., Insta360 EVO). 

When executed correctly, the final asset played back natively inside a VR Headset (such as a Meta Quest) provides a fully immersive 180-degree field of view with accurate **binocular spatial volume**. Foreground elements anchored at close proximity drop the viewer directly into the physical environment, midground subjects appear with realistic, life-sized human proportions, and geometric graphical overlays float seamlessly on matching depth planes without causing optical fatigue or double-vision.

---

## Metadata & Specifications
* **Target Layout:** Stereoscopic - Side-by-Side (SBS)
* **Field of View:** 180° Horizontal
* **Capture Target:** 5.7K @ 30fps (Minimum for edge acuity interpretation)
* **Master Intermediary Codec:** Apple ProRes 422
* **Delivery Codec:** H.264 / HEVC (H.265) with embedded Immersive Video Metadata tags

---

## Part 1: The Field Guide (On-Location Capture)

This phase governs the physical restrictions of binocular disparity and spatial blocking required to encode depth into the dual-lens data streams.

### 1. Hardware Calibration & Mechanical Stability
* **Hinge Alignment:** Lock the camera body securely into its flat, unfolded VR180 3D configuration. Ensure all center structural chassis locks are fully engaged. Any physical micro-sag, yaw drift, or rotational offset between the left and right sensor planes will desynchronize the stereoscopic convergence point, inducing severe optical strain and headaches for the viewer.
* **Rigidity:** Mount the camera to a heavy-duty, stable tripod or monopod. The camera rig must remain perfectly steady during capture; dynamic micro-vibrations between independent lenses corrupts the spatial tracking model.

### 2. The Proximity "Sweet Spot" Rule
Spatial volume is a direct calculation of object distance relative to human Interpupillary Distance (IPD).
* **The Interocular Collision Zone (< 2.5 feet / 0.75m):** Objects placed closer than 2.5 feet force the viewer to aggressively cross their eyes to resolve convergence, resulting in immediate double-vision, focus failure, and physical discomfort.
* **The Flat Horizon Zone (> 15–20 feet):** Objects placed beyond 20 feet lose all stereoscopic depth and collapse into a flat 2D projection because the interpupillary distance between the lenses is too narrow to parse volumetric depth at scale.
* **The Volumetric Sweet Spot (3 to 8 feet):** Anchor all essential talent, kinetic blocking, and narrative points of interest within this explicit window. This proximity yields optimal binocular separation, maximizing the sensory illusion of touchable physical volume.

### 3. Environmental Layering Architecture
Stereoscopic depth cannot exist in a vacuum; the human brain requires relative spatial points of reference to decode volume. Construct every frame using three distinct depth planes:
* **Foreground Plane:** Place a static environmental asset (e.g., a desk edge, structural column, or low-hanging branch) precisely at the 3-foot boundary. This establishes an immediate entry point into the virtual room.
* **Midground Plane:** Position the primary subject, actor, or kinetic element at the 5-to-6-foot threshold.
* **Background Plane:** Position explicit architectural patterns, intersecting walls, or background details deep in the frame to expand the perceived environment scale.

### 4. Technical Capture Configurations
* **Resolution:** Lock capture properties to **5.7K @ 30fps**. Lower profiles (such as 4K) distribute an inadequate number of pixels across a wide 180-degree field of view. High edge-acuity is the primary sensory cue the eye references to define depth boundaries.
* **Exposure Profile:** Select **Standard** or **HDR** modes. Maintain strong native contrast to assist the lens optics in visually cleaving foreground subjects away from background boundaries.

---

## Part 2: The Studio Pipeline (Post-Production Editing)

This phase governs NLE ingestion, graphics spatialization, and metadata injection required to deliver a compliant immersive file.

### 1. Ingestion & Optical Stitching
1. Import raw dual `.insv` data streams into **Insta360 Studio**.
2. Toggle the processing profile to **Stereoscopic 3D**.
3. **Analyze Seam Convergence:** Inspect close-proximity foreground layers. If ghosting or double vertical edges are present, launch the manual **Stitching Calibration** utility to re-align the left and right optical matrices along the center vertical split axis.
4. Export the master intermediary file using **Apple ProRes 422** to preserve pixel separation and edge integrity across the stereoscopic split line.

### 2. Nonlinear Editing Configuration (Adobe Premiere Pro)
1. **Footage Asset Tagging:** Import the stitched SBS ProRes file into the Premiere Project Panel. Right-click the asset and navigate to **Modify > Footage**. Under the *VR Properties* sub-menu, set *Projection* to **Equirectangular** and *Frame Layout* to **Stereoscopic - Side by Side**.
2. **Timeline Initialization:** Right-click the modified asset and choose **New Sequence from Clip** to automatically match resolution and spatial properties.
3. **Enable Immersive Monitor Viewport:** Click the `+` icon (Button Editor) on the lower-right boundary of the Program Monitor. Drag the **Toggle VR Video Display** tool (the spherical icon) down onto the active control toolbar. Click it to convert the raw dual split-screen frame into a dynamic, interactive $180^\circ$ viewport window.

### 3. Warping & Compositing Graphical Overlays
Flat 2D text layers laid over a stereoscopic timeline distort and fracture the spatial depth illusion because they lack spherical projection.
1. Generate your text layer, lower-third graphic, or vector asset directly onto the timeline stack above the video layer.
2. Navigate to the Effects Panel and apply **Effect > Video Effects > Immersive Video > VR Plane to Sphere** to the graphic layer. This wraps the flat asset cleanly around the virtual spherical curve of the VR lens array.
3. **Calibrate Depth Matching:** Adjust the **Stereoscopic Disparity** parameter within the *VR Plane to Sphere* effect panel. This physically steps the graphical element forward or backward along the Z-depth axis. Match this disparity value to the physical depth plane of your subject (e.g., if the speaker is at 5 feet, slide the disparity until the text rests on that exact spatial plane), mitigating immediate optical fatigue caused by rapid focal shifting.

### 4. Advanced Compositing & Visual Effects (Adobe After Effects)
1. To isolate elements, track, or execute clean plates, right-click the asset in the Premiere sequence and select **Replace with After Effects Composition**.
2. **Filter Law:** When applying blurs, sharpens, or color corrections inside After Effects, use tools exclusively located within the **Effects > Immersive Video** menu stack (e.g., *VR Blur*, *VR Sharpen*). Applying standard 2D processing filters will slice a harsh, un-feathered pixel rendering seam directly down the middle of the left/right split-screen seam boundary, breaking the headset experience.

### 5. Encoding & Spatial Metadata Packaging
1. Initialize the export engine by pressing **`Ctrl + M`** (Windows) or **`Cmd + M`** (Mac).
2. Set the export container to **H.264** or **HEVC (H.265)**.
3. In the export configuration side panel, expand the **Video** tab and scroll to the bottom to locate the **VR Video** attributes.
4. Check the box labeled **Video is VR**. 
5. Set **Frame Layout** to **Stereoscopic - Side by Side**.
6. Set **Horizontal Field of View** to **180**. 
7. Execute Render. The resulting file contains embedded spatial metadata headers, forcing VR media players and platforms to render the movie with true native volume.