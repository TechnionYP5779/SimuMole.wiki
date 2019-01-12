# OpenGL
OpenGL stands for Open Graphics Library, it is the premier environment for developing portable, interactive 2D and 3D graphics applications. OpenGL fosters innovation and speeds application development by incorporating a broad set of rendering, texture mapping, special effects, and other powerful visualization functions. It is actually an API, not an engine. As such it can be used in many different programming languages to create different software.

### Pros
* Can be used in many languages such as C++, Java and Python.
* It abstracts many of the details needed to render 3D graphics such as the z-buffer and filling.
* Can create animations according to desired fps.
* Useful built in functions such as rotations and movements.
* Uses the GPU to accelerate rendering.
* Doesn't require a development license.

### Cons
* Cannot use it to create a GUI.
* Isn't actually a physics engine, just a graphics drawing API.
* Will require additional development time to setup the rendering.
* 3D objects will be have to be managed on a vector level, instead of an object level in code.

### Conclusions
While OpenGL can be used to create very powerful programs, like 3D modeling software, we have to build a lot from the ground up which will eat into development time. In addition our animations won't require any unique or powerful techniques, so whatever we might need is very likely to already be built in to modern engines, saving us development time to create it ourselves.