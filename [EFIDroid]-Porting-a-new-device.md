## Device config
the device config is located at 'devices/[VENDOR]/[CODENAME]/config.mk' and this is the minimal configuration:

```
DEVICE_NAME := "Xiaomi MI2"

LK_TARGET := msm8960
LK_BASE   := 0x8a000000

LCD_DENSITY := 320
```

explanation:
* **DEVICE_NAME:** String name of the device. This will be used for future OTA builds or device-info screens
* **LK_TARGET:** target LK project to build. This usually matches the SOC name. Check [the sourcecode](https://github.com/efidroid/lk/tree/master/project) for a list of supported targets.
* **LK_BASE:** the address to compile LK for. In LK terms this is the MEMBASE. Please note, that android boot images have a header of 0x8000 in size and get loaded just before the LK_BASE. That means that you can't put LK at 0x0 (or another address where (LK_BASE - 0x8000) is in use).
* **LCD_DENSITY:** your device's lcd density. you can obtain this value from the 'ro.sf.lcd_density' field of your device's build.prop.