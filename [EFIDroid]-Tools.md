# diffatags
after booting lk_nouefi_sideload.img you can use this command to check which patches the stock bootloader applied to your device tree.

# dtb_decompall
decompiles all *.dtb files to *.dts in a directory

# fastbootwrapper
this can be used instead of fastboot(which actually is used by this tool in the background), for more convenient usage of some fastboot commands - especially some provided by EFIDroid.

one of the best features is that fastbootwrapper removes the '(bootloader)' prefix and doesn't limit the maximum line length which improves readability.

See [fastboot commands](https://github.com/efidroid/projectmanagement/wiki/%5BEFIDroid%5D-fastboot-commands) for a list of commands provided by EFIDroid.

# guidgen
generates UEFI GUID's in 4 different formats

# makedtb_rec
compiles all *.dts files to *.dtb in a directory

# qaep
lists all releases for all chipsets provided by Qualcomm, this tool needs a internet connection

# unpackbootimg
this is a modified version of Cynogenmod's code which supports compressed kernels and appended FDT's.

# fdtextract
this tool can split a fdt.img into separate *.dtb files

# qcdtextract
this tool can split a Qualcomm dt.img into separate *.dtb files

# smemparse
this tools parses a SMEM dump. SMEM is a table in RAM with several information about the device and can be dumped using "fastbootwrapper oem dump-mem <ADDR> <LEN>".