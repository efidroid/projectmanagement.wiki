```
[config]
name         = ROMNAME
description  = ROM DESCRIPTION
protect_core = true            # optional boolean, prevents access to non-android partitions

# optional
[replacements]
kernel  = kernel.img  # optional file
ramdisk = ramdisk.img # optional file
dtb     = dt.img      # optional file
cmdline = androidboot.serialno=ABCDEFGH # optional string

[partitions]
boot     = boot.img      # file
recovery = recovery.img  # optional file
system   = system        # file or directory
data     = data          # file or directory
cache    = cache         # file or directory
modem    = modem.img     # file or directory
```

# Notes
* The partition files must end with '.img' if they're files because that's the way to tell EFIDroid to use a partition image instead of a bind-mount