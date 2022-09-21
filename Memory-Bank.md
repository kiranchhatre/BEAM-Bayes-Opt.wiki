Understanding the memory bank format
------

This memory bank stores all the necessary information after every BEAM iteration. The data is stored in a CSV file with a unique name following a certain labeling format. Each file is labeled by the following format `1_92.24665926645294.csv` where the value before the hyphen is the iteration number and the value after the hyphen is the L1 norm value for that BEAM iteration. 

Each file contains the following data:

iterations | bike | car | cav | drive_transit | ride_hail | ride_hail_pooled | ride_hail_transit | walk | walk_transit
--- | --- | --- | --- | --- | --- | --- | --- | --- | ---
intercepts_now | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0
benchmark | 0.0 | 64.85671191553543 | 0.0 | 5.982905982905981 | 5.22875816993464 | 5.027652086475616 | 5.982905982905981 | 6.938159879336348 | 5.982905982905981
modeshare_now | 36.66426878808395 | 47.59224779959377 | 5.517941773865943 | 0.5585646580907244 | 0.021157752200406228 | 8.968771157752201 | 0.0 | 0.5204807041299933 | 0.1565673662830061
L1 | -36.66426878808395 | 17.264464115941657 | -5.517941773865943 | 5.4243413248152565 | 5.207600417734233 | -3.941119071276585 | 5.982905982905981 | 6.417679175206355 | 5.826338616622975
L1_rank | 1.0 | 2.0 | 6.0 | 7.0 | 8.0 | 9.0 | 4.0 | 3.0 | 5.0
Positive_Directionality | 0.0 | 1.0 | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0