## Quasilinear formulation of PDEs and hyperbolicity

A wide variety of PDEs have the form,

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_%7Bt%7D%5Cboldsymbol%7BU%7D%20&plus;%20%5Cboldsymbol%7BA%7D(%5Cboldsymbol%7BU%7D)%5Ccdot%5Cboldsymbol%7B%5Cnabla%7D%5Cboldsymbol%7BU%7D%20=%200),

where **U** is the set of variables we are interested in. This is known as the _quasilinear formulation_ of PDEs. The governing equations of GRMHD can also be cast in a similar form (cf. [Anile (1990)](https://www.cambridge.org/core/books/relativistic-fluids-and-magnetofluids/9DE161DF58806E06B4819E250790E314)). Note that **A(U)** is an ![equation](https://latex.codecogs.com/svg.image?n%5Ctimes%20n) matrix that consists of functions of **U** where _n_ is the length of **U**. We say that the PDE is _hyperbolic_ if **A** is diagonalizable and has real entries (which are its eigenvalues, ![equation](https://latex.codecogs.com/svg.image?%5Clambda_1,%20%5Clambda_2,%20...%20,%5Clambda_n)). Of course this also means it has _n_ eigenvectors corresponding to those eigenvalues and these are important as they physically mean something but we'll get to that in a moment.

Hyperbolicity is important because this ensures the problem is _well-posed_. This means that given some initial data (at t=0), there exists a unique solution for t>0 and the solution's behavior changes continuously with the initial conditions ie. small fluctuations in initial conditions lead to small fluctuations in the solution. The equations of GRMHD are hyperbolic (see [Anile (1990)](https://www.cambridge.org/core/books/relativistic-fluids-and-magnetofluids/9DE161DF58806E06B4819E250790E314)) but not _strictly_ hyperbolic, ie. their eigenvalues are not distinct.

## Eigenstructure of the equations and what that tells us

As noted above, the equations of GRMHD above are diagonalizable and can be written in a form,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BA%7D%5Cboldsymbol%7BL%7D_i%20=%20%5Clambda_i%5Cboldsymbol%7BL%7D_i),

where **L**<sub>i</sub> are the corresponding eigenvectors. One can then diagonalize **A**, ![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7B%5CLambda%7D%20=%20%5Cboldsymbol%7BL%7D%5E%7B-1%7D%5Cboldsymbol%7BA%7D%5Cboldsymbol%7BL%7D), where **L** is the matrix of eigenvectors. Applying **R**<sup>-1</sup> to the governing equations we obtain,

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_t%5Cboldsymbol%7Bw%7D%20&plus;%20%5Cboldsymbol%7B%5CLambda%7D%5Ccdot%5Cboldsymbol%7B%5Cnabla%7D%5Cboldsymbol%7Bw%7D%20=%200),

where **w**=**R<sup>-1</sup>U** is called the _characteristic vector_ and the equation above is called a _characteristic equation_. By doing so we have decoupled the equations and effectively obtained 8 independent advection equations. These are _wave equations_ and each equation has a characteristic _wave velocity_. The eigenvalues define _characteristic curves_ ![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7Bx%7D_i(t)=%5Cboldsymbol%7Bx%7D(0)&plus;%5Clambda_it), along which the waves propagate. [Anile and Pennisi (1987)](http://www.numdam.org/item/AIHPA_1987__46_1_27_0/) and [Anile (1990)](https://www.cambridge.org/core/books/relativistic-fluids-and-magnetofluids/9DE161DF58806E06B4819E250790E314) studied the eigenstructure of these equations in the 10-dimensional space (p, s, u<sup>µ</sup>, b<sup>µ</sup>) where 's' is the specific entropy. They find seven characteristic, distinct, wave velocities: ![equation](https://latex.codecogs.com/svg.image?%5Clambda_e) (entropy wave), ![equation](https://latex.codecogs.com/svg.image?%5Clambda_%7Ba%5Cpm%7D) (Alfvén waves), ![equation](https://latex.codecogs.com/svg.image?%5Clambda_%7Bf%5Cpm%7D) (fast magnetosonic waves) and ![equation](https://latex.codecogs.com/svg.image?%5Clambda_%7Bs%5Cpm%7D) (slow magnetosonic waves). The first two have a closed form expression while the latter two involve solving a quartic expression and are computed numerically. The two fast magnetosonic velocities are used to compute [HLL fluxes](https://github.com/vedantdhruv96/iharm2d_v4/wiki/The-Riemann-problem#flux-calculation). `mhd_vchar` in [phys.c](https://github.com/vedantdhruv96/iharm2d_v4/blob/7dcd560b7919b4445361e5e99aacdda88a3258df/core/phys.c#L179) is responsible for computing these velocities.

In principle, this should solve problem as one can always compute **U**(**x**,t) from **w**(**x**,t) (which is obtained from solving the advection equation, given some initial data) by inverting the relation between **w** and **U**. However, for nonlinear hyperbolic systems, as it is the case in GRMHD, the characteristic curves intersect and the solution needn't be single-valued. We instead use the _conservative formulation_ of hyperbolic PDEs.

## Conservative formulation

By expressing the matrix **A**(**U**) as a gradient of a function **F**(**U**) w.r.t. **U**, hyperbolic PDEs can be recast into a conservative form,

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_t%5Cboldsymbol%7BU%7D&plus;%5Cboldsymbol%7B%5Cnabla%7D%5Cboldsymbol%7BF%7D(%5Cboldsymbol%7BU%7D)%20=%20%5Cboldsymbol%7BS%7D(%5Cboldsymbol%7BU%7D)),

where **F** is known as the _flux_ vector and **S** is the _source_ vector. In such a form, variables **U** are called _conserved variables_. The GRMHD equations when recast into a conservative form appear as,

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_t(%5Csqrt%7B-g%7D%5Crho%20u%5E%7B%5Cmu%7D)%20-%20%5Cpartial_i(%5Csqrt%7B-g%7D%5Crho%20u%5Ei)%20=%200)

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_t(%5Csqrt%7B-g%7DT%5E%7Bt%7D_%7B~%5Cnu%7D)%20&plus;%20%5Cpartial_i(%5Csqrt%7B-g%7DT%5Ei_%7B~%5Cnu%7D)%20=%20%5Csqrt%7B-g%7DT%5E%7B%5Ckappa%7D_%7B~%5Clambda%7D%5CGamma%5E%7B%5Clambda%7D_%7B~%5Cnu%5Ckappa%7D)

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_t(%5Csqrt%7B-g%7DB%5Ei)%20&plus;%20%5Cpartial_j%5B%5Csqrt%7B-g%7D(b%5Eju%5Ei-b%5Eiu%5Ej)%5D%20=%200)

This reveals the list of conserved variables in our system of equations which we discuss [here](https://github.com/vedantdhruv96/iharm2d_v4/wiki/Conserved-and-primitive-variables:-Conversion-and-inversion) along with what's known as _primitive variables_. 

## Godunov's scheme

Godunov's scheme is a finite volume method for conservative equations where the fluxes are computed at zone faces by solving a local _Riemann problem_ at the zone interface. A 'Riemann problem' consists of a set of hyperbolic PDEs expressed in a conservative form with some initial value data that is piecewise constant and has a single discontinuity at the spatial location that is of interest to us. Let us break down all the new terms introduced in this paragraph and physically/numerically understand what they mean and how they all fit together.

The finite volume method discretizes the conserved variables such that the grid/cell volume-averaged value is stored at the grid center,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BU%7D_%7Bi%7D%5E%7Bn%7D%20=%20%5Cfrac%7B1%7D%7B%5CDelta%20x%7D%5Cint_%7Bx_%7Bi-1/2%7D%7D%5E%7Bx_%7Bi&plus;1/2%7D%7D%5Cboldsymbol%7BU%7D(x,t%5En)dx),

where for simplicity we have considered a 1D problem (along x) with grid points indexed by _i_. _n_ denotes the time step and ∆x = x<sub>i+1/2</sub> - x<sub>i-1/2</sub>. The equation at the top of this section can then be expressed as,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BU%7D_i%5E%7Bn&plus;1%7D%20=%20%5Cboldsymbol%7BU%7D_i%5E%7Bn%7D%20-%20%5Cfrac%7B%5CDelta%20t%7D%7B%5CDelta%20x%7D(%5Cboldsymbol%7BF%7D_%7Bi&plus;1/2%7D-%5Cboldsymbol%7BF%7D_%7Bi-1/2%7D))

where ![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BF%7D_%7Bi%5Cpm1/2%7D%20=%20%5Cfrac%7B1%7D%7B%5CDelta%20t%7D%5Cint_%7Bt%5En%7D%5E%7Bt%5E%7Bn&plus;1%7D%7D%5Cboldsymbol%7BF%7D(%5Cboldsymbol%7BU%7D(x_%7Bi%5Cpm1/2%7D,t))dt) is the average numerical flux over ∆t = t<sup>n+1</sup> - t<sup>n</sup> evaluated at the zone interfaces ![equation](https://latex.codecogs.com/svg.image?x_%7Bi%5Cpm1/2%7D%20) and for Godunov's scheme this depends on the values of the conserved variables in the grid zones adjoining the zone face, for eg: ![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BF%7D_%7Bi&plus;1/2%7D%20=%20%5Cboldsymbol%7BF%7D(%5Cboldsymbol%7BU%7D_%7Bi&plus;1%7D,%5Cboldsymbol%7BU%7D_%7Bi%7D)). The values of the conserved variables at the two adjoining zones are piecewise discontinuous, ie. the initial data has a jump from the left to the right face and we are trying to solve a set of hyperbolic PDEs. This is precisely what is known as a _Riemann problem_. Since the fluxes depend on the values of the conserved variables only in the adjoining zone, it is a _local_ Riemann problem. [This page](https://github.com/vedantdhruv96/iharm2d_v4/wiki/The-Riemann-problem#reconstruction) discusses how one goes about using the zone-centered values to compute the flux at the interface.