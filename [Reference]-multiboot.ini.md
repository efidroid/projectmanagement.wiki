```
[config]
name         = ROMNAME
description  = ROM DESCRIPTION
protect_core = true            # optional boolean, prevents access to non-android partitions

# optional
[replacements]
kernel  = kernel.img  # optional file
ramdisk = ramdisk.img # optional file
dt      = dt.img      # optional file
cmdline = androidboot.serialno=ABCDEFGH # optional string

[partitions]
boot     = boot.img      # file
recovery = recovery.img  # optional file
system   = system.dyn    # file or directory
data     = data          # file or directory
cache    = cache         # file or directory
modem    = modem.img     # file or directory
```

# Notes
The type of the image is determined by it's file extension:
* none: bind mount directory
* img: loop mount file
* dyn: dynfilefs file
