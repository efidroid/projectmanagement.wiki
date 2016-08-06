# Notes
- some devices have two modem, boot and system partitions (dualsystem)

# RAM ptable
```
ID	Address                              	  Size	Attr	Cat	Domain	Type	Parts
0:	0x0000000080000000-0x00000000c0000000	   1GB	rw	sdram	default	sys	8
1:	0x00000000c0000000-0x0000000100000000	   1GB	rw	sdram	default	sys	8
2:	0x0000000000020000-0x0000000000040000	 128kB	rw	iram	default	sys	0
3:	0x000000002a000000-0x000000002a060000	 384kB	rw	imem	default	sys	0
4:	0x000000008ff00000-0x0000000090000000	   1MB	rw	sdram	default	boot1	0
5:	0x0000000088f00000-0x0000000089000000	   1MB	rw	sdram	default	appsbl	0
```

# partition table
```
Found valid GPT with protective MBR; using GPT

Disk /dev/block/mmcblk0: 61071360 sectors, 1148M
Logical sector size: 512
Partition table holds up to 28 entries
First usable sector is 34, last usable sector is 61071326

Number  Start (sector)    End (sector)  Size       Code  Name
   1              34          348191        169M   0700  modem
   2          348192          348193        1024   0700  
   3          348194          349217        512K   0700  sbl1
   4          349218          350241        512K   0700  sbl2
   5          350242          352289       1024K   0700  sbl3
   6          352290          354337       1024K   0700  rpm
   7          354338          356385       1024K   0700  tz
   8          356386          357409        512K   0700  DDR
   9          357410          365601       4096K   0700  aboot
  10          365602          367649       1024K   0700  misc
  11          367650          373489       2920K   0700  logo
  12          373490          375049        780K   0700  m9kefs1
  13          375050          376609        780K   0700  m9kefs2
  14          376610          376611        1024   0700  m9kefsc
  15          376612          393215       8302K   0700  bk1
  16          393216          394775        780K   0700  m9kefs3
  17          394776          524287       63.2M   0700  bk2
  18          524288          585725       29.9M   0700  boot
  19          585726          585727        1024   0700  
  20          585728          616447       15.0M   0700  recovery
  21          616448          638975       11.0M   0700  bk3
  22          638976          655359       8192K   0700  persist
  23          655360         2752509       1023M   0700  system
  24         2752510         2752511        1024   0700  
  25         2752512         3538943        384M   0700  cache
  26         3538944        61071326       27.4G   0700  userdata
```