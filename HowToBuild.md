# How to Build minamo-g4-kernel

## Setup Toolchain

```
git clone https://bitbucket.org/DespairFactor/aarch64-linux-android-4.9-kernel.git
```

## Setup Kernel Sourcecode

```
git clone https://github.com/mordiford/minamo-g4-kernel.git -b cm-13.0
```

## Build

```
cd minamo-g4-kernel
```

```
export ARCH=arm64
```
```
export CROSS_COMPILE=../aarch64-linux-android-4.9-kernel/bin/aarch64-linux-android-
```
```
make cyanogenmod_h815_defconfig
```
```
make -j8
```

you can get `arch/arm64/boot/Image.gz-dtb`