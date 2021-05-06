The drone we are using is one of the DIJ Spark series and called "Tello EDU".  

https://www.ryzerobotics.com/de/tello-edu

The communication between raspberry and drone will take place via udp, the SDK is described in:

https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20SDK%202.0%20User%20Guide.pdf


The Drone spawns a wireless access point to which we will connect via the raspberry wlan interface. The current SSID is `TELLO-588A0C`.


The code to steer the drone is based on 'https://github.com/damiafuentes/DJITelloPy' and will be augmented by us to fly certain paths and read out data.

