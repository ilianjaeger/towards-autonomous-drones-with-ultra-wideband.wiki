[Official Manual](assets/setup_optic_flow_in_INAV_rev1.pdf)

## Configuration
- I changed ```debug_mode``` from ```NONE``` to ```FLOW_RAW```.
- I changed ```align_opflow``` from ```CW0FLIP``` to ```CW180FLIP``` as I had to mount the sensor the wrong way (180 degrees flipped).
- To keep in mind: ```opflow_scale``` is ```10.500```, should be between ```9``` and ```10``` according to [MATEK setup guide](docs/setup_optic flow_in_INAV_rev1.pdf).
- I changed ```inav_allow_dead_reckoning``` to ```ON``` as the drone doesn't have a compass. **Turn this off when using compass!**
- I set the recommended PID settings from the [MATEK setup guide]:
   - ```nav_mc_vel_z_p``` from ```100``` to ```150```
   - ```nav_mc_vel_z_i``` from ```50``` to ```250```
   - ```nav_mc_vel_z_d``` from ```10``` to ```25```
   - ```nav_mc_pos_xy_p``` from ```65``` to ```80```
   - ```nav_mc_vel_xy_p``` from ```40``` to ```50```
   - ```nav_mc_vel_xy_i``` from ```15``` to ```40```
   - ```nav_mc_vel_xy_d``` from ```100``` to ```60```


## Troubleshooting bad opflow sensor data
For the calibration I followed the official maual. Howevever, it occured to me that the sensor outpus didn't look as expected:

In the image below, the top two channels (Debug0 and Debug1) correspond to the x- and y-movement captured by the optical flow sensor. The curves are captured in a setting with high contrast, good lighting. 

<img src="/images/background_chess.jpeg" width="300"> 

In this setting, and with distances from ground to sensor between 30 and 100cm, the sensor output of the lidar as well as the opflow sensor look quite angular. 

<img src="/images/opflow_sensor_output.png" width="300"> 

The lidar measurements look ok.

In order to improve the optical flow sensor measurements I tried the following:
- Different FC and sensor board: I took a new Flight controller and a new sensor board (all of the same brand, of course) and tested those in the same environment, which yielded the same results.
- Different heights: I tested with 30 - 100cm distance to the ground, all resulting in the same angular curves.
- Different environment: I also tried another background in the hope of improving the "Debug curves" (s.t. they resemble more the curves in the official manual). The background can be seen in the image below: 

<img src="/images/background_grey.jpeg" width="300"> 

However, the results didn't improve: 

<img src="/images/opflow_sensor_output_grey.png" width="300">

## Troubleshooting altitude-hold behaviour
In the first few tests, the drone wasn't able to keep the altitude when switched to ALT_HOLD mode. However, this turned out to be due to a nearly empty battery.

## In-field test
The results of the in-field test weren't too bad. The drone was able to howver and keep it's 3D position somewhat stable.

<img src="/videos/hover.mov" width="300">

For this, I activated the three flight modes ALT_HOLD, POS_HOLD and SURFACE simultaneously.