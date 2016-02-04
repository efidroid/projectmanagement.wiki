## Important note
**At the moment, only device with Qualcomm chipsets are supported. If you are a developer with another device AND you got a good way to debug(UART, JTAG, ...) please contact me so we can try to make it work.**

## Device config
Semi-auto created device configs based off of your devices stock boot.img can be used to set up everything from memory offsets, to device tree support (note only 32 bit devicetree support, x64 support will be added).

There will be a few things that you will still need to specify, such as platform and screen density.

initial creation from an existing boot.img or recovery.img
./build/tools/create_device /path/to/boot.img

this creates a compatible tree to allow u to make your device boot but with some parameters missing.
If you can compile the target lk_nouefi_sideload and it boots: 
run the following command to finalize the config:
build/tools/finalize_device devices/[VENDOR]/[CODENAME]
the device config is located at 'devices/[VENDOR]/[CODENAME]/config.ini' and this is the minimal configuration:

```
[variables]
DEVICE_NAME = Xiaomi MI2

LK_TARGET    = msm8960
EDK2_BASE    = 0x90000000

BOOTIMG_BASE     = 0x80200000

LCD_DENSITY = 320
```

explanation:
* **DEVICE_NAME:** Display name of the device. This will be used for future OTA builds or device-info screens
* **LK_TARGET:** target LK project to build. This usually matches the SOC name. Check [the sourcecode](https://github.com/efidroid/lk/tree/master/project) for a list of supported targets.
* **EDK2_BASE:** loading address of UEFI. This usually matches the SCRATCH_ADDR variable which u can find in bootloader/lk/common/master/target/[TARGET]/rules.mk
* **BOOTIMG_BASE:** the initial loading address of LK, this should match the address you use for your android boot images
* **LCD_DENSITY:** your device's lcd density. you can obtain this value from the 'ro.sf.lcd_density' field of your device's build.prop.

Other, optional variables:
* **LK_BASE:** the address to compile LK for. In LK terms this is the MEMBASE. Please note, that android boot images have a [header](https://github.com/efidroid/modules_mkbootimg/blob/master/src/bootimg.h) of 0x8000 in size and get loaded just before the LK_BASE. That means that you can't put LK at 0x0 (or another address where (LK_BASE - 0x8000) is in use).
* **BOOTIMG_DT:** value for --dt of mkbootimg.
* **BOOTIMG_PAGESIZE:** value for --pagesize of mkbootimg.
* **BOOTIMG_ADDITIONAL_ARGS:** additional mkbootimg arguments

## lk_inc.mk
This optional file gets included from LK's build system and allows you to set or overwrite some configs.
The file looks like this:
```
EMMC_BOOT := 1
DISPLAY_2NDSTAGE := 1
```
explanation:
* **EMMC_BOOT:** this enables the eMMC driver. Most devices need this.
* **DISPLAY_2NDSTAGE:** this enables the 2ndstage LCD driver which relies on the stock bootloader's initialization. This is the recommended setting if the previous bootloader didn't disable the screen because it speeds up boot.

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
* **oem bootaddresses:** This tells you the hardcoded bootaddresses. says 'from boot image' if they're not forced. example:
```
kernel: 0x00008000
kernel64: 0x0000000000080000
ramdisk: 0x02000000
tags: 0x01e00000
```
* **oem findbootimages:** This searches for boot images and prints their information. example:
```
found QCOM image on sbl2
	ID:22(sbl2) version:3
	Image: src:00000000 dst:2e000000 sz:0001ffe0
	Signature: src:2e01ffe0 sz:00000000
	CERT chain: src:2e01ffe0 sz:00000000
	code size: 0001ffe0
found QCOM image on sbl3
	ID:24(sbl3) version:3
	Image: src:00000000 dst:8ff00000 sz:0004a15c
	Signature: src:8ff4a15c sz:00000000
	CERT chain: src:8ff4a15c sz:00000000
	code size: 0004a15c
found QCOM image on rpm
	ID:23(rpm) version:3
	Image: src:00000000 dst:00020000 sz:00022280
	Signature: src:00042280 sz:00000000
	CERT chain: src:00042280 sz:00000000
	code size: 00022280
found QCOM image on tz
	ID:25(tz) version:3
	Image: src:00000000 dst:2a000000 sz:00031188
	Signature: src:2a031188 sz:00000000
	CERT chain: src:2a031188 sz:00000000
	code size: 00031188
found QCOM image on aboot
	ID:5(appsbl) version:3
	Image: src:00000000 dst:88f00000 sz:0010fc28
	Signature: src:8900fc28 sz:00000000
	CERT chain: src:8900fc28 sz:00000000
	code size: 0010fc28
found Android image on boot
	Kernel: addr:80208000 sz:00713640
	Ramdisk: addr:82200000 sz:000b6c0e
	Second: addr:81100000 sz:00000000
	Tags Addr:80200100, DTB sz:00000000
	pagesize:2048
found Android image on recovery
	Kernel: addr:80208000 sz:00714cc8
	Ramdisk: addr:82200000 sz:00472c98
	Second: addr:81100000 sz:00000000
	Tags Addr:80200100, DTB sz:00000000
	pagesize:2048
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
```

## Choosing your LK_BASE
Once you've obtained all device information with a nouefi build of LK you can start defining your final LK_BASE. The important information we got from LK is:
* SDRAM range: 0x80000000-0xffffffff
* framebuffer: 0x89100000-0x89808000
* not all RAM is usable(see oem lk_log)
* stock LK is loaded at 0x88f00000 (see oem findbootimages)
* kernel get's loaded at 0x80208000, ramdisk at 0x82200000, tags at 0x80200100
* address forcing is disabled(it's enabled in the example just for reference, oem bootaddresses)

If available you should use the same address as your stock bootloader.

**Rules:**
* don't use the framebuffer address
* don't use the kernel/ramdisk/tags address + 44MB
* check the next section 'Runtime memory layout' for information on the size

### Runtime memory layout
* LK get's loaded to BOOTIMG_BASE and later relocated to LK_BASE and is 0x100000(1MB) in size
* once LK is loaded, it moves the UEFI payload to EDK2_BASE.
* on initialization UEFI only has access to the memory range EDK2_BASE -> (EDK_BASE+0x01000000). Later it uses the whole RAM when it got the mapping from the LKApi. Please take care of these 16MB when choosing your base address.
* UEFI then uses all memory that Linux would use too(check oem lk_log). It allocates new memory at the top(high addresses) so the boot memory remains unused.

## Display driver
this probably is the most complicated part. It should work flawlessly as long as you don't need a custom command to trigger flushing the framebuffer.
You may want to get in contact with others on [Slack](http://join-efidroid.rhcloud.com/) to discuss this.