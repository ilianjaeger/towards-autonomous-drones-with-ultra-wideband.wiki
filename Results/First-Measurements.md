# Measurements

## 2021/02/05

### Experiment 0
- Node pos: (2359.606, -812.066, 88.866)
- drone: logged no position data
- vicon: logged drone
- drone behaviour:
<img src="/images/results/2021_02_05/exp0_2d.svg" width="400">
<img src="/images/results/2021_02_05/exp0_3d.svg" width="400">

### Experiment 1
- Node pos: (2361.389, -8127.262, 88.022)
- drone: didn't log 3rd measurement
- vicon: logged drone + node
- drone behaviour:
<img src="/images/results/2021_02_05/exp1_2d.svg" width="400">
<img src="/images/results/2021_02_05/exp1_3d.svg" width="400">

### Experiment 2
- node pos: same
- drone: logged all
- vicon: logged node pos too
- drone behaviour: flew quite unstable
<img src="/images/results/2021_02_05/exp2_2d.svg" width="400">
<img src="/images/results/2021_02_05/exp2_3d.svg" width="400">

- red: ground truth position of drone & uwb node
- blue: drone's estimated position of itself & uwb node
- green, yellow, purple: 1st,2nd,3rd ranging measurements

### Experiment 3
- node pos: (-179, -1498, 80)
- drone: logged already a bit before flight - has to be deleted
- vicon: -
- drone behaviour: perfect localization

### Experiment 4
- same node pos
- drone: logged all
- vicon: logged drone
- drone behaviour: went off into wrong direction
<img src="/images/results/2021_02_05/exp4_2d.svg" width="400">
<img src="/images/results/2021_02_05/exp4_3d.svg" width="400">

### Experiment 5
- node pos: (-98, -1542, 79)
- drone: logged all
- vicon: logged drone
- drone behaviour: went off into wrong direction
<img src="/images/results/2021_02_05/exp5_2d.svg" width="400">
<img src="/images/results/2021_02_05/exp5_3d.svg" width="400">

### Observations
- ~~UWB ranging measurements always yield too large distances~~
- Drone flies faster/further than it thinks (factor 1.1 - 1.2)
- in x direction the drone seems to have a little drift backwards (negative x direction)

## 2021_02_10
Quadrants: \
|2|1| \
|3|4|

### Experiment 0
- node in quadrant 2
- drone: estimated node pos not logged
- vicon: logged all
- drone behaviour: stable & correctly localized

### Experiment 1 (don't log p_init from now on)
- node in quadrant 3
- logged all
- drone behaviour: z axis less stable, took a long time before 2nd measurement
<img src="/images/results/exp1_2d.svg" width="400">
<img src="/images/results/exp1_3d.svg" width="400">

### Experiment 2
- node in quadrant 4
- drone: logged all
- vicon: didn't log node position
- drone behaviour: stable & quick, correctly localized
<img src="/images/results/exp2_2d.svg" width="400">
<img src="/images/results/exp2_3d.svg" width="400">

### Experiment 3
- node in quadrant 1
- logged all
- drone behaviour: went off in wrong direction (quadrant 2)
**Technical observation: responder doesn't seem to respond after restart**
<img src="/images/results/exp3_2d.svg" width="400">
<img src="/images/results/exp3_3d.svg" width="400">

## Experiment 4 (repeat 3)
- quadrant 1
- 1st try didn't range 1st time, although responder wasn't reset
- 2nd try as well - reset responder
- 3rd try: worked, but took long at 2nd measurement
- drone: didn't log node pos
- drone behaviour: z axis unstable, localization correct

## Experiment 5 (repeat 3)
- quadrant 1
- 1st try didn't range 1st time, responder wasn't reset
- 2nd try worked
- drone: logged all
- drone behaviour: z axis a bit unstable
<img src="/images/results/exp5_2d.svg" width="400">
<img src="/images/results/exp5_3d.svg" width="400">

## Experiment 6
- on positive (vicon) x-axis (in front of drone)
- 1st try didn't range 1st time, although responder wasn't reset
- drone: logged all
- drone behaviour: z axis extremely unstable, localization correct
- instability caused by battery? =>change battery
<img src="/images/results/exp6_2d.svg" width="400">
<img src="/images/results/exp6_3d.svg" width="400">

## Experiment 7
- _change battery from 3300mAh to 2600mAh one_
- on positive (vion) y-axis (left from drone)
- drone: logged all
- drone behaviour: perfectly stable! correct localization
<img src="/images/results/exp7_2d.svg" width="400">
<img src="/images/results/exp7_3d.svg" width="400">

## Experiment 8
- on negative y axis (right from drone)
- drone:logged all
- drone behaviour: perfectly stable again, correct localization
<img src="/images/results/exp8_2d.svg" width="400">
<img src="/images/results/exp8_3d.svg" width="400">

## Experiment 9
- on negative x axis (behind drone)
- logged all
- perfect again, problem seemed to be the battery (maybe too heavy?)
<img src="/images/results/exp9_2d.svg" width="400">
<img src="/images/results/exp9_3d.svg" width="400">

## Experiment 10
- quadrant 1
- test: reset responder
- perfect again
<img src="/images/results/exp10_2d.svg" width="400">
<img src="/images/results/exp10_3d.svg" width="400">

## Experiment 11
- inside the triangle
- 1st try didn't range 1st time, although responder wasn't reset
- 2nd try didn't range 1st time, although responder wasn't reset
- battery voltage: 11.95 V - doesn't seem to be the problem...
- 3rd try success
- logged all
<img src="/images/results/exp11_2d.svg" width="400">
<img src="/images/results/exp11_3d.svg" width="400">

## Experiment 12
- quadrant 2 (appx. collinear with waypoint 2 and 3)
- perfect, logged all
<img src="/images/results/exp12_2d.svg" width="400">
<img src="/images/results/exp12_3d.svg" width="400">

## Experiment 13
- quadrant 4
- 1st try didn't range 1st time, although responder wasn't reset
- drone: didn't log result
- drone behaviour: 2nd try: drone ranged at 1st waypoint but either didn't receive report message or initiator didn't forward it to fc. Ranged again, then everything worked fine.

## Experiment 14 (repeat 13)
- quadrant 4
- logged all
- drone behaviour: went off in wrong direction (quadrant 2)
<img src="/images/results/exp14_2d.svg" width="400">
<img src="/images/results/exp14_3d.svg" width="400">

## Experiment 15 (repeat 13)
- quadrant 4
- perfect, logged all
<img src="/images/results/exp15_2d.svg" width="400">
<img src="/images/results/exp15_3d.svg" width="400">

## Experiment 16
- change PID values to recommended values (why were they reset?!?)
- Until now:
```
get nav_mc_vel_z_p = 100
get nav_mc_vel_z_i = 50
get nav_mc_vel_z_d = 10
get nav_mc_pos_xy_p = 65
get nav_mc_vel_xy_p = 40
get nav_mc_vel_xy_i = 15
get nav_mc_vel_xy_d = 100
```
- From now on:
```
set nav_mc_vel_z_p = 150
set nav_mc_vel_z_i = 250
set nav_mc_vel_z_d = 25
set nav_mc_pos_xy_p = 80
set nav_mc_vel_xy_p = 50
set nav_mc_vel_xy_i = 40
set nav_mc_vel_xy_d = 60
```
- quadrant 2
- 1st try didn't range 1st time => initiator initialized when fc entered boxuser1
- vicon: didn't log node -> was at appx. (2870,2500,80)
- drone: logged all
- behaviour: node was destroyed
- realization: **for the plots the node has to be moved into drone's coordinate system!!!**
<img src="/images/results/exp16_2d.svg" width="400">
<img src="/images/results/exp16_3d.svg" width="400">

# Measurement of different scenarios

## 2021-02-17 - SCENARIO 1
Gather multiple measurements per waypoint

### Experiment 0
- 17,ilian_uwb_node,-3.53,-2366.85,75.08
- success!

### Experiment 1
- 3rd waypoint only up to 266

## 2021-03-03

### SCENARIO 2
- Node position is set
- Done

### SCENARIO 5
- Scenario 2 with rotated coordinate system
- Done

### SCENARIO 4
- Scenario 1 with rotated coordinate system
- Done

### SCENARIO 3
- Scenario 6 with rotated coordinate system



