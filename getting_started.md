Getting Started
===============

Linux, OSX
---

### Required softwares

- CMake
- git
- g++ / clang++
- GNU make
- autoconf


### Build the library, example apps and tests

```bash
mkdir build
cd build
cmake ..
# ex.) or cmake -DCXXDASP_CONFIG_USE_FFT_BACKEND_PFFFT=OFF ..
# ex.) or modify cxxdasp_config.cmake and cmake ..
make
```

---

Android
---

### Required softwares

- CMake
- git
- GNU make
- Android NDK (r9d or r10c+)

#### for Windows users

I recommend to use *[cmder (full version)](http://bliker.github.io/cmder/)* for terminal app and GNU make can be downloaded from *[here](http://www.equation.com/servlet/equation.cmd?fa=make).*
(put make.exe into the cmder/bin directory)

### Build the library, example apps and tests

```bash
cd android
# [optional] Modify android/build-utils/cxxdasp-config.mk
cd dep_libs
./download_dep_libs.sh
# [optional] build FFTS library
cd ..
ndk-build -j8
# ndk-build.cmd   (for Windows)
```

#### [optional] Build FFTS library

1. Modify the build_android.sh file
```bash
#TOOL="4.6"
TOOL="4.8"  # for NDK r9d
TOOL="4.9"  # for NDK r10c
```
2. Open terminal and input the following commands
```bash
export NDK_ROOT=[path to ndk installed directory]
./build_android.sh
```

---

Windows (x86, x86_64)
---

### Required softwares

- CMake
- msys-git (and correctly set the PATH environmental variable)
- Visual Studio Express 2013 for Windows Desktop

### Build the library, example apps and tests

1. Open CMake (cmake-gui) app
2. Specify "{cxxdasp library directory}" as source code path
3. Specify "{cxxdasp library directory}/build" as binary path
4. Press the Configure button and select "Visual Studio 12 2013" (or "Visual Studio 12 2013 Win64") for generator
5. [optional] Tweak configuration checkboxes
6. Press the Generate button
7. Open generated Visual Studio solution file (build/cxxdasp.sln)
8. Build the solution


### Notes

These FFT backend libraries are not supported.

- FFTS
- NE10

---

Android Studio
---

Check the following demo project;
https://github.com/h6ah4i/NdkCxxdaspSkeltonApp

---

Restrictions
---

- Building for iOS is not supported. (pull request is welcome)
- Building for Windows on ARM processor is not supported. (pull request is welcome)

