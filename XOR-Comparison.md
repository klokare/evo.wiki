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
Stanley Baseline|36.5|6.8|10.9|5566.4|2.8
Stanley Gaussrand|13|6.9|11.0|5557.0|2.9
EVO baseline|1.5|5.9|9.7|2531.8|2.9

EVO produces networks roughly on par in complexity with Dr. Stanley's code with the `gaussrand` modification, but with fewer failures and approximately half the evaluations.

## Raw data
Description|Runs|Failures|Mean Nodes|Mean Conns|Mean Evals|Mean Hidden
-|-|-|-|-|-|-
EVO Baseline|1000|1|5.9|9.6|2544.0|2.9
EVO Baseline|1000|1|5.9|9.7|2495.7|2.9
EVO Baseline|1000|1|5.9|9.7|2559.4|2.9
EVO Baseline|1000|1|6.0|9.8|2550.7|3.0
EVO Baseline|1000|1|6.0|9.8|2576.8|3.0
EVO Baseline|1000|2|5.9|9.6|2453.5|2.9
EVO Baseline|1000|2|5.9|9.7|2533.4|2.9
EVO Baseline|1000|3|5.9|9.5|2505.0|2.9
EVO Baseline|1000|4|5.8|9.4|2488.0|2.8
EVO Baseline|1000|4|6.0|9.8|2530.3|3.0
Stanley Baseline|1000|26|6.8|10.9|5585.7|2.8
Stanley Baseline|1000|26|6.8|10.9|5501.4|2.8
Stanley Baseline|1000|34|6.8|10.8|5697.1|2.8
Stanley Baseline|1000|34|6.8|10.9|5547.1|2.8
Stanley Baseline|1000|35|6.8|10.7|5532.3|2.8
Stanley Baseline|1000|38|6.8|10.9|5546.1|2.8
Stanley Baseline|1000|38|6.8|11.0|5744.4|2.8
Stanley Baseline|1000|41|6.7|10.6|5598.8|2.7
Stanley Baseline|1000|45|6.8|10.9|5618.7|2.8
Stanley Baseline|1000|50|6.8|10.7|5461.9|2.8
Stanley Gauss|1000|8|6.9|11.0|5533.3|2.9
Stanley Gauss|1000|8|6.9|11.1|5535.8|2.9
Stanley Gauss|1000|9|6.9|11.2|5699.0|2.9
Stanley Gauss|1000|12|6.9|11.0|5610.8|2.9
Stanley Gauss|1000|12|6.9|11.0|5553.7|2.9
Stanley Gauss|1000|14|6.9|11.1|5628.5|2.9
Stanley Gauss|1000|15|6.9|10.9|5509.9|2.9
Stanley Gauss|1000|16|6.8|10.9|5523.7|2.8
Stanley Gauss|1000|16|6.9|11.0|5560.3|2.9
Stanley Gauss|1000|17|6.9|11.2|5729.6|2.9