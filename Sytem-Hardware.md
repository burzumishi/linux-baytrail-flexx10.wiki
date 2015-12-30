## System Hardware 

http://nextbookusa.com/productdetail.php?product_id=26


## Hardware Summary

```
- CPU: Intel Atom Bay Trail Z3735F 
- Video card: Intel HD Graphics (Atom Processor Z36xxx/Z37xxx Series Graphics & Display) 
- Screen: 10.1" - I2C HID v1.00 Device [FTSC1000:00 2808:1015] on i2c-FTSC1000:00
- Wireless card: Realtek RTL8723BS Wireless LAN 80211n SDIO Network Adapter
- Disks: mmcblk0: mmc0:0001 NCard  28.9 GiB 
- RAM: LPDDR3 1333 2GB (on-board) 
- Bluetooth: Realtek RTL8723BS_BT
```

### System Information

```
	Manufacturer: YIFANG
	Product Name: NXW101QC232
	Version: Type1 - TBD by OEM
	Serial Number: YF101515433
	UUID: 12345678-1234-5678-90AB-CDDEEFAABBCC
	Wake-up Type: Power Switch
	SKU Number: Type1 - SKU0
	Family: M1015BFP T11220300
```

### Base Board Information

```
	Manufacturer: YIFANG
	Product Name: EBM1015BFP
	Version: 1.2
	Serial Number: Type2 - Board Serial Number
	Asset Tag: Type2 - Board Asset Tag
	Features:
		Board is a hosting board
		Board is replaceable
	Location In Chassis: Type2 - Board Chassis Location
	Chassis Handle: 0x0003
	Type: Motherboard
	Contained Object Handles: 0
```

### lshw -short -quiet

```
H/W path                 Device     Class      Description
==========================================================
                                    system     Computer
/0                                  bus        Motherboard
/0/0                                memory     1943MiB System memory
/0/1                                processor  Intel(R) Atom(TM) CPU  Z3735F @ 1
/0/100                              bridge     Atom Processor Z36xxx/Z37xxx Seri
/0/100/2                            display    Atom Processor Z36xxx/Z37xxx Seri
/0/100/14                           bus        Atom Processor Z36xxx/Z37xxx Seri
/0/100/14/0              usb2       bus        xHCI Host Controller
/0/100/14/1              usb1       bus        xHCI Host Controller
/0/100/14/1/2                       bus        USB2.0 Hub
/0/100/14/1/2/1                     input      USB KEYBOARD
/0/100/1a                           generic    Atom Processor Z36xxx/Z37xxx Seri
/0/100/1f                           bridge     Atom Processor Z36xxx/Z37xxx Seri
/1                       wlan0      network    Wireless interface
```

### lspci

```
00:00.0 Host bridge: Intel Corporation Atom Processor Z36xxx/Z37xxx Series SoC Transaction Register (rev 0f)
00:02.0 VGA compatible controller: Intel Corporation Atom Processor Z36xxx/Z37xxx Series Graphics & Display (rev 0f)
00:14.0 USB controller: Intel Corporation Atom Processor Z36xxx/Z37xxx Series USB xHCI (rev 0f)
00:1a.0 Encryption controller: Intel Corporation Atom Processor Z36xxx/Z37xxx Series Trusted Execution Engine (rev 0f)
00:1f.0 ISA bridge: Intel Corporation Atom Processor Z36xxx/Z37xxx Series Power Control Unit (rev 0f)

```

### lsusb

```
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 013: ID 0930:6545 Toshiba Corp. Kingston DataTraveler 102/2.0 / HEMA Flash Drive 2 GB / PNY Attache 4GB Stick
Bus 001 Device 012: ID 258a:6a88
Bus 001 Device 011: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```