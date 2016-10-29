## config.ini
```
[variables]
NAME = VALUE
NAME2 = VALUE2
```

All defined variables will be defined globally everywhere in the build system.
Some supported, common variables are:
* **DEVICE_NAME:** Display name of the device. (not the codename)
* **LK_TARGET:** target LK project to build. This usually matches the SOC name. Check [the sourcecode](https://github.com/efidroid/bootloader_lk/tree/qcom/LA.BF64/project) for a list of supported targets.
* **EDK2_BASE:** loading address of UEFI. This should be MAXMEM - DRAM_SIZE
* **EDK2_SIZE:** initial memory size of UEFI. this usually should be 0x02000000 (32MB)
* **BOOTIMG_BASE:** the initial loading address of LK, this should match the address used by Android
* **LCD_DENSITY:** your device's lcd density. you can obtain this value from the 'ro.sf.lcd_density' variable of your device's build.prop.
* **LK_BASE:** the address to compile LK for. In LK terms this is the MEMBASE.
* **BOOTIMG_DT:** value for --dt of mkbootimg. you can use '$(DEVICE_DIR)/dt.img' to refer to 'dt.img' located in the device directory
* **BOOTIMG_APPENDED_FDT:** fdt.bin binary to append to the final kernel image.
* **BOOTIMG_PAGESIZE:** value for --pagesize of mkbootimg.
* **BOOTIMG_ADDITIONAL_ARGS:** additional mkbootimg arguments
* **LK_SOURCE:** custom LK source tree relative to bootloader/lk

## lk_inc.mk
this Makefile gets included in LK's build system and usually only defines common variables:
* **EMMC_BOOT:** this enables the eMMC driver. Most devices need this.
* **DISPLAY_2NDSTAGE:** this enables the 2ndstage LCD driver which relies on the stock bootloader's initialization. This is the recommended setting if the previous bootloader doesn't disable the screen because it speeds up the boot process and improves compatibility.
* **DEFINES += WITH_DEBUG_UART=1:** enable UART

## fstab.multiboot
See [[Reference] fstab.multiboot](https://github.com/efidroid/projectmanagement/wiki/%5BReference%5D-fstab.multiboot)