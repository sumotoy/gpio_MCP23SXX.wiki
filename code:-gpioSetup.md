Internally library detect the chip and apply a basic setup, normally enable Sequenced operation and HAEN (if you are using a correct address in the range), but you may need to change this for your purposes!<br>
The library works with 4 different chip, they NOT uses the same commands, for example the open drain series doesn't have HAEN, 8bit ones doesn't have BANK and so on.<br>
If you play with setup you have to be careful, the options are not much but you can get unpredictable results very easy.<br>
**A note about BANK mode:**<br>
The MCP23S17/18 has BANK option where the 2 banks inside became 2 completely different chip, this feature is very complex to handle inside library, first because all registers are doubled, second because some commands are useless (all 16 bit should be 8, etc), third the setup command change address just after enter this mode and need tro track any further change, in short, I'm currently ignore this mode but I will inplement for sure in future (consider that 8bit GPIO doesn't have this mode).<br>
**A note about SEQOP mode:**<br>
I ignore why Microchip engineers put all this stuff inside a GPIO, I believe most engineers ignore most configuration commands and use just what they need but I find this one useful because it accellerate reading/writing and I save some CS triggering, for this reason I'm currently leave enabled always.<br>
**A note about INTCC mode (for MCP23S09 and MCP23S18 only!):**<br>
MCP23S09 and MCP23S18 are the open drain version, for unknown reason Microchip engineers drom the most useful feature HAEN and introduced **INTCC**, that is a pretty useless register that change the way internal ints are cleared. On MCP23S08 and MCP23S17 INT are cleared by reading GPIO register or INTC register, on the other chip the INTCC enable or GPIO or INTC but not both. Since functions use INTC, I leave this mode always enabled (1) for this chip.<br>

***

**The setup parameters:**<br>
<table>
<tr><td align=center><b>command</b></td><td>MCP23S08</td><td>MCP23S09</td><td>MCP23S17</td><td>MCP23S18</td><td colspan="4">what it does</td></tr>
<tr><td><b>BANK</b></td><td align=center></td><td align=center></td><td align=center>*</td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>MIRROR</b></td><td align=center></td><td align=center></td><td align=center>*</td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>SEQOP</b></td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>DISSLW</b></td><td align=center></td><td align=center></td><td align=center></td><td align=center></td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>HAEN</b></td><td align=center>*</td><td align=center></td><td align=center>*</td><td align=center></td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>ODR</b></td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>INTPOL</b></td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
<tr><td><b>INTCC</b></td><td align=center></td><td align=center>*</td><td align=center></td><td align=center>*</td><td colspan="4">bla bla bla</td></tr>
</table>
To be continued...