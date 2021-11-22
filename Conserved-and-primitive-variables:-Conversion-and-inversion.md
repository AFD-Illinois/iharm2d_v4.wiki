## Conserved and primitive variables

Conserved variables are first discussed in [this section](https://github.com/vedantdhruv96/iharm2d_v4/wiki/Formulations-of-hyperbolic-PDEs-and-Godunov's-scheme#conservative-formulation). For the equations of ideal GRMHD the conserved variables vector is,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BU%7D%5Cequiv%5Csqrt%7B-g%7D(%5Crho%20u%5Et,%20T%5Et_t,%20T%5Et_i,%20B%5Ei)).

In addition to these, fluid codes define an additional vector of variables called _primitives_ (**P**). These variables have the following advantages,

* Facilitate computing the interface states via reconstruction and consequently the fluxes. 
* Facilitate computing the fluid source terms (since it involves computing the components of the stress-energy tensor)
* Can be physically better understood.

The primitive variables vector is,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BP%7D%5Cequiv(%5Crho,%20u,%20%5Ctilde%7Bu%7D%5Ei,%20B%5Ei)).

where ![equation](https://latex.codecogs.com/svg.image?%5Ctilde%7Bu%7D%5Ei%20=%20%5Cgamma%20v%5Ei). v<sup>i</sup> is defined [here](https://github.com/vedantdhruv96/iharm2d_v4/wiki/Spacetime,-geometry-and-the-grid#31-decomposition-of-spacetime). This was done to increase numerical stability.

## Primitives ---> conserved variables (conversion)

The conserved variables are analytic functions of the primitives and can be computed exactly. This is done in two steps,

1. The fluid four velocity (u<sup>µ</sup>) and magnetic induction vector (b<sup>µ</sup>) are computed from the primitives.

![equation](https://latex.codecogs.com/svg.image?u%5Et%20=%20%5Cgamma/%5Calpha),

![equation](https://latex.codecogs.com/svg.image?u%5Ei%20=%20%5Ctilde%7Bu%7D%5Ei-%5Cgamma%5Cbeta%5E%7Bi%7D/%5Calpha),

![equation](https://latex.codecogs.com/svg.image?b%5Et%20=%20B%5Eiu_i),

![equation](https://latex.codecogs.com/svg.image?b%5Ei%20=%20(B%5Ei&plus;b%5Etu%5Ei)/u%5Et),

where Equations (1) and (2) are true because the fluid four velocity is measured w.r.t. a normal observer. Equation (3) is from the [definition of b<sup>µ</sup>](https://github.com/vedantdhruv96/iharm2d_v4/wiki/A-GRMHD-primer), while Equation (4) can be derived from ![equation](https://latex.codecogs.com/svg.image?%5E%7B%5Cstar%7DF%5E%7B%5Cmu%5Cnu%7D%20=%20b%5E%7B%5Cmu%7Du%5E%7B%5Cnu%7D%20-%20b%5E%7B%5Cnu%7Du%5E%7B%5Cmu%7D), which is true in the ideal MHD limit. The function `get_state_vec` found in [phys.c](https://github.com/vedantdhruv96/iharm2d_v4/blob/main/core/phys.c) computes the four vectors.

2. The components of the stress-energy tensor are calculated from the primitives and the four vectors. The conserved variables are evaluated from these.

## Conserved variables ---> primitives (inversion)

The matter conserved variables are nonlinear functions of the corresponding primitives which have no known analytic inverse expressions. A _<sup>1</sup>D<sub>W</sub>_ scheme ([Mignone & McKinney (2007)](https://academic.oup.com/mnras/article/378/3/1118/1055603) and [Noble et al. (2006)](https://iopscience.iop.org/article/10.1086/500349/pdf)) is used 
to numerically compute the matter primitives. The magnetic field primitives are equal to the corresponding conserved variables up to a factor of ![equation](https://latex.codecogs.com/svg.image?%5Csqrt%7B-g%7D). `iharm` inverts the conserved variables twice during a single time step: (i) following the update to **U** in `advance_fluid` having computed fluxes and source terms (ii) following the application of fluid floors in `fixup_floor`.

The inversion scheme is not guaranteed to successfully converge to reasonable values for the primitives in a finite number of iterations. `iharm` fixes the 'bad' values of the inverted primitives by interpolating from nearby zones (`fixup_utoprim`).