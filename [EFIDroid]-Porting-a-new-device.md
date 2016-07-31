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

## configure build system for the new device
```
lunch
```
and select your newly created device

## Compile NOUEFI variant of LK
Now you can build LK with the following command:
```
make -jX lk_nouefi_sideload
```
The "X" stands for the number of jobs. A good value to use is the number of cores of your processor. (including virtual ones if you have Hyperthreading enabled).
If error messages get scrambled you should use the number 1.

## boot NOUEFI LK
the previous command should produce a file called out/target/[vendor]/[codename]/lk_nouefi_sideload.img which you can either flash or 'fastboot boot' to your device.

if everything went well you'll have your device in a custom fastboot state.

## update loading addresses
while your device is booted in NOUEFI mode and connected to your computer you can run the following command to do so:

```
finalize_device device/[VENDOR]/[CODENAME]
```

## Display driver
this probably is the most complicated part. If the 2NDSTAGE driver doesn't work for you, you have to write a panel driver.
You may want to get in contact with others on [Slack](http://join-efidroid.rhcloud.com/) to discuss this.

## compile UEFI
Now you can build the whole project with the following command:
```
make -jX lk_sideload
```

## boot UEFI
the previous command should produce a file called out/target/[vendor]/[codename]/lk_sideload.img which you can either flash or 'fastboot boot' to your device.

if everything went well you'll see the UEFI UI and you're done porting.


## Stability test
go through the [stability checklist](https://github.com/efidroid/projectmanagement/wiki/%5BEFIDroid%5D-Device-port-stability-checklist)