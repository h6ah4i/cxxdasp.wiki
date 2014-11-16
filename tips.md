Tips
===============

Develop for non-x86 architectures
---

### AArch32

#### User-mode QEMU

I recommend user-mode QEMU on Ubuntu machine, because it's very convenient.
User-mode QEMU can handle AArch32 binary as if it is a native built binary.

```bash
mkdir build_aarch32
cd build_aarch32
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/build-targets/arm-linux-gnueabi_qemu-static.cmake ..
make

# You can execute aarch32 binaries just same as native binary like this.
./cmake/example/simple-resampler/simple-resampler
```

#### Use Android devices

Most of android devices are using ARM (AArch32) processor.


---

### AArch64

#### User-mode QEMU

I recommend user-mode QEMU on Ubuntu machine, because it's very convenient.
User-mode QEMU can handle AArch64 binary as if it is a native built binary.

```bash
mkdir build_aarch64
cd build_aarch64
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/build-targets/aarch64-linux-gnu_qemu-static.cmake ..
make

# You can execute aarch64 binaries just same as native binary like this.
./cmake/example/simple-resampler/simple-resampler

# However, usermode-QEMU cannot handle GoogleTest linked binaries. It will be crashed.
./cmake/test/sample_format_converter/test_sample_format_converter
```

#### Use Android devices

- Some of the newest (late 2014) Android devices are running on AArch64 processors.


---

### MIPS

#### User-mode QEMU

MIPS cross-compiler can be downloaded from MentorGraphics's web site.

- [Sourcery CodeBench Lite Edition for MIPS GNU/Linux hosted on IA32 Windows, IA32 GNU/Linux](https://sourcery.mentor.com/GNUToolchain/subscription3130?lite=MIPS)


```bash
mkdir build_mips
cd build_mips
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/build-targets/mips-linux-gnu_qemu-static.cmake ..
make
```


---

### MIPS64

#### QEMU

You can try QEMU. (but it's soooo slow...!)

- MIPS, MIPS64 Debian QEMU image file (Big-endian)
    - https://people.debian.org/~aurel32/qemu/mips/

- MIPS, MIPS64 Debian QEMU image file (Little-endian)
    - https://people.debian.org/~aurel32/qemu/mipsel/
