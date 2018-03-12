The XOR experiment provides a useful validation of a NEAT implementation. Using Dr. Stanley's [original source code](http://nn.cs.utexas.edu/?neat-c) as a baseline, the following tables document EVO's performance relative to his. One thing to note: Stanley's implementation uses a separate bias node and connections to it whereas EVO uses a bias value for each node without separate connections. The hidden nodes column in the results below provides a more direct comparison between implementations.  

## Alteration to Dr. Stanley's code
Dr. Stanley's original code uses the `randfloat` function for creating new weights. By switching to his `gaussrand` function, the number of failures reduces greatly without a noticeable impact on genome size or evaluation count. Both versions are shown below in the results.

Here are the lines changed in genome.cpp:
```diff
1264c1264
< 			randnum=randposneg()*randfloat()*power*powermod;
---
> 			randnum=randposneg()*gaussrand()*power*powermod;
1773c1773
< 				newweight=randposneg()*randfloat()*1.0; //used to be 10.0
---
> 				newweight=randposneg()*gaussrand()*1.0; //used to be 10.0
```

## Method
For each implementation, I ran 10 trials of 1000 experiments. For each trial I calculated the number of failures and, for experiments where that found a solution, the mean number of nodes, enabled connections, and evaluations. Discarding the highest and lowest values, I then computed the median scores for each variable to use for comparison. 

## Results
Implementation|Failures per 1000|Nodes|Connections|Evaluations|Hidden Nodes
-|-|-|-|-|-
stanley-basline|36.5|6.8|10.9|5566.4|2.8
stanley-gauss|12.8|6.9|11.0|5557.0|2.9
evo-baseline|1.8|5.8|9.5|2645.1|2.8
evo-novelty|1.1|5.8|9.4|2610.0|2.8
evo-relu|0.0|5.0|7.2|1535.9|2.0
evo-relu-novelty|0.0|5.4|8.1|1445.7|2.4

EVO produces networks roughly on par in complexity with Dr. Stanley's code with the `gaussrand` modification, but with fewer failures and approximately half the evaluations. EVO does contain enhancements not found in Dr. Stanley's implementation (such as self-adjusting compatibility threshold for speciation as described in the [NEAT Software FAQ](http://www.cs.ucf.edu/~kstanley/neat.html#FAQ1)) as well as different methods for fitness comparison, parent selection, etc. so these numbers are not apples to apples. 

UPDATE 2018-03-04: Implemented novelty search and added the XOR results. Interestingly, novelty search had fewer failures than fitness-based searching. Also, as other changes and fixes have been applied to EVO, I updated the evo-baseline values to reflect the current state of the library. 

UPDATE 2018-03-12: Tried using ReLU activation instead of steepened sigmoid. Both the regular and novelty tests produced 0 failures for each run. The novelty version executed in fewer iterations but at the expense of slightly higher complexity. ReLU, overall, seems to produce solutions with small networks in fewer iterations that steepened-sigmoid.

## Raw data
Description|Runs|Failures|Mean Nodes|Mean Conns|Mean Evals|Mean Hidden
-|-|-|-|-|-|-
evo-baseline|1000|0|5.8|9.4|2606.5|2.8
evo-baseline|1000|1|5.8|9.5|2680.8|2.8
evo-baseline|1000|1|5.9|9.6|2656.9|2.9
evo-baseline|1000|1|5.9|9.5|2618.0|2.9
evo-baseline|1000|2|5.8|9.5|2646.9|2.8
evo-baseline|1000|2|5.8|9.5|2597.9|2.8
evo-baseline|1000|2|5.8|9.6|2709.7|2.8
evo-baseline|1000|2|5.9|9.5|2645.2|2.9
evo-baseline|1000|3|5.7|9.1|2501.1|2.7
evo-baseline|1000|3|5.9|9.7|2708.6|2.9
evo-novelty|1000|0|5.8|9.3|2568.0|2.8
evo-novelty|1000|0|5.8|9.3|2538.6|2.8
evo-novelty|1000|0|5.8|9.5|2624.6|2.8
evo-novelty|1000|0|5.8|9.4|2621.0|2.8
evo-novelty|1000|1|5.8|9.4|2603.7|2.8
evo-novelty|1000|1|5.9|9.5|2610.9|2.9
evo-novelty|1000|2|5.8|9.4|2631.3|2.8
evo-novelty|1000|2|5.8|9.5|2633.3|2.8
evo-novelty|1000|3|5.8|9.3|2594.3|2.8
evo-novelty|1000|3|5.8|9.4|2626.1|2.8
evo-relu|1000|0|5.0|7.1|1492.6|2.0
evo-relu|1000|0|5.0|7.1|1512.1|2.0
evo-relu|1000|0|5.0|7.2|1545.0|2.0
evo-relu|1000|0|5.0|7.2|1526.1|2.0
evo-relu|1000|0|5.0|7.2|1576.0|2.0
evo-relu|1000|0|5.0|7.2|1531.2|2.0
evo-relu|1000|0|5.0|7.2|1542.0|2.0
evo-relu|1000|0|5.1|7.2|1540.0|2.1
evo-relu|1000|0|5.1|7.3|1550.3|2.1
evo-relu|1000|0|5.1|7.3|1540.5|2.1
evo-relu-novelty|1000|0|5.3|7.9|1405.9|2.3
evo-relu-novelty|1000|0|5.3|8.0|1442.0|2.3
evo-relu-novelty|1000|0|5.3|8.0|1423.5|2.3
evo-relu-novelty|1000|0|5.4|8.1|1472.1|2.4
evo-relu-novelty|1000|0|5.4|8.1|1437.1|2.4
evo-relu-novelty|1000|0|5.4|8.1|1442.9|2.4
evo-relu-novelty|1000|0|5.4|8.2|1448.1|2.4
evo-relu-novelty|1000|0|5.4|8.2|1469.7|2.4
evo-relu-novelty|1000|0|5.4|8.2|1464.8|2.4
evo-relu-novelty|1000|0|5.4|8.2|1437.7|2.4
stanley-baseline|1000|26|6.8|10.9|5501.4|2.8
stanley-baseline|1000|26|6.8|10.9|5585.7|2.8
stanley-baseline|1000|34|6.8|10.9|5547.1|2.8
stanley-baseline|1000|34|6.8|10.8|5697.1|2.8
stanley-baseline|1000|35|6.8|10.7|5532.3|2.8
stanley-baseline|1000|38|6.8|10.9|5546.1|2.8
stanley-baseline|1000|38|6.8|11.0|5744.4|2.8
stanley-baseline|1000|41|6.7|10.6|5598.8|2.7
stanley-baseline|1000|45|6.8|10.9|5618.7|2.8
stanley-baseline|1000|50|6.8|10.7|5461.9|2.8
stanley-gauss|1000|8|6.9|11.0|5533.3|2.9
stanley-gauss|1000|8|6.9|11.1|5535.8|2.9
stanley-gauss|1000|9|6.9|11.2|5699.0|2.9
stanley-gauss|1000|12|6.9|11.0|5553.7|2.9
stanley-gauss|1000|12|6.9|11.0|5610.8|2.9
stanley-gauss|1000|14|6.9|11.1|5628.5|2.9
stanley-gauss|1000|15|6.9|10.9|5509.9|2.9
stanley-gauss|1000|16|6.8|10.9|5523.7|2.8
stanley-gauss|1000|16|6.9|11.0|5560.3|2.9
stanley-gauss|1000|17|6.9|11.2|5729.6|2.9