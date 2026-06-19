## Rendering
To start rendering press "Start Rendering".<br>
If you want to save your render just click the "Save Render!" button.

## Navigation in the preview
To rotate your camera use arrow keys or hold the right mouse button, to move around use WASD.<br>
You can press "shift" to move faster, or "shift + space" to move even faster.<br>

## Fractals
there are two main way of making fractals in FPT:<br>
- You can write your own using GLSL: [[Creating SDFs in FPT]]<br>
- Or use the built in ones and edit them: [[Fractal creation]]<br>


## Camera Settings
To change your camera setting go to the "Camera Settings" tab where you can change things like:
- **Field of view**: &nbsp; Adjust the camera's viewing angle.
- **Depth of field**: &nbsp; Control the focus and background blur.
- **Camera speed**: &nbsp; Change how fast the camera moves through the scene.

Also if you want to change your focal point, just click where you want to focus the camera.

## Render Settings
If you want to change for example the render size or number of bounces, you have to navigate to the "Render Settings" tab.<br>
Here you can change:
- **Bounces**: &nbsp; The maximum number of reflections/refractions per light ray.
- **Marching Steps**: &nbsp; Determines ray intersection accuracy (higher values increase precision).
- **Normal Epsilon**: &nbsp; Controls the accuracy of surface normals (lower values yield sharper details).
- **Min Distance**: &nbsp; How close can the ray get to the surface before bouncing 
- **Max Distance**: &nbsp; The maximum distance a ray travels before hitting the skybox.
- **Adaptive Marching**: &nbsp; Dynamically optimizes marching steps based on the current bounce.
- **Max FPS**: &nbsp; Caps the frame rate.
- **Max Samples**: &nbsp; Limits the amount of path tracing samples.
- **Max Samples**: &nbsp; limits the amount of samples FPT will render.
- **Alternative Rendering Method**: &nbsp; Reduces noise at a cost of shadows taking longer to converge 
- **Render Resolution**" &nbsp; Sets the render dimensions.
## Sky Box 
FPT supports three types of skyboxes: **Studio**, **Sky**, and **HDRI**.
- **Studio**: &nbsp; Clean, uniform white lighting.
- **Sky**: &nbsp; A built-in, semi-realistic atmospheric sky model.
- **HDRI**: &nbsp; Uses a 360°  ```.hdr``` image imported from your computer to provide realistic, image-based lighting.

To switch between modes and adjust their properties, go to the "World Controls" tab.

## Post Processing 
If you want to change the exposure or gamma of your render,<br>
 navigate to the "Color Management" tab where you can change things like:
- **Tone Map**
- **Brightness**
- **Saturation**
- **Contrast**
- **Chromatic aberration**
- **Highlight**

