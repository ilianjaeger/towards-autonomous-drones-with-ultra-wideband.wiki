In this section everything that helped me build the drone is listed. It is a collection of tutorials, websites and blogs that helped me set evwerything up.

# Drone Hardware
- Flight controller: [MATEKSYS F722-SE](http://www.mateksys.com/?portfolio=f722-se#tab-id-7)
- Radio receiver: FrSky XM
- ESC: Hobbywing 40A 4-in-1 BL32 DShot1200
- Optical flow / Lidar sensor board: [MATEKSYS 3901-L0X](http://www.mateksys.com/?portfolio=3901-l0x#tab-id-4)

# Hardware Setup
Follow this [Tutorial by Joshua Bardwell](https://www.youtube.com/playlist?list=PLwoDb7WF6c8mwruPq4rxwAKhUFS08pxi9) in order to assemble the drone.
- [MATEK F722-SE Guide by INAV](https://github.com/iNavFlight/inav/blob/master/docs/Board%20-%20MatekF722-SE.md)
- Radio Transmitter Taranis X7S
   - [PBF Video Series](https://www.youtube.com/playlist?list=PLiYYhnH4BhI-ot9OQ9djvRaacFHboFqC2)
- Radio Receiver FrSky XM & XM+
   - [PBF Video Series](https://www.youtube.com/playlist?list=PLiYYhnH4BhI8bk2rrz2qRvx5cV4QEMZKU)
   - The SBUS signal is inverted, so make sure it is connected to a USART port that can re-invert the signal. In the case of MATEKF722-SE, USART port 2 is a good choice.

# Assembly Tips
- Make sure the orientation of the flight controller is such that the arrow printed on top of it points towards the drone's flight direction.
- Make sure that the ESC port numbers coincide with the motor numbers (as adjusted in the motor mixer settings). Otherwise you need to remap the motors later, which is described [here](Drone Assembly/Configuration with Betaflight and INAV).
<img src="/images/motor_mixer.png" width="300"> 

- Make sure the motors spin in the right direction. If not, instead of resoldering it, the direction can also be reversed using the [BLHeliSuite](https://oscarliang.com/blheli-32-overview/), a ESC firmware. A tutorial by Oscar Liang can be found [here](https://oscarliang.com/change-motor-spin-direction-quadcopter/)

# RC Setup: Taranis X7S
Adding AUX Channels:
- [PBF Video](https://www.youtube.com/watch?v=0nSxseyfBPk&list=PLiYYhnH4BhI-ot9OQ9djvRaacFHboFqC2&index=15)
- Don't do it the way Joshua Bardwell does. Instead do it according to the above PBF video:
   - First create an Input ("Input" page). Name it according to the function it has (e.g. Arm). Add the according switch as the "source".
   - On the "Mixes" page, create a new mix. Name it according to the Aux channel it's on (e.g A1). Add the according input as the "source".