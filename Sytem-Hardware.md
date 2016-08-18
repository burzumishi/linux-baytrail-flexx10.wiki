Sleek and powerful, the Nextbook Flexx 10 Tablet is the all in one compact electronic powerhouse you’ve been looking for. The Nextbook Flexx 10 features a 10.1-inch High-resolution IPS screen (1280x800) resolution and a 16:10 aspect ratio for vivid picture quality to play, read, watch, stream or work. Weighing less than 3 pounds, the Nextbook Flexx 10 is a compact and sleek tablet that you can take with you just about anywhere.

The Nextbook Flexx 10 comes with 32GB of internal memory that can be expanded to 64GB with the microSD card slot, and an Intel® BayTrail-T CR quad-core processor to power your applications. With WiFi and Bluetooth support built-in, the Nextbook Flexx 10 can connect with everything you need at home and on-the-go.

The Nextbook Flexx 10 also features connectivity through its USB and microHDMI inputs. Video chat or capture your favorite moments with the 2.0MP front webcam and 2.0MP back camera and integrated microphone. With a 3-axis G-sensor and a USB Keyboard, it allows you to immerse yourself into various games without constraints or boundaries.

Read more at: http://nextbookusa.com/productdetail.php?product_id=26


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
	UUID: 12345678-1234-5678-90AB-CDDEEFAABBCC
	Wake-up Type: Power Switch
	SKU Number: Type1 - SKU0
	Family: M1015BFP T11220300

product: NXW101QC232 (Type1 - SKU0)
vendor: YIFANG
version: Type1 - TBD by OEM
width: 64 bits
capabilities:
	SMBIOS version 2.8,
	DMI version 2.8,
	32-bit processes
configuration:
	boot: normal
	chassis: notebook
	family: M1015BFP T11220300
	sku: Type1 - SKU0
	uuid: 78563412-3412-7856-90AB-CDDEEFAABBCC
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

### xinput

```
⎡ Virtual core pointer                    	id=2	[master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer              	id=4	[slave  pointer  (2)]
⎜   ↳ FTSC1000:00 2808:1015                   	id=9	[slave  pointer  (2)]
⎜   ↳ SINO WEALTH USB KEYBOARD                	id=8	[slave  pointer  (2)]
⎣ Virtual core keyboard                   	id=3	[master keyboard (2)]
    ↳ Virtual core XTEST keyboard             	id=5	[slave  keyboard (3)]
    ↳ Video Bus                               	id=6	[slave  keyboard (3)]
    ↳ gpio-keys                               	id=10	[slave  keyboard (3)]
    ↳ gpio-keys                               	id=11	[slave  keyboard (3)]
    ↳ SINO WEALTH USB KEYBOARD                	id=7	[slave  keyboard (3)]
    ↳ SINO WEALTH USB KEYBOARD                	id=12	[slave  keyboard (3)]
```

### xrandr

```
Screen 0: minimum 8 x 8, current 1280 x 800, maximum 32767 x 32767
DSI1 connected primary 1280x800+0+0 right (normal left inverted right x axis y axis) 135mm x 216mm
   800x1280      59.99*+
   800x600       60.32    56.25  
   640x480       59.94  
   400x640       60.00  
DP1 disconnected (normal left inverted right x axis y axis)
DP2 disconnected (normal left inverted right x axis y axis)
HDMI1 disconnected (normal left inverted right x axis y axis)
HDMI2 disconnected (normal left inverted right x axis y axis)
VIRTUAL1 disconnected (normal left inverted right x axis y axis)
```