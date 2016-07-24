It set the direction (IN or OUT) of each GPIO pin.<br>
`gpioPinMode(uint16_t mode);`<br>
or<br>
`gpioPinMode(uint8_t pin, bool mode);`<br>
This command can be used in two ways, the first one (top) can setup the direction of each gpio pin (as IN or OUT) by using a 16bit data where each bit is a gpio pin, 0:out, 1:input.<br>
You can use as parameter OUTPUT that will set all pin as out, or INPUT to set all pin as input<br>
The bottom method has 2 parameters, first one select the gpio pin and second parameter set as INPUT or OUTPUT.<br>
In brief:<br>
`mcp.gpioPinMode(INPUT);//all gpio as input` <br>
`mcp.gpioPinMode(OUTPUT);//all gpio as output` <br>
`mcp.gpioPinMode(0b0000000011111111);//abank A as input, bank B as output` <br>
`mcp.gpioPinMode(1,INPUT);//gpio pin 1 as input` <br>
`mcp.gpioPinMode(2,OUTPUT);//gpio pin 2 as output` <br>