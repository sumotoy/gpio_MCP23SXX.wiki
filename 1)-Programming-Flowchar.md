**1**) First, you need to include library and SPI:<br>
```
#include <SPI.h>
#include <gpio_MCP23SXX.h>   // import library
```

**2**) Then you need instance (or instances)<br>
```
gpio_MCP23SXX mcp(MCP23S17,10,0x20);
```
**3**) Now you need some code in setup to initialize library...<br>
```
void setup(){
  mcp.begin();
}
```
You need to configure the chip before use it, as default begin init the chip as high impedance input, let say we need as output.<br>
```
void setup(){
  mcp.begin();
  mcp.gpioPinMode(OUTPUT);
  // we can also set all out high or low
  //mcp.gpioPort(HIGH);
}
```
**4**) Now we can use as we like. there's many commands to play with, for example we can use the classic digitaWrite in gpio form (in loop).

```
void loop(){
  mcp.gpioDigitalWrite(1,HIGH);
  delay(500);
  mcp.gpioDigitalWrite(1,LOW);
  delay(500);
}
```

to be continued....