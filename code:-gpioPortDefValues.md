This command has a sense used with INPUTS and gpio interrupt. The MCP series can trigger an interrupt by valuating the current value of the pin and the default value stored by gpioPortDefValues, this is really useful but you need to set the default values before arm interrupts.<br>
Since this command works only for input, only inputs will be updated.<br><br>
`gpioPortDefValues(uint16_t data);`<br><br>
**parameters:**<br>
 - data: a 16bit value (only first 8bit used for MCP 8 ports) where each bit is associated to a pin. You can also use HIGH to set to 1 all pins or LOW to set 0 to all pins.
