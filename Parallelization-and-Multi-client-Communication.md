Parallelization and Multi-client Communication
------

This section explains the distributed computing method used in the BEAMPyOpt package.  

1. **Bayesian Optimizer**  
The `BeamOptimizer.py` initializes a python process and shuts down on a nameserver through the following method:
```python
import core.nameserver as hpns
NS = hpns.NameServer(run_id='BEAM', host='127.0.0.1', port=None)
NS.start()

    # Code

NS.shutdown()
```  
Each `BeamWorker` is initiated as an isolated thread in this python process. The number of concurrent runs reduces overtime when the budget specified in the BEAMPyOpt package reaches its end as demonstrated in the toy example below:  
<p align="center">
  <img src="https://github.com/kschhatre/beam-calibration/blob/master/img/no%20of%20runs.PNG" width="500" align="center">
</p>

2. **Search Space Control Method**  
In this method, for the basic gradient-based computed nudges the parallelization is according to the funnel pattern shown below.   
The first stage from `beam-calibration/search-space-control/parallelizer_1.py` fires 8 BEAM runs in the beginning as shown in the funnel diagram above. Followed by this, in each next stage, 4 BEAM runs are fired using the `fire_BEAM()` method from `beam-calibration/search-space-control/worker_1.py` module. In addition to this, 1 process is additionally fired using the `bookkeep()` method to maintain the Memory Bank as specified [here](https://github.com/kschhatre/beam-calibration/wiki/Memory-Bank). Therefore total of 5 parallel processes are fired for each stage in this method using `multiprocessing` python package. 
<p align="center">
  <img src="https://github.com/kschhatre/beam-calibration/blob/master/img/UntitledDiagram.png" width="220" align="center">
</p>    
<ul>
The race condition between the <code>parallelizer.py</code> (executing BEAM) and the <code>worker_1.py</code> (modifying conf files per run) is maintained by reading/ writing in two external files <code>writecue.txt</code> and <code>firecue.txt</code> stored in the <code>/beam/</code> repository. This is to be improved by setting up <a href="https://zeromq.org/languages/python/)">python zmq</a> package.
</ul>



