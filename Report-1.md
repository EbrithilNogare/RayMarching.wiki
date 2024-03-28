### What we achieved

#### Spheres with Ray marching
We created HLSL Ray marching shader that can real time display spheres.  
Smooth step that is also lerping the color.

#### WebGL build
Using texture as the buffer for position and color.  
Using only syntax both GLSL and HLSL support.  
[Live demo](https://ebrithilnogare.github.io/RayMarching/)

|![image](https://github.com/EbrithilNogare/RayMarching/assets/22661032/5678347c-b8e8-4a18-a785-a81a4ded3d8a)|![image](https://github.com/EbrithilNogare/RayMarching/assets/48916222/5afe26fc-9c6e-4a16-bd0b-47e6cba15d68)|
|:--:|:--:|
|Multiple spheres|Smooth step|

### What is next

- Compute normals and use them for lightning
  - phong reflections
  - ? shadows
- Maybe spheres movement, so it is not that boring 
- Support cubes
- Support depth buffer write, so it can be in any scene as a valid render pass