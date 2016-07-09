## Directory structure
* **bootloader/** Base bootloaders
* **bootloader/lk/[VENDOR]/[CODENAME]/** Device specific LK
* **bootloader/lk/common/master/** generic LK (default and recommended)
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
### predefined targets
* **edk2:** build EDKII for the defined device
* **edk2_shell:** this doesn't build anything, it just includes edksetup.sh and opens a bash shell. this is for development
* **lk:** build LK with UEFI payload for the defined device
* **lk_sideload:** make a bootable Android image from LK which can be flashed to boot/recovery or can be sideloaded from fastboot
* **lk_nouefi:** builds LK without UEFI payload. this binary will boot to fastboot
* **lk_nouefi_sideload:** same as 'lk_sideload' but without UEFI payload

** Type make help to get a full list of targets **

### cleanup targets
You can add the clean or distclean suffix to most build target to cleanup a target's build files.

To clean/distclean all targets, run "clean" or "distclean"


## Makefiles
### Device configs
See [[EFIDroid] Porting a new device](https://github.com/efidroid/wiki/wiki/%5BEFIDroid%5D-Porting-a-new-device) for more information

### Modules
When projects provide their own 'CMakeLists.txt' you don't have do worry about anything. If not we're not gonna fork these projects just to add our makefile because EFIDroid's build system is designed to build projects 'from outside' so we can easily update projects using repo manifests and have less maintenance work.

In that case you can create a directory 'build/moduleconfigs/[NAME]' where '[NAME]' is the name of the directory in 'modules/'. Inside that directory you can create a 'EFIDroid.ini'. Look at the existing modules for the usage.

All CMake modules can use libraries registered to the build system without any additional work.


### Compiling for a device (Method one)
When compiling device targets(edk2*, lk*, target_*) you have to tell the build system what device you're building for.

You can do that by either inline-defining or exporting the 'DEVICEID' variable. The value of the variable must be '[VENDOR]/[CODENAME]' which matches the directory structure in 'device/'.

```
DEVICEID=xiaomi/aries make [TARGET]
```

or

```
export DEVICEID=xiaomi/aries # just once`
make [TARGET]
```
--------------------------------------------------------------------

## Compile for you device (Method two)
to add some useful tools to your shell instance, run this command:

with a space after dot
```
. build/envsetup.sh
```

## choose which devcie you want to build
```
lunch
```
### choose the device you want to build
```
root@sn-WorkStation:/mokee/efidroid# lunch
Device name: 
1) lge/hammerheadcaf
2) xiaomi/aries
3) xiaomi/cranco
4) CUSTOM
> 
```
### choose you build type 
    it support `release,debug,userdebug`
```
build type: 
1) RELEASE
2) DEBUG
3) USERDEBUG
> 
```

## build the lk_sideload or lk_nouefi_sideload for you device
```
make lk_sideload
```
or

```
make lk_nouefi_sideload
```
-----------------------------------------------------------------------

### croot
this gets you back to the root directory of the build tree

### mkefidroid
this lets you initiate a build from any directory

### lunch
this sets up the DEVICEID and BUILDTYPE environment variables so you don't have to type them every time you want to build