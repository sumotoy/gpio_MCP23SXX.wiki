This command is similar to digitalWrite but uses the internal register that keep track of each output, invert the correspondant bit and send data to gpio chip.<br>
It uses a 16bit data where each bit it's a gpio pin, 1:invert port state, 0:leave as it was.<br>
`gpioPortInvert(uint16_t data);`