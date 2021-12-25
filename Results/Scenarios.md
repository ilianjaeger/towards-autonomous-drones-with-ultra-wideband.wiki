# Accuracy evaluation & uncertainty quantification

## Experimental setup
In order to evaluate the accuracy of the localization algorithm, I will focus on six specific ranging scenarios. The scenarios are depicted below. The positions of the sensor node are on a circle around the middle of the triangle flown by the drone. The positions are always 60 degrees apart.  

<img src="/images/scenarios_1_to_6.png" width="800">  

- The scenarios are chosen such that the drone flies a equilateral triangle with a side length of 1.6 meter.
- For scenarios 1 to 3 node is positioned 2.5 meters away from the two nearest waypoints.
- For scenarios 1 to 3 the alpha angle is approximately 40 degrees.  

## Data acquisiton
- At each waypoint 500 **ranging measurements** are taken, which results in 1500 ranging measurements per scenario.
- The **ground truth position** of the drone and the node are captured by the VICON system
- The drone's **estimated position** is logged over UWB

## Simulation
- Simulate trilateration algorithm in Python with acquired data
- Difference to Monte Carlo simulation: Instead of modeling the error of the input variables we use real measurement data
- This tackles the problem of the very complex ranging error distribution (depending on angle/orientation & distance)

## Evaluation
1. Evaluate the influence of ranging error and position error on the localization error.
   - Simulate with ground truth position data (perfect drone)
   - Simulate with ground truth ranging distances (perfect ranging)
   - Simulate with ground truth ranging and position data in order to determine the epistemic error (how good can it get?)
2. Evaluate the improvement of the overall accuracy by taking multiple ranging measurements per waypoint and taking the mean.
   - Simulate the algorithm with different 'batch sizes' (number of measurements / waypoint)
   - Characterize localization error w.r.t. ranging error (batch size)
   - Find optimal number of measurements per waypoint

# Results
First, the averaged results over all six scenarios are considered. Further below, the graphs for all the specific scenarios can be seen.

## The influence of ranging & position error onto localization accuracy
From the three tables below one can see that the influence of the position error is bigger than the one of the ranging error. The errors are in centimeters.

<table>
<tr>
<th> no ground truth data </th>
<th> ground truth position </th>
<th> ground truth distance </th>
</tr>
<tr>
<td>

Scenario | 1 | 2 | 3 | 4 | 5 | 6
----- | ------ | ------ | ------ | ------ | ------ | ------
Max	| 58.9 | 46.3 | 42.8 | 61.8 | 38.9 | 69.5
75%-ile | 25.3 | 31.4 | 25.2 | 27.4 | 23.0 | 67.4
Median  | 19.0 | 26.9 | 20.0 | 20.2 | 20.6 | 55.7
25%-ile | 12.8 | 21.8 | 14.8 | 14.7 | 18.6 | 46.4
Min 	| 0.2 | 7.7 | 3.2 | 1.9 | 7.4 | 35.3
Mean	| 19.7 | 26.7 | 20.7 | 21.7 | 21.2 | 57.2

</td>
<td>

Scenario | 1 | 2 | 3 | 4 | 5 | 6
----- | ------ | ------ | ------ | ------ | ------ | ------
Max	| 70.4 | 26.3 | 32.3 | 24.5 | 23.6 | 21.3
75%-ile | 42.6 | 13.8 | 11.7 | 9.2 | 10.1 | 10.8
Median  | 35.4 | 9.8 | 7.6 | 5.9 | 5.7 | 7.3
25%-ile | 28.7 | 7.0 | 4.3 | 3.7 | 3.0 | 5.0
Min 	| 7.9 | 1.2 | 0.1 | 0.2 | 0.2 | 0.5
Mean	| 35.2 | 10.8 | 8.5 | 6.8 | 6.9 | 8.2

</td>
<td>

Scenario | 1 | 2 | 3 | 4 | 5 | 6
----- | ------ | ------ | ------ | ------ | ------ | ------
Max	| 43.8 | 43.7 | 51.8 | 43.6 | 34.8 | 69.9
75%-ile | 38.1 | 21.0 | 32.6 | 22.7 | 20.7 | 56.8
Median  | 36.1 | 16.0 | 26.8 | 16.9 | 19.7 | 56.0
25%-ile | 32.4 | 10.4 | 21.6 | 13.5 | 18.3 | 47.4
Min 	| 24.2 | 0.1 | 6.1 | 4.7 | 8.9 | 36.4
Mean	| 35.0 | 16.3 | 27.3 | 18.5 | 20.0 | 54.9

</td>
</tr>
</table>

## Mean data over all six scenarios (without and with ground truth position)
The plots below show how the localization error behaves with increasing number of measurements per waypoint. As the drone position error has a bigger impact on the overall error, the second plot shows better how more measurement improve the localization accuracy. However, the improvement is only of some few centimeters, showing again that the ranging procedure is already quite precise.

<img src="/images/results/mean_error_scenarios_123456__400.svg" width="500" alt="Estimated position">
<img src="/images/results/mean_error_scenarios_123456_gt_pos_400.svg" width="500" alt="Estimated position">

## Results of individual scenarios
In this section, the influence of the ranging error onto the overall error is examined for each scenario separately. Again it can be seen that no big increase in accuracy can be achieved by minimizing the ranging error. Also it can again be seen that using ground truth position data improves the accuracy enormously.

### Observations
1. For all scenarios but the first one the overall accuracy increases when the drone's position error is eliminated. 
2. The error doesn't always decrease with increasing number of measurements per waypoint.
3. When considering the ground truth simulatoions, the error could on average only be decreased by 1.5 cm.

### Conclusions
1. Indeed, the strange results in scenario 1 this just seem to be "bad luck". In general, having better position data results in a smaller error.
2. The ranging error doesn't have such a big influence on the localization error.

### Scenario 1 with estimated position
<img src="/images/results/scenario_1__500_2d.svg" width="300">  
<img src="/images/results/scenario_1__500_error.svg" width="300">  
<img src="/images/results/scenario_1__10_error.svg" width="300">  

### Scenario 1 with ground truth position
<img src="/images/results/scenario_1_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_1_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_1_gt_pos_10_error.svg" width="300">  

### Scenario 2 with estimated position
<img src="/images/results/scenario_2__500_2d.svg" width="300">  
<img src="/images/results/scenario_2__500_error.svg" width="300">  
<img src="/images/results/scenario_2__10_error.svg" width="300">  

### Scenario 2 with ground truth position
<img src="/images/results/scenario_2_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_2_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_2_gt_pos_10_error.svg" width="300">  

### Scenario 3 with estimated position
<img src="/images/results/scenario_3__500_2d.svg" width="300">  
<img src="/images/results/scenario_3__500_error.svg" width="300">  
<img src="/images/results/scenario_3__10_error.svg" width="300">  

### Scenario 3 with ground truth position
<img src="/images/results/scenario_3_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_3_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_3_gt_pos_10_error.svg" width="300">  

### Scenario 4 with estimated position
<img src="/images/results/scenario_4__500_2d.svg" width="300">  
<img src="/images/results/scenario_4__500_error.svg" width="300">  
<img src="/images/results/scenario_4__10_error.svg" width="300">  

### Scenario 4 with ground truth position
<img src="/images/results/scenario_4_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_4_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_4_gt_pos_10_error.svg" width="300">  

### Scenario 5 with estimated position
<img src="/images/results/scenario_5__500_2d.svg" width="300">  
<img src="/images/results/scenario_5__500_error.svg" width="300">  
<img src="/images/results/scenario_5__10_error.svg" width="300">  

### Scenario 5 with ground truth position
<img src="/images/results/scenario_5_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_5_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_5_gt_pos_10_error.svg" width="300">  

### Scenario 6 with estimated position
<img src="/images/results/scenario_6__500_2d.svg" width="300">  
<img src="/images/results/scenario_6__500_error.svg" width="300">  
<img src="/images/results/scenario_6__10_error.svg" width="300">  

### Scenario 6 with ground truth position
<img src="/images/results/scenario_6_gt_pos_500_2d.svg" width="300">  
<img src="/images/results/scenario_6_gt_pos_500_error.svg" width="300">  
<img src="/images/results/scenario_6_gt_pos_10_error.svg" width="300">  

