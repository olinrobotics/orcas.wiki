## Overview
This troubleshooting page holds error logs, common error solutions, and error documentation instructions for orcas. If you are having trouble with an error, follow this debugging process and document the results in the Error Log towards the end of this page. Instructions are below.

## How to Troubleshoot
There are many methods of troubleshooting, and most people have different processes that they go about when they encounter a problem. The following is a singular method that encourages more explicit testing and documentation of errors and resolutions, as well as the steps taken to solve the problems.
#### 1. Start a new Error.

If your error is not featured on this troubleshooting page, start a new Error Log entry with the next numerical entry available in the Log below. It is useful to do this on paper so that you can run through tests quickly, then transfer the log to the computer once you have time or have found a resolution to the issue.
#### 2. Document each Test
Each time you try something out, document what you changed for the test and what behavior you were looking for (e.g. printed the counter variable; checked if var was skipping numbers)
#### 3. Document a Result for each Test
After you run the test, document the results (e.g. counter variable stayed at 4.67; did not change). Your document should alternate Test and Result until you find a resolution to the problem.
#### 4. Document a Solution
Once you have found a solution, create a solution header and describe the process you would take to most efficiently implement the solution if the problem happens again (e.g. replace ESC); Include any speculation as to why the problem took place and why the proposed solution fixes it, if applicable.

## List of Known Errors & Solutions:
1. T200 thruster not running or running erratically when using Sample Code
  * Check battery voltage
  * Check all wire connections and ports
  * Ensure ESC is official BlueRobotics ESC; other ESCs have different activation signals
2. Arduino Uno with mounted XBee throwing error: programmer is not responding
  * Download code without shield installed
    1. Unplug Arduino and remove XBee Shield
    2. Plug in Arduino and download code, then unplug again
    3. Install XBee Shield and plug in Arduino
3. Arduino port not showing up on serial port list
   * Check wire connections at Arduino port and computer port
   * Wait 60 seconds; sometimes the Arduino takes a while
   * Try another USB port, Cable, and/or Arduino
4. XP9303 Transmitter radio beeping loud & cont. on startup with displayed error: <br/>
SW WARNING ! <br/>
AUX2 SW FM1
   * Toggle the AUX2 switch into different modes until the beeping stops. This is a safety feature ([reference](https://www.rcgroups.com/forums/showthread.php?632604-JR-9303-SW-WARNING-%21-error-locking-up-radio))
5. Arduino hooked up to receiver not reading all controls from transmitter
   * Make sure to use digital pins with a `~` next to them; these are PWM ports, with the added functionality of PWM control ([reference](https://electronics.stackexchange.com/questions/67116/why-do-some-pins-have-signs-next-to-their-numbers))

## Error Log:
#### - Error 1: BlueRobotics T200 Thruster not turning on w/ sample code
  - Test 1: Plugged ESC into battery; plugged signal wires into Arduino; black - ground, white - pin 9; plugged arduino into computer; ran sample code
  - Result 1: Motor cycles on/off rapidly when code is run
  - Test 2: plug arduino into computer; re-upload sample code
  - Result 2: Same as Result 1
  - Test 3: Add pause after writing 1500 each loop
  - Result 3: Same as Result 1
  - Test 4: Send 1200 signal, not 1500
  - Result 4: Motor does not run
  - Test 5: Send 1500 signal again
  - Result 5: Motor runs smoothly
  - Test 6: Send 1500 stop signal, 1700 running signal
  - Result 6: Same as Result 4
  - Test 7: Switch motors
  - Result 7: Same as Result 4
  - Test 8: Send 1200 stop signal, 1500 running signal
  - Result 8: Same as Result 4
  - Test 9: Change battery
  - Result 9: Same as Results 5 through 8
  - Test 10: Change ESC; Send 1500 stop signal, 1700 running signal
  - Result 10: Motor runs fine
  - Test 11: Sent 1300 running signal, 1500 stop signal
  - Result 11: Motor runs fine
#### - Solution 1: Replace ESC w/ official BlueRobotics ESC
#### - Error 2: FlyCapture Software not installing properly when `install_flycapture.sh` is run; dependency problems (see image) ![error 2 image 1](https://github.com/olinrobotics/orcas/blob/master/images/170616_Error2Pic1.png)
  - Test 1: Purge installed libraries, re-run library install command dictated in flycapture README
  - Result 1: Same error was encountered
  - Test 2: Following prompts in Ubuntu Software Center, fixed problems (see image) ![error 2 image 2](https://github.com/olinrobotics/orcas/blob/master/images/170616_Error2Pic2.png)
  - Result 2: Same as Result 1
  - Test 3: Re-downloaded 64-bit software file from [FLIR's Software Downloads page](https://www.ptgrey.com/downloads/getsecuredownloaditem/10617)
  - Result 3: Installation completed successfully; FlyCap2 now listed when searched through Applications.
#### - Solution 2: Download 64-bit file package from FLIR website and follow README instructions; Possible error from installing 32-bit software package onto 64-bit system, or attempting to use OARS version of software.
#### - ERROR 3: FlyCap Software cannot find PointGrey BlackFly Camera
  - Test 1: Refresh camera list
  - Result 1: No camera listed
  - Test 2: Look up status light pattern: 3 green flashes
  - Result 2: Per [documentation](https://www.ptgrey.com/support/downloads/10202), pattern indicates a link-local address (LLA). Indicates that a connection is established
  - Test 3: Re-plug in ethernet cable running into computer; Refresh camera list
  - Result 3: Same as Result 1
  - Test 4: In new Terminal, start `roscore`, in new tab, run command `rosrun pointgrey_camera_driver list_cameras`
  - Result 4: Failed to find camera, prompted to restart udev; upon restart of udev and duplication of above command, failed to find camera (see image)
![error 3 image 1](https://github.com/olinrobotics/orcas/blob/master/images/170616_Error3Pic1.png)
  - Test 5: Selected "Auto Force IP" option on FlyCap software and followed prompts
  - Result 5: Same as Result 1
  - Test 6: Ran command `iwconfig` with ethernet cable plugged and unplugged; looked for differences
  - Result 6: Option `eth0` changed between plugged and unplugged, Hardware address is: `HWaddr 28:f1:0e:20:3e:44` (see images; 1st before plugin, 2nd after plugin) ![error 3 image 2](https://github.com/olinrobotics/orcas/blob/master/images/170616_Error3Pic2.png) ![error 3 image 3](https://github.com/olinrobotics/orcas/blob/master/images/170616_Error3Pic3.png)
  - Test 7: Searched problem through Google using phrase "flycapture not finding camera"
  - Result 7: Found [StackOverflow](https://stackoverflow.com/questions/44423008/flycap2-software-not-detecting-point-grey-camera-but-ubuntu-system-does), [GitHub Issues](https://github.com/ros-drivers/pointgrey_camera_driver/issues/6),
  - Test 8: Per StackOverflow 1 link in Result 7, re-ran `rosrun pointgrey_camera_driver list_cameras` as sudo user with the three commands listed.
  - Result 8: Same as Result 1
  - Test 9: Contact Support
  - Result 9: Was linked to this article ([resource](https://www.ptgrey.com/KB/10933))
  - Test 10: Searched for Point Grey Research folder in Applications per [FLIR Knowledge Base tutorial](https://www.ptgrey.com/KB/10548)
  - Result 10: Folder does not exist. Instead, FlyCap2 application exists, as well as flycap.directory and FlyCapture2 Documentation.
  - Test 11: Ran FlyCap as root by using command `sudo flycap`
  - Result 11: Same as Result 1
  - Test 12: Followed instructions in article from Result 9 (note. Used eth0 port, not eth1 port)
  - Result 12: See Test 13, Test 14
  - Test 13: In Network settings (see image), clicked on options for wired connection and changed the IvP4 Settings method from "Automatic" to "Link-Local only" (see image), then reset the connection.
![error 3 image 4](https://github.com/olinrobotics/orcas/blob/master/images/170621_Error3Pic4.png)
![error 3 image 5](https://github.com/olinrobotics/orcas/blob/master/images/170621_Error3Pic5.png)
  - Result 13: Same as Result 1
  - Test 14: Per advice from support personnel (see image), installed FlyCap2 in Windows; Reset IP Connection
![error 3 image 6](https://github.com/olinrobotics/orcas/blob/master/images/170622_Error3Pic6.PNG)
  - Result 14: Was able to discover camera; IP Address is 169.254.0.2
  - Test 15: Returned to Ubuntu; Per instructions in article from Result 9 (Step 4), reset IP Address of port to IP Address of camera (written in Result 14); reset port and verified new IP Address
  - Result 15: Same as Result 1
  - Test 16: Refreshed; Clicked the "Auto Force IP" button;
  - Result 16: Same as Result 1
  - Test 17: Per instructions in article from Result 9 (Steps 2-3), toggled bit 31 (Persistent IP Bit); Verified persistent IP Address to be 192.168.0.2, Verified persistent subnet mask to be 255.255.255.0, Found Persistent Default Gateway to be 192.168.0.40, changed to 00.00.00.00; Re-ran Test 15
  - Result 17: Same as Result 1; However, blink code of camera changed to single green blinks, indicating a "Persistent IP Address".
  - Test 18: Used IP Address Calculator ([link](http://jodies.de/ipcalc?host=192.168.0.2&mask1=255.255.255.0&mask2=&help=Help)) to verify IP Address given to port
  - Result 18: IP Address given to port looks fine; confused about IP Address Calculator purpose. . .
  - Test 19: Determined port was talking to itself because of duplicate IP Addresses; Changed IP Address to 192.168.0.3;
  - Result 19: Validated that camera data was coming in when cord plugged in, not when cord unplugged; Same as Result 1
  - Test 20: Disabled firewall using `sudo ufw status` to check it, and `sudo ufw disable`
  - Result 20: Camera showed up in FlyCap Software
#### - Solution 3: Using image below, add specified ethernet connection for camera. Then, turn off firewall and refresh connection

*Connor Novak last edited on 10/03/17* <br/>