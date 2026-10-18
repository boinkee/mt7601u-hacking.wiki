| Host | Device | Label | Desc. | Verified on Host | Verified on FW |
| ------ | ------ | --------- | ------------ | - | - |
| 0x0000 | ? | ASIC_VERSION | 76010001 | ✅️ | ✅️ |
| 0x0020 | 0x400020 | CMB_CTRL | Bit 22 XTAL_RDY Bit 23 PLL_LD | ✅️ | ✅️ |
| 0x0730 | ? | COM_REG Start | Start of the registers | ✅️ | ❌️ |
| 0x0734 | ? | COM_REG1 | Test register | ✅️ | ❌️ |
| 0x073c | ? | COM_REG End | End of the registers | ✅️ | ❌️ |

Note: Not verified does not mean it is wrong.