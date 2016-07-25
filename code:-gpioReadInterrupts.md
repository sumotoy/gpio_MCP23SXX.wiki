Consider use **gpioInterruptOccourred()**, the one without parameters, has better functionalities!<br><br>
This command reads interrups and clear them (NOTE 1). The main difference between this and gpioInterruptOccourred(bank) is that this one clears the int as well, you can use gpioInterruptOccourred() that reads interrupts and clear them. It exists in 2 incarnations:<br><br>
`uint8_t gpioReadInterrupts(uint8_t bank);`<br>
`uint16_t gpioReadInterrupts(void);`<br><br>
**parameters:**<br>
 - bank: 0 or 1 (on 8pin gpio only bank 0 is used).
 - second one has no parameters, 8 pin gpio returns data in the first 8 bit.<br>

***

**NOTE 1:**<br>
MCP23S09 and MCP23S18 have a special setting parameter called _INTCC, I currently enable it to mimic the other MCP. When set to 1, this command reads and clear interrupts, set to 0 only a read to GPIO register can clear it.