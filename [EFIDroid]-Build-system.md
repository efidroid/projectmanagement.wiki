## Directory structure
* **build/** Build system
* **device/[VENDOR]/[CODENAME]/** Device config
* **lk/[VENDOR]/[CODENAME]/** Device specific LK
* **lk/common/master/** generic LK (default and recommended)
* **out/** auto generated build directory
* **prebuilts/** toolchains
* **projects/** projects that can be compiled for both host and target and usually are used for userspace applications
* **uefi/edk2/** UEFI main code (Tianocore EDKII)
* **uefi/edk2packages/** additional EDKII packages
* **uefi/lkmodules/** additional LK modules