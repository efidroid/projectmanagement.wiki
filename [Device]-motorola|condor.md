# stock bootloader weirdness
* fastboot boot ignores the boot.img's dt.img
* fastboot boot randomly fails to boot Linux
* aboot edits the cmdline using regex, i.e. the console parameter is set to null

# partition table
```
Found valid GPT with protective MBR; using GPT

Disk /dev/block/mmcblk0: 7733248 sectors, 3776M
Logical sector size: 512
Partition table holds up to 36 entries
First usable sector is 34, last usable sector is 7733214

Number  Start (sector)    End (sector)  Size       Code  Name
   1             256          131327       64.0M   0700  modem
   2          131328          132351        512K   0700  sbl1
   3          132352          132415       32768   0700  DDR
   4          132608          133631        512K   0700  aboot
   5          135608          136007        200K   0700  rpm
   6          136608          137407        400K   0700  tz
   7          137608          137671       32768   0700  sdi
   8          137672          138695        512K   0700  utags
   9          138696          142791       2048K   0700  logs
  10          142792          147455       2332K   0700  padA
  11          147456          148479        512K   0700  abootBackup
  12          150456          150855        200K   0700  rpmBackup
  13          151456          152255        400K   0700  tzBackup
  14          152456          152519       32768   0700  sdiBackup
  15          152520          153543        512K   0700  utagsBackup
  16          153544          155647       1052K   0700  padB
  17          155648          158719       1536K   0700  modemst1
  18          158720          161791       1536K   0700  modemst2
  19          161792          162767        488K   0700  hob
  20          162768          162831       32768   0700  dhob
  21          163072          166143       1536K   0700  fsg
  22          166144          166145        1024   0700  fsc
  23          166146          166161        8192   0700  ssd
  24          166162          168209       1024K   0700  sp
  25          168210          168465        128K   0700  cid
  26          168466          174609       3072K   0700  pds
  27          174610          182801       4096K   0700  logo
  28          182802          190993       4096K   0700  clogo
  29          191232          207615       8192K   0700  persist
  30          207616          208639        512K   0700  misc
  31          208640          229039        9.9M   0700  boot
  32          229040          249599       10.0M   0700  recovery
  33          249600         1179647        454M   0700  cache
  34         1179648         3014655        896M   0700  system
  35         3014656         3031039       8192K   0700  kpan
  36         3031040         7731967       2295M   0700  userdata
```