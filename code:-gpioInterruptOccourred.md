This command return the pins where an interrupt occourred. It can be used in 2 ways, one can check each bank separately, the other one (without parameters) returns both banks in the same time _but it also clear interrupts!_<br>
This command have sense when used for INPUT pin and inteerupts and defvals where enabled.<br><br>
`uint8_t gpioInterruptOccourred(uint8_t bank);//read witch pin trigger INT, but NOT clear them`<br>
`uint16_t gpioInterruptOccourred(void);//read witch pin trigger INT, and clear them!`<br><br>
**parameters:**<br>
- bank: 0 or 1 (8 pin gpio uses only bank 0), it doesn't clear INT
- second one has no parameter, it clears INT if detected.
