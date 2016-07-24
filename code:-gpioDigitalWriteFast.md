Since the library has a internal register that keep track of each port you can use this command to change this register, the difference is that it will not sent to the chip until you perform a gpioPortUpdate() command.<br>
This is useful when you want to set several port and send all together in a single time, this command is really fast since it desn't use SPI.<br>
`gpioDigitalWriteFast(uint8_t pin, bool state);`<br>
It's equivalent to gpioDigitalWrite but update the internal library register.<br>
NOTE:<br>
It needs a gpioPortUpdate() to update the gpio chip.