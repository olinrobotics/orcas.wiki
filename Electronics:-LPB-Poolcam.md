## Description
The LPB Poolcam is a [Point Grey Blackfly camera](https://www.ptgrey.com/blackfly-23-mp-color-gige-vision-poe-sony-imx136-camera) mounted above the testing pool in the Large Project Building (LPB). It can be used for computer vision projects, taking test footage of vehicles when running vehicle tests in the pool, or other camera-related projects.The camera is an ethernet camera, over which both power and information run. A gray cable runs from the camera down to the workstation beside the pool and into a black power box. This gives the camera power directly from an outlet without pulling from the computer. Plugged into the black box is a yellow ethernet cable that plugs into a computer for analysis.

## Installing Software
1. Install flycapture by finding the flycapture2-2.9.3.43-amd64-pkg.tgz file on the Public drive.
 * To access the Public drive on Ubuntu, go to [jvpn.olin.edu](https://jvpn.olin.edu/dana-na/auth/url_default/welcome.cgi) in your web browser and log in with your Olin username and password. 
 * To find the file, navigate to FSVS01.olin.edu/Public/ORS.
2. Unzip the flycapture file
 * To use `tar` to unzip the file, use the command format `tar -xvzf /path/to/yourfile.tgz`.
3. Open the README file and follow the instructions to install flycapture dependencies and libraries
 * The README also contains instructions for removing flycapture.

## Installing Camera Driver
1. Documentation on installing and using the camera driver for ROS is available on the ROS [pointgrey_camera_driver](http://wiki.ros.org/pointgrey_camera_driver) page.
 * Install: `sudo apt-get install ros-kinetic-pointgrey-camera-driver`
 * List Detected Cameras: `rosrun pointgrey_camera_driver list_cameras`
 * Run Camera: `roslaunch pointgrey_camera_driver camera.launch`

## Opening FlyCap
1. Open the Ubuntu Software Center (either through regular application list on Ubuntu or through the terminal command `software-center`)
2. Search "flycap"

## TroubleShooting
* Raw Documentation created by Henry Rachootin (Class of 2020) during 2017 Spring Semester as part of ORS is placed in the repository for this wiki
  * To access, clone the wiki repository using the link to the right --->
* Ubuntu Software Center gives the error: "No items match "flycap"
  * *unresolved*
* Trying to install the pointgrey camera drivers through the Terminal returns the error `E: Unable to locate package ros-kinetic-pointgrey-camera-driver`.
  1. Go to [ros-drivers/pointgrey_camera_driver](https://github.com/ros-drivers/pointgrey_camera_driver) 
  2. Clone the repository into your `src` folder in your catkin workspace (most likely called `catkin_ws`)
  3. Navigate to your main workspace folder (`.../catkin_ws`) and run the command `catkin_make`.
* Camera doesn't show up in FlyCapture software
  check your firewall; see Troubleshooting, Error 3 for details
## Using the Camera
* Run `roscore` in a terminal
* List Detected Cameras: `rosrun pointgrey_camera_driver list_cameras`
* Use the serial number you should see from the above step in place of 'serial' to run camera: `roslaunch pointgrey_camera_driver camera.launch serial:='serial'`
* To see what you want to subscribe to check: `rostopic list`
* Run your code which uses the camera