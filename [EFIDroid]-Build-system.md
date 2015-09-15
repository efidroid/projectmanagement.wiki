## Directory structure
* **build/** Build system
* **device/[VENDOR]/[CODENAME]/** Device config
* **lk/[VENDOR]/[CODENAME]/** Device specific LK
* **lk/common/master/** generic LK (default and recommended)
* **out/** auto generated build directory
* **prebuilts/** toolchains
* **projects/** projects that can be compiled for both host and target and usually are used for userspace applications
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

### Project targets
Any project located int "projects/[NAME]/" can be built for both host(the build device) and target(the device you're building for).

Valid project types are CMake and autoconf while CMake is the preferred one.
Please note that the name of the project always is the directory name, not any name you defined in your 'CMakeLists.txt'.

you can build a target using "target_[NAME]" and "host_[NAME]".

### cleanup targets
You can add the clean or distclean suffix to any build target to cleanup a target's build files.

To clean/distclean all targets, run "clean" or "distclean"


## Makefiles
### Device configs
See [[EFIDroid] Porting a new device](https://github.com/efidroid/wiki/wiki/%5BEFIDroid%5D-Porting-a-new-device) for more information

### projects
When projects provide their own 'CMakeLists.txt' you don't have do worry about anything. If not we're not gonna fork these projects just to add our makefile because EFIDroid's build system is designed to build projects 'from outside' so we can easily update projects using repo manifests and have less maintenance work.

In that case you can create a directory 'build/projectconfig/[NAME]' where '[NAME]' is the name of the directory in 'projects/'. Inside that directory you can create a 'CMakeLists.txt'. The build system automatically provides the 'EFIDROID_PROJECT_SRC' variable so that's how you have to refer to files and directories inside the project's source code. 'build/projectconfig/[NAME]' is available from the 'CMAKE_SOURCE_DIR' variable.

Even if the project has a 'CMakeLists.txt' file you may still need to define dependenies on other projects. you can do that by creating a file called 'dependencies' in 'build/projectconfig/[NAME]' where you can add project names separated by any whitespace(tabs, spaces and newlines).
At the  moment it's not possible to use non-project targets as dependencies.

Inside the project's 'CMakeLists.txt' you can link libraries compiled by other cmake projects using the 'importlib' function. call it like 'importlib([PROJECTNAME] [LIBRARYNAME])' where PROJECTNAME is the name of the project that compiled LIBRARYNAME.
An important thing to note is that you can't use the function before the 'project' command.


### Compiling for a device
When compiling device targets(efk2*, lk*, target_*) you have to tell the build systemm what device you're building for.

You can do that by either inline-defining or exporting the 'DEVICEID' variable. The value of the variable must be '[VENDOR]/[CODENAME]' which matches the directory structure in 'device/'.

```
DEVICEID=xiaomi/aries make [TARGET]
```

or

```
export DEVICEID=xiaomi/aries # just once`
make [TARGET]
```

Also, you don't have to add officially supported devices to your manifest because the build system automatically fetches the sources when you try to build a missing device.