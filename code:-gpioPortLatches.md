todo.
**NOTE:**<br>
Using digitalWrite will use GPIO register that actually write the OLAT register as well (latches), writing the OLAT register for pin assigned as INPUT will be turn off the pin associated latch, as result the pin will be in high impedance state.<br>
To prevent this the library ignore any write to latches/pin associated to input.