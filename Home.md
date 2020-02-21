Welcome to the mzprojection wiki!

### How to use the source code ###
Under construction. For now, please see README.txt in fortran/ or python/.  

***Brief explanation***  
(i) Users prepare ensembles of the analyzed time-series data <img src="https://latex.codecogs.com/gif.latex?f(t)^i" /> and the variable of interest <img src="https://latex.codecogs.com/gif.latex?u(t)^i" /> in a prescribed format.  
(ii) Call the subroutine in Fortran (or the function in Python). The projection of <img src="https://latex.codecogs.com/gif.latex?f(t)^i" /> on <img src="https://latex.codecogs.com/gif.latex?u(t)^i" /> is calculated as,  

<img src="https://latex.codecogs.com/gif.latex?f(t)=\Omega&space;u(t)+s(t)+r(t)" />  
<img src="https://latex.codecogs.com/gif.latex?s(t)=-\int_0^t&space;\Gamma(t)&space;u(t-v)dv" />  

where