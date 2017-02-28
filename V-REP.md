#User Manual (pro and edu version)
[http://www.coppeliarobotics.com/helpFiles/index.html](http://www.coppeliarobotics.com/helpFiles/index.html)

#Install 
Get the archive from [http://www.coppeliarobotics.com/downloads.html](http://www.coppeliarobotics.com/downloads.html) 
Then extract it and it's done.

#Usage
Run the starting script from the top directory: 
```
./vrep.sh
```

#Adding VLP16
Just grab it from components/sensors

#Using rosInterface
Loading of compiled Ros plugins failed, so i compiled them again : 
need to copy directory /VREP/programming/ros_packages to your catkin_ws.

Joystick drivers package is required : 
```
sudo apt-get install ros-kinetic-joystick-drivers
```

Then in catkin_ws/
```
export VREP_ROOT=~/path/to/v_rep/folder
```
