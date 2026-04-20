In FPT, you define objects using Signed Distance Functions (SDFs) written in GLSL. <br>
An SDF calculates the shortest distance between a given point in space and the surface of an object.

### The Basics 
To create a shape, go to the "sdf" tab and assign a value to the sdf variable. <br>
This is calculated based on ```p```, which represents the current position vector. <br>
An example sphere sdf:
```
sdf = length(p) - 1.0;
```
### Helper Functions
If for example you want do define a function you have to do it in the "Helper functions" tab. <br> 
An example sphere sdf function:
```
float sdSphere(vec3 p, float radius) {
  return length(p) - radius;
}
```
You can also add a ``` SET[n] ``` to dynamically change your shape using the "SDF settings" tab.

### Materials
To define surface properties within the sdf tab use ```material``` struct:
```
material.rgb          = vec3(1.0); // Surface color
material.roughness    = 1.0;       // Surface micro-detail
material.specular     = 0.0;       // Reflectivity
material.translucency = 0.0;       // Translucency
material.ior          = 1.5;       // Index of Refraction
material.emission     = 0.0;       // Emission intensity
```


## Sample Scenes
You can find .txt files in the `Sample scenes/` directory, that has examples for you to try out, by pasting in to FPT.