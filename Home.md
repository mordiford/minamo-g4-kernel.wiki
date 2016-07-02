# Important notice:
**This kernel development has already stopped.**  
All features are imported to https://github.com/genesixx/LlamaSweet-msm8992 , I recommend it.

# minamo-g4-kernel [OUTDATED]

Custom kernel for LG G4 (H815/H811) with CM-13.0 based ROMs!

## Features

### CPU Governor

- **alucard**
- zzmoove
- barry_allen
- intelliactive
- elementalx
- wheatley
- impulse
- interactive
- ondemand
- userspace
- powersave
- lionheart
- bioshock
- performance

### GPU Governor

- bw_hwmon
- bw_vbif
- gpubw_mon
- msm-adreno-tz
- cpufreq
- userspace
- powersave
- performance
- simple_ondemand

### I/O Scheduler

- noop
- deadline
- row
- cfq
- bfq
- fiops
- zen
- sioplus

### File System

- **F2FS** - Flash-Friendly File System. Require: F2FS-supported Custom Recovery(Official TWRP can't mount it)
- ext4

## Thanks

- [@genesixx](https://github.com/genesixx)
    - minamo-g4-kernel is based on [genesixx/Llamasweet-msm8992](https://github.com/genesixx/Llamasweet-msm8992)
- CyanogenMod Developers
    - kernel's updates cherry-picked from [CyanogenMod/android_kernel_lge_msm8992](https://github.com/CyanogenMod/android_kernel_lge_msm8992)
- [@Alucard24](https://github.com/Alucard24/)
    - `alucard` CPU Governor