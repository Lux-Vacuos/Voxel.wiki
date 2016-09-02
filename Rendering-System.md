I this page will be explained the rendering system used in Voxel.

## GUI

For the GUI Voxel uses NanoVG, an antialiased 2D vector drawing library. The low level code is stored in the UIRendering class, this class has all the functions to draw stuff, from buttons to images. This methods are called by the high level UI system that handles all the positioning, user input, etc.

## Deferred Renderer

This renderer only supports 3D elements to be renderer and uses a MultiPass Deferred Shading technique, this is called Rendering Pipeline which stores all the information about the render. Is composed of Image Passes which are shader code that modifies the image. After each image pass the result is stored inside a FBO and finally renders the final image to the screen.

The Rendering Pipeline FBO uses 6 textures in a MTR (Multi Render Target) configuration: Diffuse, Position, Normals, Data0, Data1, Depth. Then with all the information the scene can be reconstructed in 2D space, the performance is higher because only the visible pixels are shaded but has some disadvantages because only the visible information is available.

## 3D Renderers

All the elements that can be renderer uses a rendering system based on the type of object. Chunks uses the Tessellator, a high level renderer that allows to create 3D models on the fly, is the most complete renderer, supports Normal, Parallax and Specular mapping.

Entities uses the EntityRenderer which renders the 3D model provided by the entity.
