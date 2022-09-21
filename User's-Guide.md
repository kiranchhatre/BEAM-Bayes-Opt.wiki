The BEAMPyOpt Recipe
------

This package has the following setup:
1. Finding a correlation
2. Computing gradient-based nudges
3. Defining the search space
4. Implementing a Bayesian Worker
5. Picking the right BEAMPyOpt hyperparameters

The above ingredients are executed in a distributed system in parallel. To find out more about the parallelization technique check out: [Parallelization and Multi-client Communication](https://github.com/kschhatre/beam-calibration/wiki/Parallelization-and-Multi-client-Communication). 

1. **Finding a correlation**  
BEAM is designed to execute scenarios based on different geographies. To come up with a package that is capable of addressing the demographical dissimilarity in different regions, this module computes a low fidelity approximation for an undefined scenario with an input vector with all zero values. The correlation module sets up a memory bank and calculates the most important metrics that will be consistently monitored throughout the optimization routine. These metrics involve:
    1. Which intercepts are currently being evaluated?
    2. What mode shares did the model output?
    3. How far are we from the benchmark values?
    4. Which mode share is farthest from the benchmark and which is closest?
    5. Should we increment or decrement the intercept to come closer to the benchmark?

2. **Computing gradient-based nudges**  
In the first parallel run, 7 more random intercepts are drawn by taking the directional correlation into account.  
Next 24 parallel runs are computed in a batch of 4 vectors each. Each vector in a batch uses 2 CSV files from the memory bank to compute the next vector of 8 input parameters using the following equation:  

![equation](https://latex.codecogs.com/gif.latex?%5E%7Btrial%7Dm_%7Bt&plus;1%7D%5E%7Bmode%7D%20%5Cleftarrow%20%5E%7Btrial%7Dm_%7Bt%7D%5E%7Bmode%7D%20&plus;%20relativeVariationFactor%5B%27mode%27%5D%20%5Ccdot%20%5E%7Btrial%7D%5Cleft%20%5B%20%5Cfrac%7B%5Cpartial%20%5Cell1%28B%29%7D%7B%5Cpartial%20m%7D%20%5Cright%20%5D_%7Bt%7D%5E%7Bmode%7D)  
<ul>For example to compute the 9<sup>th</sup> input vector, information from the 1_*.csv and 2_*.csv is used on the other hand, to compute the 13<sup>th</sup> input vector, information from the 5_*.csv and 6_*.csv is used and so on...  
</ul> 
 
***
Experimental Phase:  
In the succeeding substage, the nudge is computed with the following formula:  
![equation](https://latex.codecogs.com/gif.latex?%5E%7Bj%7Dv_%7B%5Cpartial%20m_%7Bt%7D%5E%7Bi%7D%7D%20%5Cleftarrow%20%5Cbeta%20%5Ccdot%20%5E%7Bj%7Dv_%7B%5Cpartial%20m_%7Bt-1%7D%5E%7Bi%7D%7D%20&plus;%20%281-%5Cbeta%20%29%5Ccdot%20%5E%7Bj%7D%5Cleft%20%5B%20%5Cfrac%7B%5Cpartial%20%5Cell1%28B%29%7D%7B%5Cpartial%20m%7D%20%5Cright%20%5D_%7Bt-1%7D%5E%7Bi%7D)  
![equation](https://latex.codecogs.com/gif.latex?%5E%7Bj%7Dm_%7Bt&plus;1%7D%5E%7Bi%7D%20%5Cleftarrow%20%5E%7Bj%7Dm_%7Bt%7D%5E%7Bi%7D%20-%20%5Calpha%20%5Ccdot%20%5E%7Bj%7Dv_%7B%5Cpartial%20m%5E%7Bi%7D_%7Bt%7D%7D)  
More information on this to come soon...
***

3. **Defining the search space**  
The vector that is ranked best in by the Search Space Control method is manually converted into a suitable range that can be inputted in the Bayesian optimizer. For example, if the `car` mode choice yielded optimum performance with respect to the benchmark at an intercept value of `52`, the converted range is `49.5 to 54.5` by adding and subtracting a small value of 2.5 to the intercept value.  
This information is updated in the file `beam-calibration/Bayesian-worker-optimizer/BeamWorker_1.py` in the `get_configspace()` method.

4. **Implementing a Bayesian Worker**   
The `BeamWorker()` class is responsible to evaluate a input parameter setting and returning the associated L1 norm that is minimized. The `compute()` method accepts the input vector and modifies the `beam.conf` file with associated config values and fires up a Beam proc.  
The `stop_iteration()` method extrapolates the Beam proc's performance at the end of the 3<sup>rd</sup> iteration to a predicted performance at 15<sup>th</sup> iteration and makes a decision whether or not to kill the Beam python process. 

5. **Picking the right BEAMPyOpt hyperparameters**  
Selecting meaningful BEAMPyOpt hyperparameters is an important step. The hyperparameters associated with the optimization algorithms are listed below:  
+ Bayesian Optimization
    + Iteration count: the iteration at which the extrapolation method is called to predict future performance.
    + Threshold: the expected difference between the predicted value at 15<sup>th</sup> below which the process will not be killed.
    + Hyperparameter Range Conversion: This value is subsequently added/ subtracted from the intercept value received from the Search Space Control method.
    + Nameserver Host IP address: where the python bookkeeping process and threads are initialized.
    + Number of parallel workers: 16 for m5a.24xlarge EC2
    + Budget: minimum (2) and maximum budget (12) for optimizing at low and high fidelity
+ Search Space Control
    + Number of initial random nudges: now is 8
    + Number of gradient-based nudges: now is 32 (total nudges = 8 + 32)
    + Number of parallel processes for gradient-based evaluations: now is 4
    + Momentum hyperparameter for moving-average gradient-based nudges (beta): now is 0.9
    + Nudge magnitude controlling parameter (alpha): now is 0.1
    + Number of stages for moving-average gradient-based optimization: now is 4 (testing...)

+ Independent Scripts:  
    + Directory location `beam-calibration/BOHB/hpbandster/core/`
        + `configselector.py`: This script returns sequentially labeled `Beam_*.conf` files to the `BeamWorker.py`. `Count.txt` is an external file that repeats the count for a given number of parallel workers, for example with 4 parallel workers the count will be 1 -> 2 -> 3 -> 4 -> 1 -> 2 .. and so on.
        + `thres_value.py` and `timer.txt` are more files that assist the included methods for the Bayesian Optimizer.
    + Directory location `/beam`
        + `runme.sh`: this file accepts the path of the `*.conf` file saved in the `instanceconfpath.txt` file and fires up BEAM through a shell script.

