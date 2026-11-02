# Compatibility

## Operating system and hardware

MetalRender's native library loads on macOS and checks whether Metal is available.

Available Metal features depend on your GPU. For example, enabling mesh shaders does not guarantee that the hardware supports them, check if your hardware supports certain features before enabling them, or you may experience adverse effects.

## Minecraft and Fabric

MetalRender is a client-side Fabric mod. MetalRender does not currently have support for other loaders.

## Sodium

Currently **Sodium** is incompatible. Do not install Sodium and MetalRender together. 

## Other mods

Compatibility with other mods depends on what they change and which versions you use. If you encounter a problem, test with only MetalRender and its required dependencies installed, then add other mods back one at a time.

Mods that interact directly with OpenGL or Vulkan will likely crash or encounter visual defects. Those mods will not be supported. 