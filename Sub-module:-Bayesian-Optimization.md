Sub Module 1: Parallel Bayesian Optimization and Successive Halving Method
------

This module takes the best performing region as the starting point and finds pseudo optimal input parameters. 
1. **Bayesian Optimization Block**

    + In this method, we convert the best performing input vector obtained from the 'Search Space Control method' to a suitable range for each travel mode. This range is the search space for the model to update the posterior distribution. 
    + We construct a prior as normal distribution that expresses the opinion of the 'mode choice model' before the experiment data is factored in.
    + To calculate the posterior distribution we select the input parameter for **each mode choice** such that the `x_new` (input parameter) is the max value returned from the ratio `l(x)/g(x)`.
    + This Bayesian estimate is used to compute the `y_new` (mode split) using `y_new = BEAM(x_new) + epsilon` 

 
<p align="center">
  <img src="https://github.com/kschhatre/beam-calibration/blob/master/img/BO.png" width="300" align="center">
</p>

2. **Successive Halving Block**

    +  This method formalizes hyperparameter optimization as a pure-exploration nonstochastic infinite-armed bandit problem where a predefined resource like iterations is allocated to randomly sampled configurations. 


    ```
    compute S_max from b_max, b_min, eta
            S_max = number of halvings
            Draw initial number of configs and number of iters
            run on initial budget eta^s * b_max
                Finite Horizon SH
                sort bad performing configs and reduce to eta^-1
                End Finite Horizon SH
    ```
where SH = Successive Halving, b = iteration budget, eta =  proportion of configurations discarded in each round of SH

3. This model can be summarized as follows:
<p align="center">
  <img src="https://github.com/kschhatre/beam-calibration/blob/master/img/model.png" width="300" align="center">
</p>


The `self_abort()` method is initialized to kill the subprocess if `y_new` for a particular worker is not withing the set threshold range for a predicted extrapolated results.