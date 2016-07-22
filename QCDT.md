# DeviceTree
## V1
```
qcom,msm-id = <x y z>;
```
## V2
```
qcom,msm-id = <x z>;
qcom,board-id = <y y'>;
```
## V3
```
qcom,msm-id = <x z>;
qcom,board-id = <y y'>;
qcom,pmic-id = <pmic1 pmic2 pmic3 pmic4>;
```

## x = Platform ID
* Bits 0-15 = Unique MSM chipset ID
* Bits 16-23 = Optional foundry ID. If the boot loader does not find a device tree that
exactly matches the foundry-id with the hardware, it chooses the device tree with
foundry-id = 0.
* Bits 24-31 = Reserved