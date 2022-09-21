The architecture can be summarized as follows:

<p align="center">
  <img src="https://github.com/kschhatre/beam-calibration/blob/master/img/beam_archi.png" width="800" align="center">
</p>

In the first stage of optimization, we explore the extent of the search space using **moving average gradient descent**, while in the second stage we take the best performing region as the starting point and find pseudo-optimal input parameters using the **Bayesian Optimization**.