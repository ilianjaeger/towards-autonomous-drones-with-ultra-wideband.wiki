# Simulate Trilateration
When measurement data is gathered, it can be used for simulation. The data of scenarios 1 to 6 to which I refer in my thesis can be found on this repo in the [measurements](https://gitlab.ethz.ch/jaegeri/towards-autonomous-drones-with-ultra-wideband/-/tree/master/measurements) folder. In order to simulate, proceed as follows:
- Open the ```simulate.py``` script
- Set all the options (under 'metadata') to determine what to simulate
- The results will be saved in the [simulation results folder](https://gitlab.ethz.ch/jaegeri/towards-autonomous-drones-with-ultra-wideband/-/tree/master/simulation_results). There are four kinds of simulations resulting in four output .csv files: 
   - Measured data: ```errors_all_.csv```
   - GT Position: ```errors_all_gt_pos.csv```
   - GT Distance: ```errors_all_gt_dis.csv```
   - GT pos \& dis: ```errors_all_gt_all.csv```
- Those files contain the estimation errors in the following structure
<img src="/images/simulation_results_structure.svg" width="700"> 

# Plot
In order to generate plots from the simulated data, use the ```plot.py``` script. Again, set all the desired parameters in the script (what kind of plot?) and run. The resulting plots are saved to the [simulation_results/date/plots/](https://gitlab.ethz.ch/jaegeri/towards-autonomous-drones-with-ultra-wideband/-/tree/master/simulation_results/2021-03-31/example_plots) folder if. Figures of the flight trajectory of the drone must be generated with the ```simulate.py``` script (by setting ```save_plots=True```). They are saved in the "measurements/scenario_X/plots/date" folder.