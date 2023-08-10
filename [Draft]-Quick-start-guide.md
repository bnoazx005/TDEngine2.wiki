# Quick start guide

Revision:
* 0.1   - TDEngine2 0.6.x [2023-08-08]

This article briefly introduce you into the features of TDEngine2's SDK. It'll be mostly helpful for users who suffer from issues during build process or have critical crashes of any utility from the toolset.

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

## Preparing resources

## Testing

## Known issues and their fixes
