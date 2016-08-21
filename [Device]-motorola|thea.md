# stock bootloader weirdness
* fastboot boot ignores the boot.img's dt.img
* fastboot boot randomly fails to boot Linux
* aboot edits the cmdline using regex, i.e. the console parameter is set to null

# chosen nodes
```
chosen {
	mmi,reserve = <0x0 0x0 0x3 0x8 0x4894 0x4d534d38 0x39323600 0x3 0x4 0x4888 0x4f 0x3 0x4 0x4877 0xaa975c09 0x3 0x4 0x4867 0x15000000 0x3 0x4 0x485b 0x8300 0x3 0x4 0x484c 0x4821 0x3 0x4 0x4839 0x4000 0x3 0x4 0x4828 0x20dd800 0x3 0x4 0x4815 0x2000000>;
	mmi,battid = "XXXXXXXX";
	mmi,display_auto_detect = <0x0>;
	mmi,panel_ver = <0x0 0x184c2>;
	mmi,panel_name = "mipi_mot_video_inx_hd_500";
	mmi,msm_hw = "MSM8926";
	mmi,prod_id = <0x4f>;
	linux,serialhigh = <0xaa975c09>;
	linux,seriallow = <0x15000000>;
	linux,hwrev = <0x8300>;
	mmi,mbmversion = <0x4821>;
	mmi,powerup_reason = <0x4000>;
	linux,initrd-end = <0x20dd800>;
	linux,initrd-start = <0x2000000>;
	bootargs = "androidboot.bootdevice=msm_sdcc.1 androidboot.hardware=qcom vmalloc=400M utags.blkdev=/dev/block/platform/msm_sdcc.1/by-name/utags androidboot.emmc=true androidboot.serialno=XXXXXXXXXX androidboot.baseband=msm androidboot.mode=normal androidboot.device=thea androidboot.hwrev=0x8300 androidboot.radio=0x3 androidboot.powerup_reason=0x00004000 bootreason=reboot androidboot.write_protect=0 restart.download_mode=0 androidboot.fsg-id= androidboot.secure_hardware=1 androidboot.cid=0x7 androidboot.bootloader=0x4821 androidboot.carrier=retgb mdss_mdp.panel=1:dsi:0:qcom,mdss_dsi_mot_inx_720p_video_v0";

	mmi,bl_sigs {
		mmi,reserve = <0x0 0x0 0x0 0x0 0x0>;
		4 = "aboot.git=MBM-NG-V48.21-0-gd8d8d9e";
		3 = "tz.git=MBM-NG-V48.21-0-g31cba28";
		2 = "rpm.git=MBM-NG-V48.21-0-gbe53f43";
		1 = "sbl1.git=MBM-NG-V48.21-0-gbffe41a";
		0 = "sdi.git=MBM-NG-V48.21-0-gdc5aeaf";
	};
};
```

# RAM ptable
```
ID	Address                              	  Size	Attr	Cat	Domain	Type	Parts
0:	0x0000000000000000-0x0000000020000000	 512MB	rw	sdram	default	sys	8
1:	0x0000000020000000-0x0000000040000000	 512MB	rw	sdram	default	sys	8
2:	0x00000000fc100000-0x00000000fc120000	 128kB	rw	iram	default	sys	0
3:	0x00000000fe800000-0x00000000fe806000	  32kB	rw	imem	default	sys	0
4:	0x000000000fe00000-0x000000000ff00000	   1MB	rw	sdram	default	boot1	0
```