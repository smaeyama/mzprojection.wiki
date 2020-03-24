Welcome to the mzprojection wiki!

### How to use the source code ###
Under construction. For now, please see README.txt in fortran/ or python/.  

***Brief explanation***  
(i) Users prepare ensembles of the analyzed time-series data <img src="https://latex.codecogs.com/gif.latex?f(t)^i" alt="f(t)^i" /> and the variable of interest <img src="https://latex.codecogs.com/gif.latex?u(t)^i" alt="u(t)^i" /> in a prescribed format (*nperiod* points in time range, and *nsample* points in ensambles).  
(ii) Call the subroutine in Fortran (or the function in Python). The projection of <img src="https://latex.codecogs.com/gif.latex?f(t)^i" alt="f(t)^i" /> on <img src="https://latex.codecogs.com/gif.latex?u(t)^i" alt="u(t)^i" /> is calculated as,  
  <img src="https://latex.codecogs.com/gif.latex?f(t)=\Omega&space;u(t)+s(t)+r(t)," alt="f(t)=\Omega u(t)+s(t)+r(t)," />  
  <img src="https://latex.codecogs.com/gif.latex?s(t)=-\int_0^t&space;\Gamma(t)&space;u(t-v)dv." alt="s(t)=-\int_0^t \Gamma(t) u(t-v)dv." />  
The Markov coefficient <img src="https://latex.codecogs.com/gif.latex?\Omega" alt="\Omega" />, the memory function <img src="https://latex.codecogs.com/gif.latex?\Gamma(t)" alt="\Gamma(t)" /> and the uncorrelated term <img src="https://latex.codecogs.com/gif.latex?r(t)" alt="r(t)" /> are obtained as outputs.

***NOTE***  
One may fail to obtain a proper projection in cases like:  
* Small *nperiod* - The time range of data is shorter than the memory time.
* Small *nsample* - The number of ensembles is too small to take a statistical average.  
(One would typically find symptoms, e.g., that the memory function does not decay in time, or the correlation <img src="https://latex.codecogs.com/gif.latex?\langle&space;r(t)u\rangle" alt="<r(t)u>" /> remains finite, etc.)  