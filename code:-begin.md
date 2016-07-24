The begin command must be used once for every instance inside setup() and it has just one option:<br>
<code>begin(avoidInit);</code>
The avoidInit command shoud be used if you have multiple instances, HAEN or not.<br>
```
void setup(){
  mcp1.begin();
  mcp2.begin(true);
  mcp3.begin(true);
}
```
Inside library there's an automatic instance counter that do this but it's a better practice do this manually as well. The avoidInit parameter does not initialize SPI so in the case above the SPI is inited by the first begin only.<br>
Since library can be used with CPU that have optional SPI pin or SPI busses, the begin command return 0xFF if everithing goes right or a value < than 0xFF (that will help to understand what goes wrong).<br>
By default the library initialize chip as high impedance input so after begin you must immediately use gpioSetup command (to change internal functionalities) or gpioPinMode for configure as output or mixed.