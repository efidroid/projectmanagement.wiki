Even though this file uses Android's default fstab format it's not used by linux mount managers, so there are some things to take care about.

# Where and how is this fstab used?
* Buildsystem: extract NVVARS partition and provide it to LK
* EDK II: identify and load replacement images for uefi partitions
* multiboot_init: validating multiboot.ini and preparing all multiboot partitions
* EFIDroid Installer: uses the fstab to install EFIDroid to the correct partitions

# Contents
write fstab entries for all partitions which need to participate in the boot process. these are multiboot, nvvars and uefi partitions. read the following sections for more info

## flag: multiboot
Partitions with this flag will be redirected to multiboot installations. This means that you have to at least mark /system /cache and /data as multiboot. It's recommended to mark your modem/firmware partition as multiboot too so different ROM's can use different firmware versions.

## flag: uefi
UEFI gets installed to all partitions with this flag. These should be /boot AND /recovery, so UEFI gets loaded in any case and can handle all boot requests.

## flag: nvvars
The partition with this flag will contain a non-volatile storage section of 0x10000 bytes in size at the end of the partition. Usually this is the same partition as the main UEFI installation(i.e. /boot).

## flag: esp
this defines the location of the virtual ESP(EFI System Partition). Actually it's a directory on a filesystem and not a separate partition.
The partition needs to be big enough to store multiple Android boot images and the directory should be excluded from data wipes of the main Android ROM. Also the location must always be available so you shouldn't use external storage like sdcard's.
Usually ESP is stored in the media directory on the /data partition. Since /data/media needs special handling there's a special flag for it: 'esp=datamedia'.

## mountflags
the mountflags are not used and should be set to 'defaults' for all entries.

## filesystem
this should be either emmc or auto. emmc partitions get copied as raw backups to multiboot-ROM's while 'auto' partitions will be bind-mounted.

## example fstab.multiboot
```

/dev/block/platform/msm_sdcc.1/by-name/system       /system         auto    defaults multiboot
/dev/block/platform/msm_sdcc.1/by-name/cache        /cache          auto    defaults multiboot
/dev/block/platform/msm_sdcc.1/by-name/userdata     /data           auto    defaults multiboot,esp=datamedia
/dev/block/platform/msm_sdcc.1/by-name/boot         /boot           emmc    defaults multiboot,uefi,nvvars
/dev/block/platform/msm_sdcc.1/by-name/recovery     /recovery       emmc    defaults uefi
/dev/block/platform/msm_sdcc.1/by-name/modem        /firmware       emmc    defaults multiboot
```