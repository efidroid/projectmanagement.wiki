## Directory structure
* **bootloader/** Base bootloaders
* **build/** Build system
* **device/[VENDOR]/[CODENAME]/** Device config
* **modules/** userspace modules
* **out/** auto generated build directory
* **prebuilts/** toolchains
* **uefi/apps/** UEFI Apps
* **uefi/edk2/** UEFI main code (Tianocore EDKII)
* **uefi/edk2packages/** additional EDKII packages
* **uefi/lkmodules/** additional LK modules

## Make targets
### most important targets
* **lk_sideload:** make a bootable Android image from LK which can be flashed to boot/recovery or can be sideloaded from fastboot
* **lk_nouefi_sideload:** same as 'lk_sideload' but without UEFI payload

** Type make help to get a full list of targets **

### cleanup targets
You can add the clean or distclean suffix to most build targets to cleanup a target's build files.

To clean/distclean all targets, run "clean" or "distclean"


## Makefiles
### Device configs
See [[EFIDroid] Porting a new device](https://github.com/efidroid/wiki/wiki/%5BEFIDroid%5D-Porting-a-new-device) for more information

### Modules
When projects provide their own 'CMakeLists.txt' you don't have do worry about anything. If not we're not gonna fork these projects just to add our makefile because EFIDroid's build system is designed to build projects 'from outside' so we can easily update projects using repo manifests and have less maintenance work.

In this case you can create a directory 'build/moduleconfigs/[NAME]' where '[NAME]' is the name of the directory in 'modules/'. Inside that directory you can create a 'EFIDroid.ini'. Look at the existing modules for the usage.

All CMake modules can use libraries registered to the build system without any additional work.

### Compiling for a device
first, setup your environment:

```
source build/envsetup.sh
```

### Opt choose
   
    set up the toolchain for build system

   support <b>gcc4,gcc5,gcc6 (default is gcc6)</b>
```
lunch --toolchain
```

then run lunch to select your device and buildtype
```
lunch
```

### build commands
after sourcing 'build/envsetup.sh' you have a few extra tools for building:

#### croot
this gets you back to the root directory of the build tree

#### mkefidroid
this lets you initiate a build from any directory

#### lunch
this sets up the DEVICEID and BUILDTYPE environment variables so you don't have to type them every time you want to build