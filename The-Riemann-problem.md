## Reconstruction

In order to solve the local Riemann problem at the zone faces, one needs the value of the primitives at said zone faces. For a cell-centered scheme this means _reconstructing_ the left and right states from their cell-centered values. In Godunov's original formulation he considered a piecewise constant distribution. However, this would make the scheme first order accurate. To maintain second order accuracy, a higher order reconstruction scheme must be employed. The options available in `iharm` currently are (i) piecewise linear reconstruction with monotonised central-difference limiter (MC) (ii) piecewise parabolic method (PPM) and (iii) weighted essentially non-oscillatory (WENO). The details of each reconstruction scheme are beyond the scope of this wiki but one can read more it [here](http://bender.astro.sunysb.edu/hydro_by_example/CompHydroTutorial.pdf) and [here](https://link.springer.com/article/10.1007/s10714-014-1839-3#citeas).
`reconstruction` in [reconstruction.c](https://github.com/vedantdhruv96/iharm2d_v4/blob/main/core/reconstruction.c) takes care of zone-interface reconstruction for all primitives.

## Flux calculation

Having reconstructed the left and right states at the zone interface, we need to use these to compute the flux. `iharm` uses a HLL Riemann solver (cf. [Harten, Lax and van Leer](https://epubs.siam.org/doi/10.1137/1025002)) which assumes a Riemann solution consisting of the fastest and slowest moving waves. In our problem, these are the two fast magnetosonic waves. The wave speeds are computed for the left state (`cmaxL` and `cminL`) and right state (`cmaxR` and `cminR`) by `mhd_vchar` along the direction that we are computing the flux. The maximum left-propagating wave speed and minimum right-propagating wave speeds are computed (`cmax` and `cmin` respectively) like ![equation](https://latex.codecogs.com/svg.image?c_%7Bmax%7D%5Cequiv%5Ctextrm%7Bmax%20%7D(c_%7BmaxL%7D,c_%7BmaxR%7D,0)) and ![equation](https://latex.codecogs.com/svg.image?c_%7Bmin%7D%5Cequiv-%5Ctextrm%7Bmin%20%7D(c_%7BminL%7D,c_%7BminR%7D,0)). The flux can then be computed like,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BF%7D%20=%20%5Cfrac%7Bc_%7Bmin%7D%5Cboldsymbol%7BF%7D_R&plus;c_%7Bmax%7D%5Cboldsymbol%7BF%7D_L-c_%7Bmin%7Dc_%7Bmax%7D(%5Cboldsymbol%7BU%7D_R-%5Cboldsymbol%7BU%7D_L)%7D%7Bc_%7Bmax%7D&plus;c_%7Bmin%7D%7D).

`iharm` currently computes a simplified form of the HLL flux, the local Lax-Friedrichs flux which utilizes only one wave speed in its final expression for the flux,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BF%7D%20=%20%5Cfrac%7B1%7D%7B2%7D(%5Cboldsymbol%7BF%7D_L&plus;%5Cboldsymbol%7BF%7D_R)-%5Cfrac%7B1%7D%7B2%7Dc_%7Btop%7D(%5Cboldsymbol%7BU%7D_R-%5Cboldsymbol%7BU%7D_L)),

where c<sub>top</sub>=max(c<sub>max</sub>, c<sub>min</sub>).