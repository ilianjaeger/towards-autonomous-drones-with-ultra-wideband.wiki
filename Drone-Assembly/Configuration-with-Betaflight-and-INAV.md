# Connecting to the Computer - Troubleshooting
- [Allowing your linux userid permission to use usb device](https://github.com/GoldenCheetah/GoldenCheetah/wiki/Allowing-your-linux-userid-permission-to-use-your-usb-device)
- Steps from [this video](https://www.youtube.com/watch?v=JH7hWao8bjE) (from 3:30 on):
   - ```lsusb```
   - ```modprobe usbserial vendor=xxxx product=yyyy```
   - ```chmod 777 /dev/ttyACM0```
   - ```ls -la /dev/ttyACM0```


# Configuration with Betaflight

## Restore configuration from backup
The configuration backup can be found in the "backups" folder. There, choose the "BTFL\_cli" file with the newest date. In order to load it, open the CLI Tab in Betaflight, click "Load from File", chose the correct .txt file and hit enter.

## Motor remapping
As I mounted the ESC bottom up, I had to remap the motors. This I did with the following commands:
```
resource MOTOR 1 B00
resource MOTOR 2 B01
resource MOTOR 3 B04
resource MOTOR 4 B05
```
In order to restore the original mapping, type
```
resource MOTOR 1 B04
resource MOTOR 2 B05
resource MOTOR 3 B00
resource MOTOR 4 B01
resource MOTOR 5 A15
resource MOTOR 6 B03
resource MOTOR 7 B06
resource MOTOR 8 B07
```
The current mapping can be displayed using the command ```resource```. It can also be seen in the backup file.

# Configuration with INAV
After having everything set up with Betaflight, we changed to INAV. This was not such a big deal however, as most of the configurations stay the same. There is a nice [documentation] on how to set up INAV if you come from Betaflight.
Also, there is a [JB Video Series](https://www.youtube.com/playlist?list=PLwoDb7WF6c8nj7G3o9NJpzVPPTsw2z-Jy).

## Hardware assembly
- According to the documentation I had to _**cover the barometer** sensor with a small piece of non-blocking foam, because the wind affects the sensor readings. This is the most common cause of altitude holding problems._

## INAV configuration
- In the preconfiguration window that appears when firs opening INAV I selected "Mini Quad with 3''-7'' propellers". 

<img src="/images/INAV_preconfig.png" width="300">

Then, load the backup config "INAV\_cli\_diff\_all.txt" which is also located in the "backups" folder.

## Mixer: Motor Remapping
- Because the ESC is fixed on the drone upside down, in the "Mixer" window under "Motor Mixer" I had to swap the values of rows 1 and 3, and then also of row 2 and 4 (exactly as in video number 2).
![](/images/INAV_motormixer_origvalues.png)
This is the way motor remapping is done in INAV.

## Outputs
- Although the used hardware supports DSHOT1200, I selected DSHOT300 as recommended in the [docs].
- I decreased ```motors IDLE power``` from 15 down to 7.

## Receiver
- I didn't do the endpoint mapping like JB did in his video (using the ```rxrange``` command), as I did this already in the RC setup, as shown in video number 17 of the PBF [video series] on the TX setup. This can be done under "Menu", page over to the "Outputs" page, and there the ranges can be adjusted.
- In the CLI I set ```min_check``` from 1100 down to 1010. I also set ```max_check``` from 1900 to 1990.

## Notes
Regarding [these] tips I adjusted the following settings:
- ```nav_mc_hover_thr``` from ```1500``` to 1450```
- ```set_throttle_idle``` to 7, see "Outputs"
- ```nav_auto_climb_rate``` from ```500``` to ```200```

## Important variables for NAV mode
- ```nav_auto_climb_rate```
   - Allowed range: 10-2000
   - Default: 500
   - Recommended setting:
- ```nav_auto_speed```
   - Allowed range: 10-2000
   - Default: 300
   - Recommended setting:
- ```nav_max_terrain_follow_alt```
   - Maximum allowed altitude in terrain follow mode
- ```inav_max_surface_altitude```
   - What INAV considers as valid sensor data
   - Rule of thumb: ```nav_max_surface_altitude``` > ```nav_max_terrain_follow_alt```
   - Default: 200
- ```nav_use_midthr_for_althold```
   - Recommended setting: OFF



[//]: <> (reference links)
 
 [video series]: <https://www.youtube.com/playlist?list=PLiYYhnH4BhI-ot9OQ9djvRaacFHboFqC2>
 [documentation]: <https://github.com/iNavFlight/inav/wiki/INAV-for-BetaFlight-users>
 [these]: <https://github.com/iNavFlight/inav/wiki/INAV-for-BetaFlight-users>
 [MATEK setup guide]: </assets/setup_opticflow_in_INAV_rev1.pdf>