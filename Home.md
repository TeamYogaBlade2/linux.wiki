## Current status

| str | state |
| --- | ----- |
|  Y  | Works |
|  N  | Not Working |
|  P  | Partial |
| N/A | Unknown, not checked. You can check it and report via issue(s) |

### Porting progress

config: `arch/arm/configs/lenovo-blade_defconfig`

| feature   | state | info |
| --------- | ----- | ---- |
| CPU       |   P   | Minimal support |
| Timer     |   Y   | Mainline |
| IRQ       |   Y   | Mainline |
| GIC       |   Y   | Mainline |
| Watchdog  |   Y   | Mainline |
| UART      |   Y   | Mainline |
| Storage   |   N   | The same driver will probably be used for the eMMC and SD card. rawnand may be supported (`drivers/mtd/nand/raw/Kconfig#L340`) |
| USB       |   N   | Based on MUSB |
| Display   |   P   | Simple-framebuffer |
| GPU       |   N   | Worst PowerVR SGX5 |
| Pinctrl   |   N   | Mainline support for MT65xx is available? (`Documentation/devicetree/bindings/pinctrl/mediatek%2Cmt65xx-pinctrl.yaml`) |
| I²C       |   N   | Mainline support for MT65xx is available? (`drivers/i2c/busses/i2c-mt65xx.c`) |
| Audio     |   N   | |
| Video     |   N   | The video accelerator is independent of GPU |
| Thermal   |   N   | |
| Wi-Fi     |   N   | |
| Bluetooth |   N   | |
| Modem     |   N   | akku can't test it |
| GPS       |   N   | |
| Camera    |   N   | |
| Suspend   |   N   | |
| Clock     |   P   | using fixed-clock |
| SPI       |   N   | Mainline support for MT65xx is available? (`drivers/spi/spi-mt65xx.c`) |
| DMA       |   N   | |

### Boards

#### b8000-f

Device Tree : `arch/arm/boot/dts/mediatek/mt6589-lenovo-blade-b8000-f.dts`

`P`

#### b8000-h

`N/A`

#### b6000-f

`N/A`

#### b6000-h

`N/A`