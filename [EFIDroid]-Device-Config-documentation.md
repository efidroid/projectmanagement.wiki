## config.ini
```
[variables]
NAME = VALUE
NAME2 = VALUE2
```

All defined variables will be defined globally everywhere in the build system.
Some supported, common variables are:
* **DEVICE_NAME:** Display name of the device. This will be used for future OTA builds or device-info screens
* **LK_TARGET:** target LK project to build. This usually matches the SOC name. Check [the sourcecode](https://github.com/efidroid/lk/tree/LA.BF64/project) for a list of supported targets.
* **EDK2_BASE:** loading address of UEFI. This should be MAXMEM - DRAM_SIZE
* **DRAM_SIZE:** initial memory size of UEFI. this usually should be 0x02000000 (32MB)
* **BOOTIMG_BASE:** the initial loading address of LK, this should match the address used by Android
* **LCD_DENSITY:** your device's lcd density. you can obtain this value from the 'ro.sf.lcd_density' variable of your device's build.prop.
* **LK_BASE:** the address to compile LK for. In LK terms this is the MEMBASE. Please note, that android boot images have a [header](https://github.com/efidroid/modules_mkbootimg/blob/master/src/bootimg.h) of 0x8000 in size and get loaded just before the LK_BASE. That means that you can't put LK at 0x0 (or another address where (LK_BASE - 0x8000) is in use).
* **BOOTIMG_DT:** value for --dt of mkbootimg. you can use '$(DEVICE_DIR)/dt.img' to refer to 'dt.img' located in the device directory
* **BOOTIMG_PAGESIZE:** value for --pagesize of mkbootimg.
* **BOOTIMG_ADDITIONAL_ARGS:** additional mkbootimg arguments

## lk_inc.mk
this is a included Makefile but usually only defines variables
common variables:
* **EMMC_BOOT:** this enables the eMMC driver. Most devices need this.
* **DISPLAY_2NDSTAGE:** this enables the 2ndstage LCD driver which relies on the stock bootloader's initialization. This is the recommended setting if the previous bootloader didn't disable the screen because it speeds up the boot process.
* **DEFINES += WITH_DEBUG_UART=1:** enable UART

## fstab.multiboot
this fstab can NOT be just copied from android. it's used in many stages of the boot process to gather specific partition information.
example:
```
/dev/block/platform/msm_sdcc.1/by-name/system       /system         auto    defaults multiboot
/dev/block/platform/msm_sdcc.1/by-name/cache        /cache          auto    defaults multiboot
/dev/block/platform/msm_sdcc.1/by-name/userdata     /data           auto    defaults multiboot,esp=datamedia
/dev/block/platform/msm_sdcc.1/by-name/boot         /boot           emmc    defaults multiboot,uefi,nvvars
/dev/block/platform/msm_sdcc.1/by-name/recovery     /recovery       emmc    defaults uefi
/dev/block/platform/msm_sdcc.1/by-name/modem        /firmware       emmc    defaults multiboot
```

* the column for mount options is not used and should always be 'defaults'
* for partitions with a filesystem use 'auto', 'emmc' otherwise.
* you have to set the flag 'uefi' to both the boot and recovery partitions
* you have to select a esp partition/directory. this has to be a directory that doesn't get wiped from recovery mode, i.e. /data/media