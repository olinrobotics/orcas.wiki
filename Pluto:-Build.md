## Overview
This wiki page documents the build process for Pluto, a small ROV built as an experiment by Connor Novak and Christina Segar during summer '17. Pluto is meant to test methods of RC control of submersibles, as well as quick prototyping methods for sealing hulls.

## Sources
- **Sparkfun Article**: Overview of controlling arduinos with RC transmitters ([link](https://www.sparkfun.com/tutorials/348))
- **RCArduino Blog Post**: Why/How to use Interrupts to Read RC Signals w/ Arduino ([link](http://rcarduino.blogspot.com/2012/01/how-to-read-rc-receiver-with.html))
- **XP3903 Transmitter Manual**: Manual for Transmitter Programming & Setup ([link](https://data2.manualslib.com/pdf4/87/8610/860965-jr/xp9303.pdf?e9c2b66287bd4c5b35ff3a013e52f49b))

## Diagrams
![Minisub Wiring Diagram](https://github.com/olinrobotics/orcas/blob/master/images/170630_MiniSub_Diagram.jpg)

## Parts List
- 1X Arduino Uno ([reference](https://store.arduino.cc/usa/arduino-uno-rev3))
- 1X hitec RCD8600 Micro 555 Receiver ([reference](http://hitecrcd.com/faqs/receivers/micro-555)) ([reference](https://www.rcgroups.com/forums/showthread.php?2373775-Hitec-rcd-8600-micro-555-fm-5-channel-rx))
- 1X PCM S 9 Channel 72MHz Receiver ([reference](https://www.rcgroups.com/forums/showthread.php?2783564-PCM-S-9-Channel-Ner-649S-72MHZ-Receiver-Jr)) ([reference](http://www.ebay.com/itm/JR-9CH-NER-649S-SPCM-ABC-72Mhz-RECEIVER-CRYSTAL-50-INCLUDED-/162572453061?hash=item25da12c4c5:g:gH4AAOSwzLlXgpJf))
- 1X JR XP9303 Transmitter ([reference](http://www.rcuniverse.com/magazine/article_display.cfm?article_id=515))
- 3X Mos Module ([reference](http://www.spikenzielabs.com/Catalog/index.php?main_page=product_info&products_id=1152))
- 1X L78S09CV Voltage Regulator ([reference](http://www.mouser.com/ProductDetail/STMicroelectronics/L78S09CV/?qs=QRsLLuHQazCCdYrl%252bmPkLQ%3D%3D))
- 1X Turnigy 11.1V 3 Cell Li-Po Battery ([reference](https://hobbyking.com/en_us/turnigy-nano-tech-1300mah-3s-45-90c-lipo-pack.html))
- 2X Power Distribution Bus ([reference](https://www.adafruit.com/product/737))
## Process
1. Print 1X triple pass-through end cap & 1X sealed end cap (insert picture here)
2. Seal end cap surfaces ([documentation]())
3. Create motor wire hull pass-through connectors (insert picture here)
3. Choose tube clamps and thruster mounts as necessary for chosen thruster configuration ([documentation]()); print clamps & thruster mounts (insert picture here)
4. Connect GND from battery to 1st PDB (this will be GND PDB); Connect PWR from battery to 2nd PDB (this will be 12V PDB)
5. Connect regulator VIN leg to 12V PDB; Connect GND leg to GND PDB; Connect VOUT leg to Arduino VIN pin (insert picture here)
6. Connect GND from Arduino to GND PDB
7. For each Mos Module, Connect GND leg to GND PDB; Connect VIN leg to 12V PDB; Connect Signal leg to Arduino PWM digital port (insert picture here)
8. Connect PWR pin on receiver to 5V pin on Arduino; Connect GND pin on receiver to GND PDB
9. Connect SIG pin from each receiver channel to Arduino PWM digital port (insert picture here)

* This Github Wiki Page Under Construction* </br>
* Connor Novak last edited on 07/06/17* <br/>