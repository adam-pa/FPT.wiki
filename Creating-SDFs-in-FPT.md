In FPT, you define objects using Signed Distance Functions (SDFs) written in GLSL. <br>
An SDF calculates the shortest distance between a given point in space and the surface of an object.

### Added glsl functions:
- ```Hsv2rgb(vec3 RGB)```: &nbsp; Takes vec3 that represents HSV and converts it to RGB.
- ```Smin( float a, float b, float k )```: &nbsp; Smooth min.

# The Basics 
To create a shape, go to the "SDF" tab and assign a value to the sdf variable. <br>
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


### Built in fractals
You can find Built in fractals by clicking the "Fractals" button in the "SDF settings" tab.

# Transforming SDF's 

### Moving SDF's
let's say you have an sdf function  ```Sphere() ``` and you want to move it to a point ```g```<br>
you can simply do this:
```
//first, define g:
vec3 g = vec3(...);

//second, subtract it from p in your sdf function:
float sphere = Sphere(p - g);

//then at the end set sdf equal to sphere to make fpt show your shape:
sdf = sphere;
```
### Scaling SDF's
if you have an example sdf function ```Sphere() ``` and you want to make the sdf smaller/bigger, <br>
you can do this:

```
//first, define your scaling factor:
float scale = ...;

//second, multiply your sdf function output, and divide p by your factor:
float sphere = Sphere(p / scale) * scale;

//then at the end set sdf equal to sphere to make fpt show your shape:
sdf = sphere;
```
### Adding SDF's
let's say you have two sdf's ```sphere``` and a ```cube``` and you want to combine them,
to do so just min them together:
```
//your sdf's:
float sphere = ...;
float cube = ...;

//min
sdf = min(sphere,cube);
```
Or if you want to have separate materials:
```
//your sdf's:
float sphere = ...;
float cube = ...;

sdf = min(sphere,cube);

//sphere material:
material.rgb = ...;
...

if (cube < sphere){
//cube material:
material.rgb = ...;
...
}
```
All of this works because sdf's give you the closest distance to your shape surface, <br>
so you can imagine that if we have two sdf's we can just pick the smaller one.

