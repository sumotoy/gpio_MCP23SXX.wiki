In this example we will use a MCP23S17/18 with 16 push buttons.<br>
The example show how to deal with registers to set-up the GPIO chip in different mode than default.<br>
It may look complicated but believe me is not, just have to accomodate yourself to the way these chip works!<br>
In brief:<br><br>
In setup:<br>
**1**. setup the GPIO<br>
**2**. set pin as input<br>
**3**. pullup inputs<br>
**4**. invert polarity of pins<br>
**5**. enable interrupts<br>
**6**. clear interrupts<br>
**7**. Enable a CPU interrupt<br><br>
Now the chip is configured, we need to deal in loop for interrupts.<br>
It use a CPU interrupt to trig the key decode, all code massively commented!<br><br>
**8**. when a gpio port goes low it trigger an INT and CPU capture it so...<br>
**9**. gpioInterruptOccourred() return that an interrupt occourred<br>
**10**. gpioReadInterrupts() read witch pin cause interrupt and clear interrupts.<br>
**11**. rearm int.<br><br>
Complicated? Not really, it's pretty straightforward.<br>

```
/*
Copyright: s.u.m.o.t.o.y 2016.
*/
#include <SPI.h>
#include <gpio_MCP23SXX.h>   // import library

#define GPIO_ADRS          0x20//SPI
#define GPIO_CS            10
#define GPIO_INTPIN        2

volatile boolean keyPressed     = false;

gpio_MCP23SXX mcp1(MCP23S17,GPIO_CS, GPIO_ADRS);
//gpio_MCP23SXX mcp2(MCP23S08,GPIO_CS, GPIO_ADRS+1);


void setup() {
  pinMode(GPIO_INTPIN, INPUT_PULLUP);
  Serial.begin(38400);
  long unsigned debug_start = millis ();
  while (!Serial && ((millis () - debug_start) <= 5000));
  mcp1.begin();//it will initialize SPI as well
  //mcp2.begin(false);
  //Change a bit how the gpio has been configured by default
  /*In brief, we mirror the INT pin, enable Sequence Operation, use HAEN and use Open Drain out for the INT pin*/
  if (!mcp1.gpioSetup(_MIRROR | _SEQOP | _HAEN | _ODR)) {
	  Serial.println("caution, some feature requested not available for this chip!");
  }
  else {
	  Serial.println("All features available");
  }
  //Now we configure the GPIO to work as INPUT and send interrupts
  mcp1.gpioPinMode(INPUT);         //all input
  mcp1.gpioPortPullup(0xFFFF);     //pull-up every port (A&B)
  mcp1.gpioPortInvert(0xFFFF);     //invert polarity on every port (A&B)
  mcp1.gpioPortInterrupts(0xFFFF); //enable interrups on every port (A&B)
  mcp1.gpioReadInterrupts();       //read interrupt capture port A&B (it clear interrupts)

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
  if (mcp1.gpioInterruptOccourred()) {//positive? Something was pressed!
    uint16_t keyValue = mcp1.gpioReadInterrupts();//read data and clear interrupts
    for (uint8_t i = 0; i < 16; i++) {//now detect wich pin was low by looping bits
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
    if (key >= 0)  Serial.println(key);
  }
}

static void keypress() {
  keyPressed = true;
}
```