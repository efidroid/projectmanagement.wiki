## config.ini
```
[variables]
NAME = VALUE
NAME2 = VALUE2

[variables.uefi]
NAME = VALUE
NAME2 = VALUE2
```

All defined variables will be defined globally everywhere in the build system.
Some supported, common variables are:
* **DEVICE_NAME:** Display name of the device. (not the codename)
* **BOOTIMG_BASE:** the initial loading address of LK, this should match the address used by Android
* **LCD_DENSITY:** your device's lcd density. you can obtain this value from the 'ro.sf.lcd_density' variable of your device's build.prop.
* **BOOTIMG_DT:** value for --dt of mkbootimg. you can use '$(DEVICE_DIR)/dt.img' to refer to 'dt.img' located in the device directory
* **BOOTIMG_APPENDED_FDT:** fdt.bin binary to append to the final kernel image.
* **BOOTIMG_PAGESIZE:** value for --pagesize of mkbootimg.
* **BOOTIMG_ADDITIONAL_ARGS:** additional mkbootimg arguments

## fstab.multiboot
See [[Reference] fstab.multiboot](https://github.com/efidroid/projectmanagement/wiki/%5BReference%5D-fstab.multiboot)