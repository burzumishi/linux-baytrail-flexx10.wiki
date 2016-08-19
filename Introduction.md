The following information and procedures are mostly extracted from similar Baytrail devices model and adappted to the Flexx. The T100TA has an hardware similar to that one of the Flexx10, informations and procedures regarding these two models can be usefully shared.

Before installing Linux, Secure Boot needs to be disabled. Also, if dual-booting with Windows 8 it is recommended to disable its fast boot feature.

Although the Debian installer includes all the needed modules and core changes to install and boot on this machine, it is advisable to install Debian (testing) and keep it up to date due to a lot of components still unsupported. If you really want to install Debian (stable) at least you can use the backport repository to install the latest kernels and firmwares when available.

In order to install Debian using the internet (e.g. with a netinst image) the wifi has to be enabled. See the steps described in the WiFi section, prepare the needed firmware (see also the d-i manual Loading Missing Firmware) and reproduce the steps using a shell during the installation procedure.

The **Flexx 10.1** is a mixed mode **EFI** system (i.e. a 64-bit CPU combined with a 32-bit EFI) without any legacy BIOS mode. By default, the Debian i386 installer images should boot on this machine via UEFI and let you install a complete 32-bit (i386) system. If you use the multi-arch amd64/i386 netinst or DVD image, you will also be able to install in 64-bit mode. You might expect slightly better performance that way, but the limited memory on the machine (2 GiB) maybe will become more of an issue. 

**Multi-arch DVD images must be modified before booting.**