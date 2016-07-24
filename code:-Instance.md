Depend of CPU the instance can have this form:

On AVR,ESP8266:<br>
<code>gpio_MCP23SXX(chip,csPin,haenAdrs);</code><br>
where:<br>
 - chip: MCP23S08,MCP23S09,MCP23S17,MCP23S18
 - csPin: A pin used for enable SPI communications
 - haenAdrs: HAEN address, MCP23S08 has a range of 0x20->0x23), MCP23S09,MCP23S18 (0x20 or ignore it), MCP23S17 (0x20->0x27)<br>

If you don't need HAEN, ignore the haenAdrs (will be set internally at 0x20) and put all chip adrs to GND<br>

To use HAEN you should use chip with HAEN (MCP23S08,MCP23S17) like this:<br>
```
gpio_MCP23SXX mcp1(MCP23S17,10,0x20);
gpio_MCP23SXX mcp2(MCP23S17,10,0x21);
gpio_MCP23SXX mcp3(MCP23S08,10,0x22);
```
As you notice, the CS pin is common so all 3 gpio sharing the same 3/4 SPI pin!<br>
Of course you still need a begin for each chip (see code: begin) but the library has an internal instance counter so in setup it will initialize SPI just once the first time only.<br>
DO NOT mix chip with HAEN and chip with not and use the same CS! It will not work, both chip will react weird.<br>

Some CPU have more pin options like Teensy 3.2 or the new Teensy K66 based (than can use also different SPI bus)<br>
<code>gpio_MCP23SXX(chip,csPin,haenAdrs,mosi_pin,sclk_pin,miso_pin);</code>
