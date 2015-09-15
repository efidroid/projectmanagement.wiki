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

## lk_inc.mk
This optional file gets included from LK's build system and allows you to set or overwrite some configs.
The file looks like this:
```
EMMC_BOOT := 1
DISPLAY_2NDSTAGE := 1
```
explanation:
* **EMMC_BOOT:** this enables the eMMC driver. Most devices need this.
* **DISPLAY_2NDSTAGE:** this enabled the 2ndstage LCD driver which relies on the stock bootloader's initialization. This is the recommended setting if the previous bootloader didn't disabled the screen because it speeds up boot.

## NOUEFI build
I recommend building a nouefi build first using the Linux kernel address(--base + 0x8000 of the mkbootimg command) using 'make lk_nouefi_sideload'. This builds a pure LK sideload image which you can use to test if LK works correctly and also allows you to read some important device information you'll need later on.

The nouefi image boots your device to a custom fastboot mode with additional commands:
* **oem fbconfig:** this shows framebuffer information. example:
```
fbcon_config:
	base: 0x89100000 (end: 0x89808000)
	width: 720
	height: 1280
	stride: 720
	bpp: 24
	format: 3
	update_start: 0x8a00876c
	update_done: 0x0
```
* **oem ram-ptable:** This shows the memory information from Qualcomm shared memory. example:
```
ID	Address              	  Size	Attr	Cat	Domain	Type	Parts
0:	0x80000000-0xc0000000	   1GB	rw	sdram	default	sys	8
1:	0xc0000000-0x00000000	   1GB	rw	sdram	default	sys	8
2:	0x00020000-0x00040000	 128kB	rw	iram	default	sys	0
3:	0x2a000000-0x2a060000	 384kB	rw	imem	default	sys	0
4:	0x8ff00000-0x90000000	   1MB	rw	sdram	default	boot1	0
5:	0x88f00000-0x89000000	   1MB	rw	sdram	default	appsbl	0
```
* **oem lk_log:** This is only available if you added 'DEFINES += WITH_DEBUG_LOG_BUF=1' to your lk_inc.mk (don't do that for production) and shows you the buffered log messages. it shows you important information about the atagparser. example:
```
[0] welcome to lk
[10] bootargs: 0x0 0xf6d 0x89ff8100 0x4
[10] machinetype: 3949
[10] 0x80200000-0x88e00000
[10] 0x89000000-0x8da00000
[10] 0x8f700000-0x8fe00000
[20] 0x8ec00000-0x8f000000
[20] 0x8ff00000-0x90000000
[20] 0x90000000-0xc0000000
[20] 0xc0000000-0x00000000
[30] Ignoring unrecognised tag 0xf1000401
[30] Ignoring unrecognised tag 0xf1000403
[30] Ignoring unrecognised tag 0xf1000402
[40] cmdline=[ androidboot.emmc=true androidboot.serialno=XXXXXXXX androidboot.baseband=mdm]
[50] [orig] platform_id=109 variant_id=8 soc_rev=10001
[60] platform_init()
[60] target_init()
[120] ERROR: Partition table not found
[120] No 'frp' partition found
[120] mdp_dump_config: trigger_ctrl=0x40 te_sel=0 mdp_trigger=4 dma_trigger=0
[130] ERROR: Partition table not found
[170] fastboot_init()
[190] USB init ept @ 0x8a07b000
[210] udc_start()
[320] -- reset --
[330] -- portchange --
[490] -- reset --
[490] -- portchange --
[660] fastboot: processing commands
[1230] fastboot: oem help
[3590] fastboot: oem lk_log

```