Faraday's law is given by,

![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial%5Cboldsymbol%7BB%7D%7D%7B%5Cpartial%20t%7D%20=%20-%5Cboldsymbol%7B%5Cnabla%7D%5Ctimes%5Cboldsymbol%7BE%7D%20=%20-%5Cboldsymbol%7B%5Cnabla%7D%5Ctimes(%5Cboldsymbol%7Bv%7D%5Ctimes%5Cboldsymbol%7BB%7D))

where the last equality is true in ideal MHD. Taking divergence of the equation above we obtain,

![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial(%5Cboldsymbol%7B%5Cnabla%7D%5Ccdot%5Cboldsymbol%7BB%7D)%7D%7B%5Cpartial%20t%7D%20=%20-%5Cboldsymbol%7B%5Cnabla%7D%5Ccdot(%5Cboldsymbol%7B%5Cnabla%7D%5Ctimes(%5Cboldsymbol%7Bv%7D%5Ctimes%5Cboldsymbol%7BB%7D))%20=%200)

where the second equality is true because the divergence of the curl of a quantity is zero. This tells us that if we start of with a divergence-free magnetic field, it must continue to remain zero. In practice however, the HLL solver is diffusive and produces a non-zero divB. `iharm` employs the flux-interpolated constrained transport (CT) of [Toth 2000](https://doi.org/10.1006/jcph.2000.6519) to ensure divB reset to zero up to machine precision. Let's continue with this non-relativistic notation to understand the scheme. From the second equation above we see that maintaining divB to 0 is equivalent to replacing the magnetic fluxes as computed by the Riemann solver with ![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7B%5Cnabla%7D%5Ctimes(%5Cboldsymbol%7Bv%7D%5Ctimes%5Cboldsymbol%7BB%7D)) which ensures zero divergence.  `iharm` does this in two steps,

1. Compute the emf,

![equation](https://latex.codecogs.com/svg.image?%5COmega_%7Bi-1/2,j-1/2%7D%20=%20%5Cfrac%7B1%7D%7B4%7D%5CBig%5BF%5E%7BX1%7D_%7Bi,j%7D(B2)&plus;F%5E%7BX1%7D_%7Bi,j-1%7D(B2)-F%5E%7BX2%7D_%7Bi,j%7D(B1)-F%5E%7BX2%7D_%7Bi-1,j%7D(B1)%5CBig%5D)

where F<sup>Xi</sup><sub>i,j</sub>(Bj) denotes the HLL flux of Bj along Xi at zone (i,j). 

2. Reset the magnetic fluxes based on the corner-centered emf,

![equation](https://latex.codecogs.com/svg.image?F%5E%7BX1%7D_%7Bi,j%7D(B1)=0)

![equation](https://latex.codecogs.com/svg.image?F%5E%7BX1%7D_%7Bi,j%7D(B1)%20=%20%5Cfrac%7B1%7D%7B2%7D%5CBig%5B%5COmega_%7Bi-1/2,j-1/2%7D&plus;%5COmega_%7Bi-1/2,j&plus;1/2%7D%5CBig%5D)

![equation](https://latex.codecogs.com/svg.image?F%5E%7BX2%7D_%7Bi,j%7D(B2)=0)

![equation](https://latex.codecogs.com/svg.image?F%5E%7BX1%7D_%7Bi,j%7D(B1)%20=%20-%5Cfrac%7B1%7D%7B2%7D%5CBig%5B%5COmega_%7Bi-1/2,j-1/2%7D&plus;%5COmega_%7Bi&plus;1/2,j-1/2%7D%5CBig%5D)