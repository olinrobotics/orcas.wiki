## Overview
This page contains documentation of an RCABS ballast system build. For a description of an RCABS ballast system, visit the following documentation link: ([documentation](https://github.com/olinrobotics/orcas/wiki/Ballast-Systems)) The code for this module is stored in the orcas repository underneath `orcas/tests/rcabs_ballast_system/pump_test` ([link](https://github.com/olinrobotics/orcas/tree/master/tests/rcabs_ballast_system/pump_test)). The test code closes the valve and turns on the pump for 3 seconds, then opens the valve and turns off the pump for 8 seconds, prompting the bladder to inflate and deflate.

## Parts
- **VAC-100 Vacuum/Compressor Pump**: (1x) ([reference](http://www.focalflux.com/products.html))
- **Pneumatic Solenoid Valve**: (2x) ([reference](http://www.skycraftsurplus.com/12vdcpneumaticsolenoidvalve-1.aspx))
- **IRF5250 Mosfet Driver Module**: (2x) ([reference](http://www.spikenzielabs.com/Catalog/index.php?main_page=product_info&products_id=1152))
- **Arduino Uno**: (1x) ([reference](https://store.arduino.cc/usa/arduino-uno-rev3))
- **12V Power Supply**: (1x)
- **Size 3 Air Bladder**: (1x) ([reference](http://www.mikessubworks.com/mainpage.htm)) (*navigate to Mechanical/Ballast Systems/Air Bladder Systems*)
- **Wire**
### Unused
- **6-Pin Power Relay**: (1x) ([reference](http://www.dx.com/p/hk4100f-dc5v-shg-6-pin-power-relays-yellow-5-piece-136755#.WVEW5mjys2w))
- **Small Signal NPN Transistor**: (1x) ([reference](https://www.sparkfun.com/datasheets/Components/2N3904.pdf))
## Diagram
![Wiring Diagram for RCABS Ballast System](https://github.com/olinrobotics/orcas/blob/master/images/170626_RCABS_Diagram%20(1).jpg)

*Last edited by Connor Novak on 06/27/2017*