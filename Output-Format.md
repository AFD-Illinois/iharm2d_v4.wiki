## Introduction

One of the goals of `iharm2d_v4` is to provide users with a GRMHD code that is as similar to production (HARM-based) GRMHD codes (e.g., `iharm3d`) as possible while doing away with several dependencies. Therefore, `iharm2d_v4` writes fluid output to ASCII files (files containing ASCII characters).

The goal of this page is to explain the grid file and the fluid dump files that are written out by `io.c`. The grid is generated during problem initialization and cached in the struct `GridGeom`. The grid file - `dumps/grid` - is written only at the start of the simulation. The fluid state data meanwhile is continuously updated in the `FluidState` struct, and based on the cadence provided (`Dtd`) in `param.dat`, the code regularly writes output to dump files `dumps/dump_*`.

## Grid file format

The grid file contains the grid coordinates, the covariant and contravariant components of the metric, the Jacobian ($\sqrt{-g}$), and the lapse $\big(\alpha\equiv 1/\sqrt{-g^{00}}\big)$. Each column in the grid file corresponds to each of these quantities with the values written in C-like index order. This means that the last index is changing fastest, and in the case of `iharm2d_v4` this corresponds to X2. The slower-changing index corresponds to X1. 
