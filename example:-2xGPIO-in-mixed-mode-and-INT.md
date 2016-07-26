In this example there's 2 GPIO chip, an MCP23S17 and a MCP23S08 both sharing the same SPI and CS pin (working with HAEN), the MCP23S08 is configured as output device, the MCP23S17 has Bank A configured as INPUT with internal INT management and Bank B as OUT. This is an example of complex configuration but easy to setup with this library!<br>
The CPU listen to INT pin of the MCP23S17 for a pushed button, then code will provide witch pin has triggered and will pullup/down the second GPIO (that can be connected to leds for visual feedback), the bank B of MCP23S17 is totally indipendent and can be used for other events.<br>
**Wiring:**<br>
MCP23S17 uses bank A for inputs, his pin are internallu pulled up so it will trigger if any pin goes GND.<br>
Connect MCP23S17 INT (1 or 2, are mirrored) to a pin of the CPU where you can use an Interrupt (I've used 2).<br>
Bank B of MCP23S17 can be connected to leds since it's in output mode.<br>
As pin addressing of the MCP23S17 you connect all to GND (0x20)<br>
The MCP23S08 is configured as output device, you can connect 8 leds and as addressing I've used 0x21.<br>
The fun part is the SPI, you should parallel MOSI,MISO, SCLK and CS between MCP23S08 and MCP23S17 and connect to CPU!<br>
Note: If you are using leds, connect always a resistor (240 or 470 ohm) for each one to limit current!<br>
Both chip can work at 3v3 or 5v, so if you using Teensy,ESP or any 3v3 CPU use 3v3, for arduino UNO use 5V<br>
This is just an example, useful to understand what's going on under these chip so, Have fun!<br>

```
#include <SPI.h>
#include <gpio_MCP23SXX.h>   // import library

#define GPIO_ADRS1         0x20
#define GPIO_ADRS2         0x21
#define GPIO_CS            10
#define GPIO_INTPIN        2

volatile boolean keyPressed     = false;

gpio_MCP23SXX mcp1(MCP23S17,GPIO_CS, GPIO_ADRS1);
gpio_MCP23SXX mcp2(MCP23S08,GPIO_CS, GPIO_ADRS2);//see? same CS pin! We use HAEN!


void setup() {
  pinMode(GPIO_INTPIN, INPUT_PULLUP);
  Serial.begin(38400);
  long unsigned debug_start = millis ();
  while (!Serial && ((millis () - debug_start) <= 5000));
  mcp1.begin();//it will initialize SPI as well
  mcp2.begin();//thanks instance counter this one will NOT init SPI
  //Change a bit how the gpio has been configured by default
  /*In brief, we mirror the INT pin, enable Sequence Operation, use HAEN and use Open Drain out for the INT pin*/
  if (!mcp1.gpioSetup(_MIRROR | _SEQOP | _HAEN | _ODR)) {
	  Serial.println("caution, some feature requested not available for this chip!");
  }
  else {
	  Serial.println("All features available for MCP1");
  }

  mcp2.gpioPinMode(OUTPUT);//MCP23s08 as OUT
  mcp2.gpioPort(0xFF);//pullup outs
  //Now we configure the GPIO1 to work as mixed IN/OUT mode and set internal INT
  mcp1.gpioPinMode(0b0000000011111111);//bank B as OUT, bank A as IN
  mcp1.gpioPort(0b1010101100000000);//just for fun, we pullup some pin of the bank B
  mcp1.gpioPortPullup(0b0000000011111111);     //enable pullup internal resistor for bank A
  mcp1.gpioPortInvert(0b0000000011111111);     //invert the polarity of the bank A
  mcp1.gpioPortInterrupts(0b0000000011111111); //enable internal INT on the entire bank A
  mcp1.gpioReadInterrupts();       //read interrupt capture port A&B (it clear interrupts), bank B is automatically ignored

  int intNumber = mcp1.getInterruptNumber(GPIO_INTPIN);//get CPU int number correspond to pin
  if (intNumber < 255) {//pin choosed is legal, proceed
    attachInterrupt(intNumber, keypress, FALLING);//attack interrupt
	mcp1.usingInterrupt(intNumber);//inform SPI that we are using an INT (optional but better use)
	Serial.println("INT enabled!");
  } else {
    Serial.println("sorry, pin has no INT capabilities!");
  }

}

int onKeypress() {
  delay(10);//debounce
  int result = -1;//we use negative as default = nothing pressed
  uint16_t keyValue = mcp1.gpioInterruptOccourred();//read data and clear interrupts
  if (keyValue) {//positive? Something was pressed!
    for (uint8_t i = 0; i < mcp1.ports(); i++) {//now detect wich pin was low by looping bits
      if (keyValue & (1 << i)) {//a little trick to get the 1 inside word
        result = i;//return the position of the bit inside word
        break;//this will exit loop
		//if you want you can continue and find the other pushed button
		//by removing break and add your own method to collect pushed keys
      }
    }
  }
  keyPressed = false;//time to reset keypress
  return result;
}

void loop() {
  if (keyPressed) {
    int key = onKeypress();
	if (key >= 0) {
		Serial.println(key);
		mcp2.gpioDigitalInvert(key);//whena button on first GPIO is pressed it will pullUp/down GPIO2
	}
  }
}

static void keypress() {
  keyPressed = true;
}
```