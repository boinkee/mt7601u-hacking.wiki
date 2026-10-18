1. Power on
* Usb power comes on
* Chip resets itself
* PLL locks
* XTAL (Crystal) starts
* XTAL_RDY and PLL_LD sets
2. Usb start
* Usb chip starts
* Host enumeration
* Usb chip is ready
3. eFuse 
* host writes adress + KICK bit to MT_EFUSE_CTRL (0x0024)
* Chip reads eFuse then MT_EFUSE_DATA (0x0028 - 0x0034)
4. DMA firmware prep
* USB_DMA_CFG  => tx rx enable
* FCE_PSE_CTRL => disable then enable
* vendor_reset => brequest=0x01 wvalue=0x12
* 0x0230       => 0x84210
* 0x0408       => 0x400230
* 0x040C       => 1
* 0x04C8       => 0x44
* 0x04DC       => 3
5. fw upload
* soon adding