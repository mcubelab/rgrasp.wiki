# Issues with start_vision or passive_vision 

1. Try running the script:

`cd ~/arc/catkin_ws/src/realsense_camera`

`sudo ./resetUSBports.sh`

You will be prompted to unplug and replug camera usb connections. Restart pman.

2. If 1 fails, try

`cd ~/software/librealsense`

`sudo ./scripts/patch-realsense-ubuntu-xenial.sh # type enter when prompted.`

`sudo modprobe uvcvideo`

You will be prompted to unplug and replug camera usb connections. Restart pman.
