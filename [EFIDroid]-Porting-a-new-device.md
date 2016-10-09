## Important note
**At the moment, only devices with Qualcomm chipsets are supported. If you are a developer with another device AND you got a good way to debug(UART, JTAG, ...) please contact me so we can try to make it work.**

# environment setup
in case you haven't done so yet, run this command to setup your environment:
```
source build/envsetup.sh
```
See [Build system](https://github.com/efidroid/projectmanagement/wiki/%5BEFIDroid%5D-Build-system) for more information

## Generating the initial device tree
You can automatically generate a basic device config from an existing Android or Recovery boot image of your device. If your device doesn't support boot.img's please get in contact with me because there are more things to fix then.
```
create_device /path/to/boot.img
```
This command asks for a few information you'll have to enter then.

### LK branch
look at the [List of supported SOC's](https://github.com/efidroid/projectmanagement/wiki/%5BLK%5D-Merge-status) to check if you may have to use an alternative LK branch.

In case of qcom/LA.BR add this to your config.ini:
```
LK_SOURCE = qcom/LA.BR
```
and create a file called efidroid.dependencies with the following contents:
```
[
  {
    "repository": "bootloader_lk",
    "target_path": "bootloader/lk/qcom/LA.BR",
    "branch": "qcom/LA.BR"
  }
]
```

## configure build system for the new device
```
lunch
```
and select your newly created device

## Compile NOUEFI variant of LK
Now you can build LK with the following command:
```
make -jX lk
```
The "X" stands for the number of jobs. A good value to use is the number of cores of your processor. (including virtual ones if you have Hyperthreading enabled).
If error messages get scrambled you should use the number 1.

## boot NOUEFI LK
the previous command should produce a file called out/target/[vendor]/[codename]/lk.img which you can either flash or 'fastboot boot' to your device.

if everything went well you'll have your device in a custom fastboot state.

## update loading addresses
while your device is booted in NOUEFI mode and connected to your computer you can run the following command to do so:

```
finalize_device device/[VENDOR]/[CODENAME]
```

**NOTE: at this point you have to delete the out-directory if you ever want to build the NOUEFI variant again (e.g. for testing)**

## Display driver
There are two different drivers and they can be selected from your device's lk_inc.mk.
The default one is `DISPLAY_2NDSTAGE` which relies on the stock bootloader having initialized the screen already.
If that you doesn't work you can try `DISPLAY_2NDSTAGE_DTB` which uses information from your device's dt.img to initialize the screen. Of course, this only works if you device does use a device tree instead of classical atags.

If all screen information in LK are correct but the screen still doesn't work, you are using the `DISPLAY_2NDSTAGE` driver and your device has a panel operating in command mode, then you can try to add the following option to your lk_inc.mk:
```
DEFINES += WITH_2NDSTAGE_DISPLAY_DMA_TRIGGER
```

If that still doesn't work for you, you can get in contact with others on [Slack](http://join-efidroid.rhcloud.com/) to discuss the problem.

## compile UEFI
Now you can build the whole project with the following command:
```
make -jX uefi
```

## boot UEFI
the previous command should produce a file called out/target/[vendor]/[codename]/uefi_boot.img which you can either flash or 'fastboot boot' to your device.

if everything went well you'll see the UEFI UI and you're done porting.


## Stability test
go through the [stability checklist](https://github.com/efidroid/projectmanagement/wiki/%5BEFIDroid%5D-Device-port-stability-checklist)


## local OTA server for using EFIDroid Manager with a new device
- Enable the [optional manifest](https://github.com/efidroid/manifest#enabling-optional-manifest) and re-sync
- add your device to `ota/devices.json`
- run `make otapackage`
- add a new device directory: `ota/[VENDOR]/[DEVICE]`
- create ota/[VENDOR]/[DEVICE]/info.json and add a new release. example:
```
[
  {
    "file": "http://IP:PORT/builds/[VENDOR]/[DEVICE]/otapackage-20160825-[VENDOR]_[DEVICE].zip",
    "timestamp": 0
  }
]
```
make sure that you use the correct filename(the date part changes over time) and that the timestamp of the file you want to use is the highest in the file (in case you have multiple entries for some reason)
- run `start_local_otaserver PORT`
- open a root shell on your Android device and run `setprop efidroid.server_url "http://IP:PORT"`