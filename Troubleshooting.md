## List of Known Errors & Solutions:
#### 1. Motor not running or running erratically when using Sample Code
  * Check battery voltage
  * Check all wire connections and ports
  * Ensure ESC is official BlueRobotics ESC; other ESCs have different activation signals
#### 2. Arduino Uno with mounted XBee throwing error: programmer is not responding
  * Download code without shield installed
    1. Unplug Arduino and remove XBee Shield
    2. Plug in Arduino and download code, then unplug again
    3. Install XBee Shield and plug in Arduino
#### 3. Arduino port not showing up on serial port list
   * Check wire connections at Arduino port and computer port
   * Wait 60 seconds; sometimes the Arduino takes a while
   * Try another USB port, Cable, and/or Arduino
#### 3. TODO Add XBee Radio errors and troubleshooting here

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


## Error Log:
#### - Error 1: Motor not turning on w/ sample code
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
  - Result 11 Motor runs fine
#### - Solution 1: Replace ESC w/ official BlueRobotics ESC

*This Github page is currently under construction. Last edited on 6/09/17 by Connor Novak.*