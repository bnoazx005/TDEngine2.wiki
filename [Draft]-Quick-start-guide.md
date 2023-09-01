# Quick start guide

Revision:
* 0.1   - TDEngine2 0.6.x [2023-08-08]

This article briefly introduce you into the features of TDEngine2's SDK. It'll be mostly helpful for users who suffer from issues during build process or have critical crashes of any utility from the toolset.

## Prerequisites

Here is the list of required tools that's involved into building process:

1. Python 3.x (some scripts / git hooks / etc)
2. CMake 3.8 and higher
3. MSVC (win) (15.x or higher) or g++ (UNIX) (9 version or higher) compilers
4. installed FMOD dev kit

## Building

Total process of building consists of the following steps:
1. Pull all used submodules. 
2. 3rd party libraries building (zlib, bullet3, box2d, etc).
3. Code generation stage.
4. TDEngine2's toolset building.

For the first time you can use prepared scripts from /build directory which simplify the process. But all of the stages can be done manually and explained below (just in a few paragraphs after this). The followings are

```console
prepare_build_generic_unix.sh 
prepare_build_generic_win.bat
```

In both cases arguments should be provided for the scripts. The only thing that should be noticed that **./prepare_build_generic_unix.sh** expects single argument which is **BUILD_TYPE** whereas prepare_build_generic_win.bat awaits two **GENERATOR_TYPE** and **BUILD_TYPE**.

* GENERATOR_TYPE = any allowed value from https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#manual:cmake-generators(7)
* BUILD_TYPE = Debug | Release

There are also two additional aliases for those who uses Visual Studio 2017/2022. Basically they just predefine GENERATOR_TYPE argument and user should specify only BUILD_TYPE as in case of prepare_build_generic_unix.sh.
```console
prepare_build_vs2017_win64.bat
prepare_build_vs2022_win64.bat
```

After successfull execution of the scripts two new directories should be appeared in root directory which are bin/BUILD_TYPE/ and out/. The first one contains all binaries which includes libraries and toolset's utilities and the second one is temporary directory for different intermediate files. The next step is a resources' compilation (for the moment of writing this article the only resource types that should be prebuilt are meshes both static and animated.

## Preparing resources

The engine supports many formats for resources and some of them as meshes should be prepared before can be read in runtime. In future most of them will be compiled offline to speed up their loading. All the information that's been extracted from parsing raw formats are placed in manifests files. There are two types of them which are **build settings manifest** and **runtime meta manifest**.

### Resources manifests

A build settings manifest is a database file that contains all settings for specific resources that should be used during compilation process. Some of this properties can be also migrated into runtime manifest.

A runtime meta manifest is a resources database that's used only in runtime and is generated from build settings using **TDE2ResourcesEd** utility. For instance in case of textures it stores information about their filtering type, mip-maps, etc. 

Both of them should be placed in resources' root directory. In case of **SandboxGame** it's SandboxGame/Resources/ path. Although it's better to use manifests the engine also supports low-level configuration of resources. You can for example compile all your mesh files via tde2_mesh_converter separately. But the utility provides an option that allows bucket processing.

### Converters

Now the only converter that's part of the toolset is **tde2_mesh_converter**. It's used to convert raw mesh files (from Blender, 3Ds Max/Maya) into internal engine's format which is *.mesh. Full its specification of the format is described [here](https://github.com/bnoazx005/TDEngine2/wiki/%5BDraft%5D-Binary-mesh-files-format-specification). To prepare some file just type the following command in console/terminal:
```console
TODO
```

But it's too complicated, low-level-ish and error prone way. Soon you will find out that's not comfort to type in same lines for tons of file. Therefore **tde2_mesh_converter** have another mode which supports batched processing. And this is the place where manifests come handy. To build all the resources you just need to write the single line:
```console
tde2_mesh_converter --resources_manifest PATH_TO_YOUR_BUILD_MANIFEST
```
That's it! If everything went alright you'll find a bunch of new files in Resources/ directory.

TODO How to organize resources directories for the projects

## Project configuration

TODO Add information about CGameUserSettings
TODO Expain the concept of project settings and how they should be prepared

## Testing

## Known issues and their fixes
