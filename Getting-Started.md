This section is about how to use the drone and set everything up from my thesis.

# My platform and what I use
- Ubuntu 20.04 LTS
- STMCubeIDE version 1.4.0
- Debugger - ST-LINK v2
- openOCD version 0.10.0
- Betaflight version 4.2.5
- Betaflight configurator version 10.7.0
- INAV version 2.6.0 RC3
- INAV configurator verson 2.6.0-RC1

# Set the drone up for flying
There are many youtube tutorials that lead you through all of the steps listed below. In case of questions, refer to those.
- Install the INAV configurator
- Flash the 2.6.0 release of INAV onto FC (like [this](https://video.search.yahoo.com/search/video?ei=UTF-8&p=flash+inav+on+drone#id=1&vid=d3787eedb0130164c8a3a085e6dde567&action=click))
- Restore Configuration backup. The configuration backup can be found in the [backups/INAV](https://gitlab.ethz.ch/jaegeri/towards-autonomous-drones-with-ultra-wideband/-/tree/master/backups) folder of this repo.
   - Connect the drone to the configurator. If you have troubles connecting it, see first paragraph [here](Drone Assembly/Configuration with Betaflight and INAV)
   - Open the CLI Tab
   - Click "Load from File"
   - Chose "INAV\_cli\_diff\_all.txt" file and hit enter
- Install [openTX](https://www.open-tx.org/)
- Flash "opentx-x7-en" firmware on RC (if not already done). I used version 2.3.10. See [this](https://www.youtube.com/watch?v=dJ4dSKjrLxk&list=PLiYYhnH4BhI-ot9OQ9djvRaacFHboFqC2&index=9) video for reference.
- Flash backup config on RC. The config file can be found in the "backups/openTX" folder of this repo.
- Connect drone to INAV configurator. Power the flight controller (12V, at least 500mA, or just by battery). Go to "Receiver" tab and see if the RC signal of the different sticks is displayed.
- In the model selection menu of the RC, select ```IJ_2020-10```
- Go to the setup page (page 2) of the RC and choose channel 1 for the "Ch. Range" option (Channel 2 is assigned for the "debugger drone"). Otherwise newly [bind](https://www.youtube.com/watch?v=ZOBwwNpjNrY&list=PLiYYhnH4BhI8bk2rrz2qRvx5cV4QEMZKU&index=2) the RC to the receiver of the drone.
- Go to the "Modes" tab and see which switches enable which flight modes.
<img src="/images/RC_channels_setting.JPG" width="300"> 

# Fly the drone
- Power drone and RC. Wait until the beeping stops.
- Enable ```HEADFREE``` and ```ANGLE``` mode. This is not mandatory, but it makes flying easier.
- If using ```HEADFREE```, set the drone's head using the ```HEADADJ``` switch.
- Fly

# Localize UWB nodes
- Clone modified INAV git repo
- Flash modified INAV onto the FC (after having flashed INAV 2.6.0 first)
   - Open the INAV Configurator, go to the "Firmware Flasher" tab
   - "Load Firmware \[Local\]"
   - chose the correct hex file (e.g. ```git/inav/build/inav_2.6.0_MATEKF722SE.hex```)
   - Make sure "full chip erase" is NOT selected. This would reset the configuration.
   - Click "Flash Firmware"
- In ParhamVersion, set ```NUM_MEASUREMENTS``` to the number of measurements you want to acquire at each waypoint. The number of waypoints must be the same for both the UWB board attached to the drone, and the UWB node.\
_Note: This number has nothing to do with the ```NUM_MEASUREMENTS``` variable in INAV, which should be left at three._
- In ParhamVersion, set ```tag_FSM_state_t state = INITIALIZE_INITIATOR;```. Flash ParhamVersion onto UWB board attached to the drone.
- Connect the UWB board to the drone with the RX, TX and GND pin.
- Set ```tag_FSM_state_t state = INITIALIZE_RESPONDER;```. Flash ParhamVersion onto UWB responder node.
- Turn on RC. It is important that this happens before the drone is turned on, otherwise it will directly enter the localization flight mode.
- Connect UWB Board to the battery (via attached USB cable). Wait until the orange LED blinks three times
- Connect the FC to the battery. Wait until it stops beeping.
- Enable ```HEADFREE``` and ```ANGLE``` mode. This is not mandatory, but it makes flying easier.
- Lift off. Enable ```ALT_HOLD```, ```POS_HOLD``` and ```SURFACE``` flight modes.
- Enter autonomous flight mode. In the configurator under the "modes" tab, this is the flight mode called ```USER1```.

# Acquiring measurements
In order to acquire time-synchronized measurements follow these steps.
- For Vicon: Install this [wrapper](https://github.com/MathGaron/pyvicon) for the [VION Datastream SDK](https://www.vicon.com/software/datastream-sdk/?section=downloads). Follow the steps as described in the repo's readme.
- Download [this](https://gitlab.ethz.ch/tmos_iis/tmos_app) App in order to manage and synchronize all measurements (Ranging, Logging, Vicon). Use the "ilian" branch if you're working on Ubuntu. This GUI will make your life a lot easier. [These](https://gitlab.ethz.ch/jaegeri/towards-autonomous-drones-with-ultra-wideband/-/blob/master/VICON/requirements.txt) are the pip packages I have installed on my virtualenv.
- VICON Ethernet Settings
<img src="/images/vicon_ethernet_settings_1.png" width="450"> 
<img src="/images/vicon_ethernet_settings_2.png" width="450"> 

