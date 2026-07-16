# Spatial Media Integration Demonstrator: Design Document

## 1. Concept Overview & Narrative Arc
This technical demonstration proves that live-action talent can be seamlessly integrated into and navigate through a 3D Gaussian Splatting (3DGS) environment. 

To make this concept visually distinct and instructionally engaging, the production utilizes a medical/laboratory theme across a two-part sequence:

* **Scene A: The Medical Laboratory (Macro Scale):** The actor begins in a photorealistic digital twin of a clinical laboratory (captured via a standard 3DGS `.ply` environment). The actor walks across the lab floor, establishing natural spatial parallax as the virtual camera tracks them toward a microscope or scanning monitor.
* **Scene B: Inside the Stomach (Micro/Cellular Scale):** The video transitions dynamically "inside" a biological system. The actor is now planted inside a 3DGS environment of a stomach lining. Here, the actor moves through the organic environment, physically ducking under or reaching out to interact with animated 3D assets (cells, pathogens, or nutrient particles) layered into the composition during post-production.

---

## 2. Pedagogical Justifications ("Guided Discovery")
Rather than utilizing static 3D models or standard flat video layouts, this approach leverages **guided discovery** to help learners conceptualize complex spatial and biological relationships:

* **Spatial Scaling & Contextualization:** By placing a familiar human reference (the actor) directly inside a microscopic environment like a stomach, learners instantly grasp relative scale, proportions, and biological geography.
* **Active Environmental Navigation:** Watching an instructor physically move *through* and interact with a spatial volume replaces abstract imagination with concrete visual evidence. The viewer follows the presenter's physical cues (looking up, pointing, stepping around objects), naturally directing their attention to critical learning points in the environment.
* **Demystifying the Production Pipeline:** By explicitly showcasing the technical alignment (e.g., matching the studio floor to the digital set's ground plane), this video serves a dual-purpose: teaching the core medical content while simultaneously instructing media production students on how to execute spatial compositing.

---

## 3. Production & Studio Video Shoot Requirements
To ensure a flawless track and clean composite in After Effects, the physical shoot must adhere to rigid technical constraints.

### 🎥 Camera & Tracking Setup
* **Resolution & Frame Rate:** Capture at **4K resolution** (3840×2160) at a locked **24fps or 30fps**. High resolution is critical to preserve fine edge detail during keying and to provide the 3D Camera Tracker with dense pixel structures.
* **Shutter Speed:** Set to **1/100 or higher** to minimize motion blur while the actor is moving. Motion blur degrades the accuracy of 3D tracking points and causes edge artifacts in the chroma key.
* **Camera Movement:** The camera must execute a dynamic moving shot (e.g., a slow push-in or pan) to capture natural parallax. *Static tripod shots will fail to demonstrate the 3D spatial properties of the splat set.*

### 🟢 Green Screen & Studio Lighting
* **The Cyclorama/Floor:** The green screen must cover both the back wall and **extend onto the floor**. The actor *must* physically walk on the green floor surface so that their feet can be tracked and anchored to the digital environment's ground plane.
* **Luminance Uniformity:** The green screen must be lit entirely independently from the actor using large, diffused soft boxes or LED space lights. The green backdrop should read evenly across the entire surface with no more than ±0.5 stops of exposure variance.
* **Talent Separation (Key/Fill/Rim):** * Light the actor to match the intended lighting of the digital environments (e.g., clean white laboratory lighting for Scene A; a dimmer, more atmospheric, slightly organic warm/red tint for Scene B).
    * **Crucial:** Use a strong, high-angled **rim light (backlight)** on the actor to create a sharp edge profile. This neutralizes green light spill and ensures a clean cutout against the digital background.

---

## 4. Post-Production & Implementation Workflow
Once the raw assets are captured, the composition is executed using After Effects and the Irrealix Gaussian Splatting plugin across three core phases:

### Phase 1: Tracking & Ground Plane Anchoring
1.  **Isolate & Trim First:** Clip handles must be tightly trimmed in the timeline *before* tracking to protect the camera solver's accuracy and prevent the actor from sliding.
2.  **3D Camera Tracking:** Run the 3D Camera Tracker on the actor's footage. Identify a cluster of tracking points on the physical studio floor exactly where the actor is walking. 
3.  **Null Creation:** Right-click the floor tracking points to generate a `3D Tracker Camera` and a `Track Null`.

### Phase 2: Planting the Actor
1.  **Anchor Point Realignment:** Using the Pan Behind tool, the actor's layer anchor point is visually moved from their center mass **directly down to the bottom center of their feet**. 
2.  **Coordinate Snapping:** The 3D layer switch is enabled on the actor, and the exact 3D spatial position coordinates of the `Track Null` are pasted into the actor's position property. This instantly locks the actor's feet flat onto the digital ground plane.

### Phase 3: Spatial Environment & Object Layering
1.  **Splat Environment Loading:** The `.ply` files (Lab and Stomach) are loaded into the Irrealix plugin applied to a flat solid background layer. 
2.  **Proportional Scaling:** Using only the *internal* transformation sliders of the Irrealix plugin (never scaling the AE solid layer itself), the environment is scaled and rotated until the proportions match the actor naturally.
3.  **Interactive VFX Addition:** Animated 3D geometric assets (such as a red blood cell mesh or food particles) are imported into the 3D space. Using the same tracked camera, these objects are keyframed to float past the actor, timed precisely to match when the actor ducks or reaches out during the physical shoot.