# Notes
- some devices have two modem, boot and system partitions (dualsystem)

# additional reboot modes
```
#define KPANIC_MODE     0x77665508
#define WDOG_MODE       0x77665509
#define OTHER_MODE      0x77665510
#define BOOT0_MODE      0x6f656d10
#define BOOT1_MODE      0x6f656d11
```

# additional atag's
- pureason(0xf1000401): target_check_power_on_reason() | (RESTART_EVENT_*)
- memvendor(0xf1000402): smem_read_alloc_entry(SMEM_ID_VENDOR_DDR2, &ddrinfo, sizeof(unsigned));
- hwversion(0xf1000403): board_platform_version()

[restart_reason parsing](https://github.com/MiCode/mi2_lk/blob/master/target/msm8960/init.c#L311)
```
#define RESTART_EVENT_WDOG      0x10000
#define RESTART_EVENT_MPM       0x20000
#define RESTART_EVENT_SRST      0x30000
#define RESTART_EVENT_SECRST    0x40000
#define RESTART_EVENT_KPANIC    0x80000
#define RESTART_EVENT_NORMAL    0x100000
#define RESTART_EVENT_OTHER     0x200000
```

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
Model: MMC 032G94 (sd/mmc)
Disk /dev/block/mmcblk0: 31268536320B
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start        End           Size          File system  Name      Flags
 1      17408B       178274303B    178256896B    fat16        modem     msftdata
 2      178274304B   178275327B    1024B         fat16                  msftdata
 3      178275328B   178799615B    524288B                    sbl1
 4      178799616B   179323903B    524288B                    sbl2
 5      179323904B   180372479B    1048576B                   sbl3
 6      180372480B   181421055B    1048576B                   rpm
 7      181421056B   182469631B    1048576B                   tz
 8      182469632B   182993919B    524288B                    DDR
 9      182993920B   187188223B    4194304B                   aboot
10      187188224B   188236799B    1048576B                   misc
11      188236800B   191226879B    2990080B                   logo
12      191226880B   192025599B    798720B                    m9kefs1
13      192025600B   192824319B    798720B                    m9kefs2
14      192824320B   192825343B    1024B                      m9kefsc
15      192825344B   201326591B    8501248B                   bk1
16      201326592B   202125311B    798720B                    m9kefs3
17      202125312B   268435455B    66310144B                  bk2
18      268435456B   299891711B    31456256B                  boot
19      299891712B   299892735B    1024B
20      299892736B   315621375B    15728640B                  recovery
21      315621376B   327155711B    11534336B                  bk3
22      327155712B   335544319B    8388608B      ext4         persist
23      335544320B   1409285119B   1073740800B   ext4         system
24      1409285120B  1409286143B   1024B
25      1409286144B  1811939327B   402653184B    ext4         cache
26      1811939328B  31268519423B  29456580096B               userdata
```