## Overview
This wiki page documents the build process for Pluto, a small ROV built as an experiment by Connor Novak and Christina Segar during summer '17. Pluto is meant to test methods of RC control of submersibles, as well as quick prototyping methods for sealing hulls and creating modular attachment methods.

## Sources
- **Sparkfun Article**: Overview of controlling arduinos with RC transmitters ([link](https://www.sparkfun.com/tutorials/348))
- **RCArduino Blog Post**: Why/How to use Interrupts to Read RC Signals w/ Arduino ([link](http://rcarduino.blogspot.com/2012/01/how-to-read-rc-receiver-with.html))
- **XP3903 Transmitter Manual**: Manual for Transmitter Programming & Setup ([link](https://data2.manualslib.com/pdf4/87/8610/860965-jr/xp9303.pdf?e9c2b66287bd4c5b35ff3a013e52f49b))

## Diagrams
Wiring Diagrams made using Fritzing software ([reference](http://fritzing.org/download/?donation=0)) <br/>
WARNING: OUT OF DATE <br/>
![Pluto Wiring Diagram](https://github.com/olinrobotics/orcas/blob/master/images/170630_MiniSub_Diagram.jpg)

### Motor Controller Board Diagram
<img src="https://github.com/olinrobotics/orcas/blob/master/pluto/images/170719_MotorDriverDiagram.png" width="400">

## Parts List
- 1X Arduino Uno ([reference](https://store.arduino.cc/usa/arduino-uno-rev3))
- 1X hitec RCD8600 Micro 555 Receiver ([reference](http://hitecrcd.com/faqs/receivers/micro-555)) ([reference](https://www.rcgroups.com/forums/showthread.php?2373775-Hitec-rcd-8600-micro-555-fm-5-channel-rx))
- 1X JR XP9303 Transmitter ([reference](http://www.rcuniverse.com/magazine/article_display.cfm?article_id=515))
- 3X 30V 22 milli-ohm logic level MOSFET ([reference](https://assets.nexperia.com/documents/data-sheet/PSMN022-30PL.pdf))
- 1X L78S09CV Voltage Regulator ([reference](http://www.mouser.com/ProductDetail/STMicroelectronics/L78S09CV/?qs=QRsLLuHQazCCdYrl%252bmPkLQ%3D%3D))
- 1X Turnigy 11.1V 3 Cell Li-Po Battery ([reference](https://hobbyking.com/en_us/turnigy-nano-tech-1300mah-3s-45-90c-lipo-pack.html))
- 2X Power Distribution Bus ([CAD](https://cad.onshape.com/documents/dcb70b51f0d0c2e4171b3883/w/4effadf9743366c9c760d5f9/e/b18d8abe1d92b384bfffdf62))
- 3X 10K Resistor ([reference](https://www.sparkfun.com/products/8374))
- 3X 100K Resistor ([reference](https://www.amazon.com/Projects-100k-Resistors-Choose-Quantity/dp/B071L6BDJV))
- 3X 1N4007 Diode ([reference](http://www.mouser.com/ds/2/149/1N4007-888322.pdf))
- 1X Mini Reed Switch ([reference](https://www.elegoo.com/product/elegoo-37-in-1-sensor-module-kit/#prettyPhoto))
- 1X Standard Magnet
- WARNING: UNFINISHED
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
WARNING: THIS SECTION UNFINISHED  

## Design  
Pluto is a miniature submarine at 2.5 inches in outer diameter and only 10 inches long. We wanted to test rapid prototyping techniques to create custom fixtures for tube sealing and motor mounting that could easily be scaled up for bigger subs. The pieces that clamp onto the middle of the tube are modular and allow for different motor mounting configurations to fit the needs of any particular sub. The clamps on either end of the tube function to hold the end cap firmly in place, and can also hold an attachment such as the weight balancing system on Pluto comprised of a long threaded rod and several heavy nuts that serve to offset weight as necessary. Pluto's design had to meet the constraints of both being absolutely water-tight to protect the electronics inside the tube as well as fitting all the necessary component within a small space.  
 
<img src="https://github.com/olinrobotics/orcas/blob/master/images/ISOsmallTube0801.JPG" width="500">  
    
Isometric View  
  <img src="https://github.com/olinrobotics/orcas/blob/master/images/SIDEsmallTube0801.JPG" width="500">  
Side View   
  <img src="https://github.com/olinrobotics/orcas/blob/master/images/TOPsmallTube0801.JPG" width="500">  
Top View  
  
Pluto's electronics board was created in order to keep all of the components tightly packed into the tube while still allowing them to be easily accessible for maintenance and modifications.   
     
  <img src="https://github.com/olinrobotics/orcas/blob/master/images/TOPsmallTubeElectronicsBoard0801.JPG" width="400"> 
 
Electronics Board Top View  
  
   
  <img src="https://github.com/olinrobotics/orcas/blob/master/images/BOTTOMsmallTubeElectronicsBoard0801.JPG" width="400"> 
 
Electronics Board Bottom View  
   

*This Github Wiki Page Under Construction* <br/>
*Connor Novak last edited on 07/19/17* <br/>
*Christina Segar last edited on 08/02/17* <br/>