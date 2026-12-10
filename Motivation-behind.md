Using a 2D histogram for colocalization analysis is nothing new.   
But I was struggling with existing tools, since most of them work with linear histograms.   

This is ok, but a lot of fluorescence microscopy data scatter plots do not "look good" on a linear scale.  
People from cytofluorimetry know that all their scatter plots are usually using log/log scale.  

Why?
In general, a lot of biological processes are defined by multiplicative cascades   
or proportional growth.   
For example, "final" protein concentration is a multi-step kinetic process:   
first reaction is translation, then folding, then diffusion, etc.  
The rate of each step often depends on the rate/proportion of reagents at the previous stage,  
which leads to a [lognormal distribution](https://en.wikipedia.org/wiki/Log-normal_distribution) of the final product    

As a result, their output (protein concentration, fluorescence intensity) usually  
is not linearly additive (Gaussian normal), but rather log-normal (or gamma) distributed.   
So on a linear scale it is hard to see individual components,   
but using a log scale provides much better insight.  
 
Therefore, first I wrote a macro to build a 2D scatter plot for two XY images   
and explained motivation/examples in this [image.sc post](https://forum.image.sc/t/cytofluorogram-for-multichannel-colocalization-in-logarithmic-axes/117371) (I recommend reading it).   
One important thing is that we need to calculate a logarithm of the raw value before building a histogram,   
rather than make a log of the linear histogram (see examples [here](https://forum.image.sc/t/cytofluorogram-for-multichannel-colocalization-in-logarithmic-axes/117371/4?u=ekatrukha)).   

But then we needed to extend this approach for 3D and time-lapse LARGE data (therefore Big prefix),  
so macro was clearly not enough, and this plugin was born.