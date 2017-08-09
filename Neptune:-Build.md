## Overview
Neptune is an AUV/ROV built to operate using Olin's Autonomous Kore brain architecture. It was designed and built by Connor Novak and Christina Segar during summer '17 as an experiment in creating a standardized [RCABS ballast system](https://github.com/olinrobotics/orcas/wiki/Ballast-Systems) submarine.

## Parts  
- Teensie 3.6 ([reference](https://www.pjrc.com/teensy/))
- Odroid XU4 ([reference](http://www.hardkernel.com/main/products/prdt_info.php))
- PCM S 9 Channel 72MHz Receiver ([reference](https://www.rcgroups.com/forums/showthread.php?2783564-PCM-S-9-Channel-Ner-649S-72MHZ-Receiver-Jr)) ([reference](http://www.ebay.com/itm/JR-9CH-NER-649S-SPCM-ABC-72Mhz-RECEIVER-CRYSTAL-50-INCLUDED-/162572453061?hash=item25da12c4c5:g:gH4AAOSwzLlXgpJf))
- BlueRobotics T200 Thruster (3) ([reference](http://www.bluerobotics.com/store/thrusters/t200-thruster/))
- 30A ESC (3) ([reference](http://www.bluerobotics.com/store/thrusters/besc30-r2/))
- MPU-6050 Accelerometer ([reference](https://playground.arduino.cc/Main/MPU-6050))
- HOYA Water Sensor Module ([reference](http://www.fecegypt.com/uploads/dataSheet/1480850810_water.pdf))
- 1X L78S09CV Voltage Regulator ([reference](http://www.mouser.com/ProductDetail/STMicroelectronics/L78S09CV/?qs=QRsLLuHQazCCdYrl%252bmPkLQ%3D%3D))
- NiMH Battery (2) ([reference](https://traxxas.com/products/parts/batteries/idpowercellbatteries/nimh/2925X-6C-flat-2/3a-1200mAh))
- Hall-Effect Sensor Module ([reference](https://vetco.net/products/hall-effect-sensor-module-for-arduino?gclid=CjwKCAjwtdbLBRALEiwAm8pA5RxnB3K92l0CWvJL5sMZRsp2C5qW00KGI4_qBxDX2K2wf_LrGuY30xoCX1kQAvD_BwE))
- Indicator LED
- Running LED & Resistor
- Power Distribution Bus (2) ([reference](https://www.adafruit.com/product/737))
- Bar30 Pressure Sensor ([reference](http://www.bluerobotics.com/store/electronics/bar30-sensor-r1/))
- BMP280 Pressure Sensor ([reference](https://www.adafruit.com/product/2651?gclid=CjwKCAjwtdbLBRALEiwAm8pA5eJRyy6TiUO8PQaa5i5BJ700j7uhsOFkPver_eLH_6B1CzgdOcJr1xoCZ2YQAvD_BwE))
- 2X7 Roboclaw Motor Controller ([reference](http://www.ionmc.com/Roboclaw-2x7A-Motor-Controller_p_13.html))
- **VAC-100 Vacuum/Compressor Pump**: (1x) ([reference](http://www.focalflux.com/products.html))
- **Pneumatic Solenoid Valve**: (2) ([reference](http://www.skycraftsurplus.com/12vdcpneumaticsolenoidvalve-1.aspx))

## Process   

## Design  
Neptune is 4.5 inches in outer diameter and just over 2 feet in length. This size is intended to be the standardized AUV size for Olin submersibles. The sub implements an RCABS ballast system causing the tube to be separated into three compartments -- two dry and one wet. The middle tube is sealed off from the two adjacent tubes and floods with water when Neptune is submerged. An air bladder is inflated to push water out of this chamber in order to raise/lower the sub. 
 
The two side tubes house the electronics for Neptune's system (parts listed above). Because the electronics need to be accessible, we designed trays that can slide into tracks fixtured inside the tube. The electronics trays themselves needed to be small enough to fit inside the 3.5 inch inner diameter of the endcaps so that these don't have to be removed each time the electronics needed to be accessed. Instead, only the acrylic end cap needs to be unscrewed in order to slide out the electronics trays.  

<img src="https://github.com/olinrobotics/orcas/blob/master/images/0808_Neptune_exteriorISO.JPG" width="600">  
<img src="https://github.com/olinrobotics/orcas/blob/master/images/0808_NeptuneISO.JPG" width="600">  
<img src="https://github.com/olinrobotics/orcas/blob/master/images/0808_NeptuneSIDE.JPG" width="650">  

_July 20, 2017_    
We wanted to test our design for the electronics board, battery board, and their respective carriages to ensure that the CAD design was practical. Also, we wanted to test out different tolerances to see how close we could tolerance fitting pieces for rapid prototyping.  
<img src="https://github.com/olinrobotics/orcas/blob/master/images/0808_Neptune_electronicsBoardISO.JPG" width="400">   
We fabricated and assembled prototypes of the electronics boards and carriages with laser cut plywood pieces.         
<img src="https://github.com/olinrobotics/orcas/blob/master/images/01_Boards%20and%20Carriages.jpg" width="600">  
Each board assembly fits inside it's respective carriages. The tolerances between the rails and connection pieces need to be taken in so that the board doesn't have as much give within the carriage in the up-and-down direction. Additionally, future versions of this assembly will have acrylic carriages and end pieces (cross section with spiral cut out). This will reduce the friction when sliding along the rails.  
<img src="https://github.com/olinrobotics/orcas/blob/master/images/02_Boards%20In%20Carriages.jpg" width="400">  
The two assemblies in this design are the carriage and the electronics board. The carriage is made to sit inside the tube, flush with the endcap. The electronics board is then able to slide into the carriage while the endcap is still in place. This allows us to avoid removing the endcap and breaking the O-ring seal each time we want to access the battery or electronics.       
<img src="https://github.com/olinrobotics/orcas/blob/master/images/03_Carriage%20With%20Endcap.jpg" width="210">
<img src="https://github.com/olinrobotics/orcas/blob/master/images/04_Board%20Partially%20In%20Tube.jpg" width="180">
<img src="https://github.com/olinrobotics/orcas/blob/master/images/05_Board%20In%20Tube.jpg" width="180">  
  
_Christina Segar last edited on 08/09/17_ <br/>
*Connor Novak last edited on 07/24/17* <br/>


