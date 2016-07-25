This command return the pins where an interrupt occourred. It can be used in 2 ways, one can check each bank separately, the other one returns both banks in the same time.<br>
This command have sense when used for INPUT pin and inteerupts and defvals where enabled.<br><br>
`uint8_t gpioInterruptOccourred(uint8_t bank);`<br>
`uint16_t gpioInterruptOccourred(void);`<br><br>
**parameters:**<br>
- bank: 0 or 1 (8 pin gpio uses only bank 0)
- second one has no parameter
