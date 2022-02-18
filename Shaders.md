# Shaders

In computer graphics, a shader is a type of computer program used for shading in 3D/2D scenes (the production of appropriate levels of light, darkness, and color in a rendered image). MLX42 does expose the shaders and compiles them into the library for portability.

![image](https://user-images.githubusercontent.com/63303990/154720349-8e295969-0677-4ea6-81e8-070f5b7049ca.png)

## Beware

Shaders aren't really meant to be used by students but are more there for convenience of the developers. (though some advanced students might make some use of them)

# Compiliation

Shaders are converted into a `.c` appropriate format and then compiled into the library and referenced via an `extern` global variable appropriately named `g_vert_shader` & `g_frag_shader`. The reason why this is done is because to keep the final game/executable portable, that is being able to use it at any given location within a filesystem, while still being easy to work on the shaders instead of having to mess with it in the `.c` files directly. 

