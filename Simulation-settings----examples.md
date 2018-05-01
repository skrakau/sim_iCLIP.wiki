In the following we show some example simulation settings and their effect on the performance of different crosslink site detection strategies. 

## Effect of random noise

To add random noise, we subsample reads from the RNA-seq data with 

    samtools view -hb -s 0.01 rna-seq.R2.bam > random_noise.bam

where `-s` defines the subsample rate.
We simulated datasets with **a)** no noise, **b)** `-s 0.01` and **c)** `-s 0.05`, while using the default simulation setting without background binding.

<img src="https://github.com/skrakau/PureCLIP_data/blob/master/sim_iCLIP_figures/randomNoise.png" width="700">




## Effect of simulated background binding 

Then we additionally simulated background binding using different scaling factors (`-baf`) multiplied to the given background binding region scores (in [1,...,20]) in order to obtain the 'pull-down' rates. 
Note that such background binding regions are typically highly expressed and come with a high RNA-seq abundance.
Thus a 'pull-down' rate of 0.2 might create relatively strong background signals.

For the following results we used a `-baf` of **a)** 0.001, **b)** 0.005 and **c)** 0.01, while using the default background truncation rate (`-btr 0.6` together with `-otr 0.1`) and the default range of background crosslink sites (`-bcs 10`).

<img src="https://github.com/skrakau/PureCLIP_data/blob/master/sim_iCLIP_figures/bgnoise1.png" width="600">


Next, we again used a `-baf` of **a)** 0.001, **b)** 0.005 and **c)** 0.01, but this time we slightly reduced the crosslinking signal within the background regions. 
For this we decreased the background truncation rate to `-btr 0.5` (together with `-otr 0.2`) and increased the default range of background crosslink sites with `-bcs 15`.

<img src="https://github.com/skrakau/PureCLIP_data/blob/master/sim_iCLIP_figures/bgnoise2.png" width="600">


## Effect of binding affinity of target RBP

We simulated datasets with a target 'pull-down' rate (or binding affinity) `-ba` of **a)** 1.0, **b)** 0.75, **c)** 0.5 and **d)** 0.25 while simulating background binding with `-baf 0.005 -btr 0.5 -otr 0.2 -bcs 15`. 

<img src="https://github.com/skrakau/PureCLIP_data/blob/master/sim_iCLIP_figures/bindingAffinity.png" width="800">