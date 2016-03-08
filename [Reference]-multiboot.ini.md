```
[config]
name         = ROMNAME
description  = ROM DESCRIPTION
type         = android

# optional
[replacements]
kernel  = kernel.img
ramdisk = ramdisk.img
dt      = dt.img
cmdline = androidboot.serialno=ABCDEFGH

[partitions]
boot     = boot.img
system   = system.dyn
data     = data
cache    = cache
modem    = modem.img
```

# Notes
The type of the image is determined by it's file extension:
* none: bind mount directory
* img: loop mount file
* dyn: dynfilefs file
