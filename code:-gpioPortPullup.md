This command works only with ports configured as INPUT, it will pullUp the input. It uses just a parameter, a 16bit data where each bit is a single gpio pin, 1:pullup, 0:nothing.<br>
Pullup works in INPUT and OUTPUT<br><br>
`gpioPortPullup(uint16_t data);`<br><br>
**parameters**:<br>
 - data: a 16 bit (only 8 bit used for 8 bit gpio) where each bit is associated to pin. 1:pullup, 0:none. You can use HIGH for pullup everithing or LOW to completely turn off pullup.<br><br>
**NOTE:**<br>
PullUp enable an internal gpio resistor, this drain around 100uA at 3v3 and between 150..300 at 5V (temp related) for each pin.