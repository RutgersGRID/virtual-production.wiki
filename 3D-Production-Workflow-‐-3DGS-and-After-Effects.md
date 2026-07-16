# The Master 3D Production Workflow

Workflow Overview: The Master 3D Production Pipeline

This section details our core technical pipeline for marrying live-action green screen talent with 3D Gaussian Splatting (3DGS) environments using After Effects and the Irrealix plugin. This desktop-driven production workflow bridges the gap between traditional video capture and spatial environments by treating a flat .ply point-cloud file as an active, responsive 3D set.

Rather than relying on resource-heavy 3D engines or complex post-production suites, this streamlined six-step process utilizes standard camera tracking mechanics to lock a presenter onto a fixed 3D ground plane. By tightly isolating video clips from the start, managing system memory, and anchoring spatial coordinates directly to the actor's feet, the workflow establishes flawless parallax. The result is a highly immersive, high-fidelity spatial environment where the camera moves naturally and the actor remains perfectly pinned to the virtual floor.

## Step 1: Set Up the Base Composition

1. Open After Effects and go to **Composition > New Composition**.
2. Set your resolution (**1920×1080**) and frame rate (**24 fps** or **30 fps**) to match your original camera footage.
3. Drag your green screen video file into the *Project Panel*, then drop it into the timeline.

> ⚠️ **Performance Note:** Running a 3D Tracker and rendering millions of Gaussian Splat points simultaneously is incredibly heavy on your GPU. Go to **Edit > Preferences > Media & Disk Cache** and click **Empty Disk Cache** before starting to clear out memory bottlenecks.

---

## Step 1b: Set the Video Timing and Start Point

Before you touch any tracking or 3D plugins, you must isolate the exact portion of the video you want to use.

1. Move your timeline playhead to the exact frame where you want your scene to start.
2. Select your video layer and press `[` (Left Bracket key) to snap the layer's start point to the playhead.
3. Move the playhead to where you want the scene to end, and press `]` (Right Bracket key) to trim the tail.
4. Drag your trimmed video layer all the way back to the very beginning of the timeline (`0:00`).
5. Move the work area sliders at the top of the timeline to match your new layer start and end points.

> ⚠️ **The Golden Tracking Rule:** You must trim your clip now. If you run the 3D Camera Tracker first and trim the layer later, the calculated camera movement frames will no longer match your footage frames, causing your actor to float and slide.

---

## Step 2: Import the PLY File & Set Up the Canvas

1. Drag and drop your `.ply` Gaussian Splat file directly into your **Project Panel** (top-left window). *Do not drag it into the timeline.*
2. Go to the top menu bar and select **Layer > New > Solid**. Name this solid layer `Splat Background` and make sure it matches your composition size (**1920×1080**).
3. Position the `Splat Background` layer at the bottom of the timeline stack.
4. With `Splat Background` selected, go to **Effect > Irrealix > Gaussian Splatting**.
5. In the *Effect Controls* panel (`F3`), expand **Model 1**. Click the Folder Icon 📁 next to *File Path*, navigate to your computer's hard drive where the `.ply` file is stored, and click **Open**.
6. Look inside the plugin's **Model 1 > Transform** parameters. Adjust the Rotation and Position sliders inside the plugin to pivot your environment (e.g., rotating from the train tracks to look down the platform). Make sure it looks correct on frame 1 before moving on.

> 🔍 **Crucial Check:** Leave the 3D Layer switch (cube icon ⬚) **OFF** for this `Splat Background` solid layer. The plugin handles 3D space internally.

> 💡 **The PLY Caveat:** If your splat background doesn't render or displays a generic flat box, check the file format. Irrealix requires a *"Splat PLY"* export (which contains spatial scale, rotation, and opacity attributes for each particle). It will completely fail to load a standard 3D mesh PLY or a basic point-cloud PLY.

---

## Step 3: Pre-Compose & 3D Track the Actor Footage

1. Right-click your green screen video layer in the timeline and select **Pre-compose...**
2. Select **"Move all attributes into the new composition"**.
3. Check the box that says **"Adjust composition duration to the time span of the selected layers."** Click **OK**.
4. Select this new Pre-comp layer and apply **Effect > Perspective > 3D Camera Tracker**.
5. Let After Effects analyze the clip. Once complete, colorful tracking dots will appear across your video screen.
6. Hover your mouse over a cluster of tracking dots on the floor area exactly where your actor needs to stand until a flat bullseye target appears.
7. Right-click that target grid and select **Create Camera and Null**.

### Crucial Layer Stack Order
Arrange your timeline layers in this exact top-to-bottom order:
1. `3D Tracker Camera 1` *(Top)*
2. `Track Null 1`
3. `Actor Pre-comp`
4. `Splat Background` *(Bottom)*

> 💡 **Tracking Override Note:** If no colored dots appear after tracking, go to the top menu bar and check if **View > Show Layer Controls** is enabled. If the solver fails entirely due to a flat, markerless green screen, temporarily add a **Curves** effect inside your actor's pre-comp to aggressively boost the contrast of wall/floor shadows before running the tracker.

> 💡 **Why the Duration Checkbox Matters:** Checking this box forces the new pre-comp container to tightly trim itself down to only the frames you isolated in Step 1b. It discards unused video handles so the 3D tracker doesn't waste precious render time processing empty space.

---

## Step 4: Key Out the Green Screen & Shift the Anchor Point

1. Double-click your `Actor Pre-comp` layer to open its internal timeline.
2. Apply **Effect > Keying > Keylight (1.2)** to the video clip and use the eye-dropper tool to remove the green screen. Adjust your *Screen Matte* settings until the background is fully transparent, then click back into your **Main Composition** tab.
3. Select the `Actor Pre-comp` layer in the main timeline.

### Visually Moving the Anchor Point:
Instead of guessing with the number sliders in the Anchor Point property, you can visually drag it using the Pan Behind tool:
1. Press `Y` on your keyboard to select the **Pan Behind (Anchor Point) Tool** from the top toolbar.
2. Look in the exact center of your actor's video frame for the small circle-with-crosshairs icon (usually near the waist).
3. Click and drag that crosshair icon down until it sits perfectly between your actor's feet.
4. Press `V` on your keyboard to switch back to your normal **Selection Tool**.

> 💡 **Pro-Tip:** Hold down `Ctrl` (Windows) or `Cmd` (Mac) while dragging the anchor point, and it will perfectly snap to the bottom edge of your actor's layer box!

> 💡 **Why the Anchor Point Matters:** By default, After Effects rotates and scales layers from their exact mathematical center. Moving the Anchor Point to the feet ensures that when you paste the 3D coordinates in the next step, the actor's feet anchor securely to the floor rather than their midsection sinking halfway underground.

---

## Step 5: Coordinate Copy/Paste to "Plant" the Actor

1. Select the `Actor Pre-comp` layer in the main timeline and turn **ON** its 3D Layer switch (cube icon ⬚).
2. Select the `Track Null 1` layer and press `P` to open its **Position**. Click the word "Position" to highlight all coordinates and press `Ctrl+C` (or `Cmd+C`).
3. Select your `Actor Pre-comp` layer, press `P` to open its **Position**, click the word "Position", and press `Ctrl+V` (or `Cmd+V`). The actor's feet will instantly snap to the exact spot in 3D space held by the Null.
4. Press `R` on the actor layer and reset all Orientation/Rotation values ($X$, $Y$, $Z$) to `0` so they stand completely upright.

> ⚠️ **The Floating Trap:** If your actor still appears to slide or float around slightly after pasting the coordinates, it means `Track Null 1` was created using moving pixels (like the actor's clothing) instead of a static surface (the studio floor). Delete the camera and Null, and recreate them using tracking points exclusively on the floor or solid wall seams.

---

## Step 6: Final Alignment & Position Inside the Splat Scene

Now is the time to blend them visually. Because the actor's feet are locked to a fixed coordinate point on your ground plane, you can tweak environment proportions safely.

1. Change your composition viewport layout from **1 View** to **2 Views - Horizontal**. Set the left view to **Top** and keep the right view set to **Active Camera**.
2. Select your `Splat Background` layer. Use the **Model Scale, Position, and Rotation sliders** inside the *Irrealix Effect Controls* panel until the physical proportion of the background environment matches your actor naturally.
3. If the actor looks like a giant on the scene, decrease the actor's layer scale or scale up the Irrealix model parameters.
4. Press `Spacebar` to preview your video. As the virtual camera moves, your actor’s feet will remain perfectly pinned to the virtual floor while the environment shifts with natural, lifelike spatial parallax!

> 💡 **Scale vs. Position Warning:** Never adjust the standard After Effects *Scale* or *Position* properties of the `Splat Background` solid layer itself. Doing so will warp your scene projection. Only use the internal sliders inside the Irrealix plugin panel to manipulate the scale, height, and depth of the 3D world.