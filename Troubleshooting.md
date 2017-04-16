##


#####Error Log:
- Error 1: Motor not turning on w/ sample code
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