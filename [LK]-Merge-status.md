# common/LA.BF64
LK is based on the CAF LA.BF64.1.2.2-06440-8x94.0/LA.BF64.1.2.2_rb4.45 branch and aims to support all devices.
Changes from the release tags of all supported devices are pulled in.

msm7627a: M76XXUSNSKTLYA4145

msm8226: LA.BF.1.1.3_rb1.13

msm8610: LA.BF.1.1.3_rb1.13

msm8660: M8260AAABQNLZA313065

msm8960: LA.AF.1.1-02810-8064.0

msm8974: LA.BF.1.1.1-04310-8x74.0


## Notes
I didn't pick the following commits because it has too many conflicts:
```
0ce96e9 target: msm8226: update dsi pll lock sequence
abe9ad4 target: msm8226: update dsi pll enable sequence
```

# qcom/LA.BR

base: LA.BR.1.3.4-07410-8976.0/LA.BR.1.3.4_rb1.16

supports: 8909, 8916/8939, 8956/8976 and 8952