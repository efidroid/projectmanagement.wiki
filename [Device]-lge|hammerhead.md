# chosen node
```
cmdline=[uart_console=enable lge.kcal=0|0|0|x lge.rev=rev_11 androidboot.laf androidboot.emmc=true fastboot=true androidboot.serialno=075c8007211588b6 androidboot.bootloader=HHZ12h androidboot.baseband=msm bootreason=fastboot androidboot.hardware.sku=D820 androidboot.hardware.ddr=elpida androidboot.hardware.display=orise multiboot.debug=4
```

# RAM ptable
```
ID	Address                              	  Size	Attr	Cat	Domain	Type	Parts
0:	0x0000000000000000-0x0000000040000000	   1GB	rw	sdram	default	sys	8
1:	0x0000000040000000-0x0000000080000000	   1GB	rw	sdram	default	sys	8
2:	0x00000000fc100000-0x00000000fc120000	 128kB	rw	iram	default	sys	0
3:	0x00000000fe800000-0x00000000fe840000	 256kB	rw	imem	default	sys	0
4:	0x000000000fe00000-0x000000000ff00000	   1MB	rw	sdram	default	boot1	0
```


# full boot log
```
D/[0] smem ram ptable found: ver: 0 len: 5
E/[0] tried to map 0x0fc00000-0x0fd00000 as XN - ignore
E/[0] tried to map 0x0fb00000-0x0fc00000 as XN - ignore
E/[0] tried to map 0x0fa00000-0x0fb00000 as XN - ignore
E/[0] tried to map 0x0f900000-0x0fa00000 as XN - ignore
D/[0] smem ram ptable found: ver: 0 len: 5
I/[0] welcome to lk

D/[0] calling constructors
D/[0] initializing heap
D/[0] initializing threads
D/[0] initializing dpc
D/[0] initializing timers
D/[0] creating bootstrap completion thread
D/[10] top of bootstrap2()
I/[10] bootargs: 0x0 0x0 0x1e00000 0x8000
I/[10] 0x0000000000000000-0x000000003fffffff
I/[10] 0x0000000040000000-0x000000007fffffff
I/[10] machinetype: 65686
I/[10] cmdline=[uart_console=enable lge.kcal=0|0|0|x lge.rev=rev_11 androidboot.laf androidboot.emmc=true fastboot=true androidboot.serialno=075c8007211588b6 androidboot.bootloader=HHZ12h androidboot.baseband=msm bootreason=fastboot androidboot.hardware.sku=D820 androidboot.hardware.ddr=elpida androidboot.hardware.display=orise multiboot.debug=4]
D/[10] smem ram ptable found: ver: 0 len: 5
I/[10] [LK]   plat=126/0 variant=150/2/2 socrev=20002 subtype=0/0/0/0 pmic_rev=<1/1/3> <2/1/2> <0/0/0> <0/0/0>
I/[10] [TAGS] plat=126/0 variant=150/2/1 socrev=20001 subtype=0/0/0/0 pmic_rev=<0/0/0> <0/0/0> <0/0/0> <0/0/0>
D/[10] initializing platform
I/[10] platform_init()
D/[10] initializing target
I/[10] target_init()
D/[20] GPIO 3 status is 1
D/[30] GPIO 2 status is 1
D/[30]  Initializing MMC host data structure and clock!
D/[40] Decoded CID fields:
D/[40] Manufacturer ID: 45
D/[40] OEM ID: 0x100
D/[40] Product Name: SEM16G
D/[40] Product revision: 0.7
D/[40] Product serial number: 211588B6
D/[40] Manufacturing date: 1 1998
D/[40] Decoded CSD fields:
D/[40] cmmc_structure: 3
D/[40] card_cmd_class: f5
D/[40] write_blk_len: 512
D/[40] read_blk_len: 512
D/[40] r2w_factor: 2
D/[40] sector_size: 0
D/[40] c_size_mult:7
D/[40] c_size: 4095
D/[40] nsac_clk_cycle: 0
D/[40] taac_ns: 10000000
D/[40] tran_speed: 0 kbps
D/[40] erase_blk_len: 1
D/[40] read_blk_misalign: 0
D/[40] write_blk_misalign: 0
D/[40] read_blk_partial: 0
D/[40] write_blk_partial: 0
D/[40] wp_grp_size: 32768
D/[40] Card Capacity: 15758000128 Bytes
I/[40] SDHC Running in HS200 mode
I/[130] Done initialization of the card
D/[130] erase_grpsize: 31
D/[130] erase_grpmult: 31
D/[130] wp_grpsize: 31
D/[130] wp_grpen: 1
D/[130] perm_wp: 0
D/[130] temp_wp: 0
I/[130] mbr partition table dump:
I/[130] 	0: status 0x0, type 0xee, start 0x1, len 0xffffffff
I/[130] 	1: status 0x0, type 0x0, start 0x0, len 0x0
I/[130] 	2: status 0x0, type 0x0, start 0x0, len 0x0
I/[130] 	3: status 0x0, type 0x0, start 0x0, len 0x0
I/[130] found GPT
D/[130]  Initializing MMC host data structure and clock!
E/[140] Error: Command timeout error
E/[140] Failure getting OCR response from MMC Card
E/[140] MMC card failed to respond, try for SD card
E/[140] Error: Command timeout error
E/[140] The response for CMD8 does not match the supplied value
E/[140] Failed to initialize SD card
E/[140] Failed detecting MMC/SDC @ slot2
E/[140] mmc2 init failed!D/[140] calling apps_init()
E/[140] scm call to check secure boot fuses failed
E/[140] Neither 'config' nor 'frp' partition found
D/[140] Display Init: Start
I/[140] mdp_dump_config: pipe_type=1 dual_pipe=0
E/[180] ERROR: splash Partition invalid
D/[210] Display Init: Done
D/[220] serial number: 211588b6
E/[240] scm call to check secure boot fuses failed
D/[250] ptn[0]:Name[modem] Size[131072] Type[0] First[1024] Last[132095]
D/[270] ptn[1]:Name[sbl1] Size[2048] Type[0] First[132096] Last[134143]
D/[280] ptn[2]:Name[rpm] Size[1024] Type[0] First[134144] Last[135167]
D/[300] ptn[3]:Name[tz] Size[1024] Type[0] First[135168] Last[136191]
D/[310] ptn[4]:Name[sdi] Size[1024] Type[0] First[136192] Last[137215]
D/[330] ptn[5]:Name[aboot] Size[1024] Type[0] First[137216] Last[138239]
D/[340] ptn[6]:Name[pad] Size[4096] Type[0] First[138240] Last[142335]
D/[360] ptn[7]:Name[sbl1b] Size[2048] Type[0] First[142336] Last[144383]
D/[370] ptn[8]:Name[tzb] Size[1024] Type[0] First[144384] Last[145407]
D/[390] ptn[9]:Name[rpmb] Size[1024] Type[0] First[145408] Last[146431]
D/[400] ptn[10]:Name[abootb] Size[1024] Type[0] First[146432] Last[147455]
D/[420] ptn[11]:Name[modemst1] Size[6144] Type[0] First[147456] Last[153599]
D/[430] ptn[12]:Name[modemst2] Size[6144] Type[0] First[153600] Last[159743]
D/[450] ptn[13]:Name[metadata] Size[1024] Type[0] First[159744] Last[160767]
D/[460] ptn[14]:Name[misc] Size[32768] Type[0] First[160768] Last[193535]
D/[480] ptn[15]:Name[persist] Size[32768] Type[0] First[193536] Last[226303]
D/[490] ptn[16]:Name[imgdata] Size[6144] Type[0] First[226304] Last[232447]
D/[510] ptn[17]:Name[laf] Size[45056] Type[0] First[232448] Last[277503]
D/[520] ptn[18]:Name[boot] Size[45056] Type[0] First[277504] Last[322559]
D/[540] ptn[19]:Name[recovery] Size[45056] Type[0] First[322560] Last[367615]
D/[550] ptn[20]:Name[fsg] Size[6144] Type[0] First[367616] Last[373759]
D/[570] ptn[21]:Name[fsc] Size[1024] Type[0] First[373760] Last[374783]
D/[580] ptn[22]:Name[ssd] Size[1024] Type[0] First[374784] Last[375807]
D/[600] ptn[23]:Name[DDR] Size[1024] Type[0] First[375808] Last[376831]
D/[620] ptn[24]:Name[system] Size[2097152] Type[0] First[376832] Last[2473983]
D/[630] ptn[25]:Name[crypto] Size[61440] Type[0] First[2473984] Last[2535423]
D/[650] ptn[26]:Name[cache] Size[1433600] Type[0] First[2535424] Last[3969023]
D/[660] ptn[27]:Name[userdata] Size[26808276] Type[0] First[3969024] Last[30777299]
D/[680] ptn[28]:Name[grow] Size[11] Type[0] First[30777300] Last[30777310]
I/[690] fastboot_init()
I/[710] Loading keystore failed status 5 E/[710] ERROR: scm_protect_keystore Failed
D/[720] serial number: 211588b6
I/[840] USB init ept @ 0xf9a5000
A/[870] udc_start()
I/[1040] -- reset --
I/[1050] -- portchange --
I/[1120] -- reset --
I/[1130] -- portchange --
I/[1210] fastboot: processing commands
```