The drone we are using is one of the DIJ Spark series and called "Tello EDU".  

https://www.ryzerobotics.com/de/tello-edu
https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20SDK%202.0%20User%20Guide.pdf

The communication between raspberry and drone will take place via udp, the SDK is described in:

https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20SDK%202.0%20User%20Guide.pdf

The mission pads should be used according to:

https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20Mission%20Pad%20User%20Guide.pdf

The Drone spawns a wireless access point to which we will connect via the raspberry wlan interface. The current SSID is `TELLO-588A0C`.


The code to steer the drone is based on 'https://github.com/damiafuentes/DJITelloPy' and will be augmented by us to fly certain paths and read out data.


To start a run, login to the raspberry switch on the drone via the button (there is no wake-on-wan):

`cd dronelab`

`./runner.sh `

`cat runner.sh:`
`python3 /home/pi/dronelab/runDrone.py --move_mode fixroute --save_stream --save_meta --ops_mode`


There is a cronjob running the runner.sh script every minute to check if someone switched on the drone. If the WLAN is detectable the drone will fly in the mode set in the runner.sh script

`crontab -l `

`* * * * * /home/pi/dronelab/runner.sh`


The data that is currently written out to 

`/home/pi/data/TELLO-588A0C` 

and consist of a series of jpgs, global_meta_data, meta_data for each run and the flight path.


FAQ:

https://tellopilots.com/threads/meaning-of-tof-distance.2474/