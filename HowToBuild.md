# How to Build minamo-g4-kernel

## Setup Toolchain

```
git clone https://bitbucket.org/UBERTC/aarch64-linux-android-4.9-kernel.git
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
make ARCH=arm64 CROSS_COMPILE=../aarch64-linux-android-4.9-kernel/bin/aarch64-linux-android- cyanogenmod_h815_defconfig
```

```
make ARCH=arm64 CROSS_COMPILE=../aarch64-linux-android-4.9-kernel/bin/aarch64-linux-android- -j8
```

