This command set a value in a pin or multiple pin of the GPIO.<br>
`gpioPort(uint16_t value);`<br>
`gpioPort(uint8_t bankA, uint8_t bankB);`<br>
This command can be used in 2 ways, top one uses a 16bit value where each bit it's a port and set the corrispondent port HIGH or LOW.<br>
Bottom one it's almost the same but uses 2 different bytes (one of each bank, usable ONLY with 16bit GPIO's, with 8bit GPIO only bankA is used, the other is ignored).<br>