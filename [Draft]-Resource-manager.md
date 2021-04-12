# Resource Manager

***

## Prerequisite

The basic idea behind the resource manager's implementation is to provide simple yet extendable interface for interaction. For 0.3 and earlier versions of the engine's manager supports for a few built-in resource types (textures, localization packages, materials, shaders, etc). And its implementation became a quite annoying now because of concrete classes usage. For instance,

```cpp
pResourceManager->Load<CBaseTexture>("...");
```
The same thing is for shaders, materials and rest types.

## A new vision

In current version (0.4) a new approach is considered. Shortly it's to use interfaces for work with resource types rather than concrete ones. The list of all available resources interfaces:

* IShader
* ITexture2D
* ICubemapTexture
* IRenderTarget
* IDepthBufferTarget
* IStaticMesh
* IMaterial
* IFont
* IParticleEffect
* IPostProcessingProfile
* ILocalizationPackage

Each of these types have their own loaders and factories. The default implementations of particular loader and factory corresponds to the only resource's concrete type. But it should be possible to extend this with plugins. For example,

```cpp
auto texture = pResourceManager->Load<ITexture2D>("test"); /// \note This call uses the default factory and loader for ITexture2D
auto texture2 = pResourceManager->Load<ITexture2D, CustomTexture2DResourceProvider>("test2"); /// \note CustomTexture2DResourceProvider is a special type that defines which loader and factory should be used to load given resource
```