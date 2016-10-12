# Table of Contents
- [Single-particle Green's function](#GF)
- [Two-particle Green's function](#GF2)
- [Two-time two-particle Green's function](#TWOTIMEGF2)

## <a name="GF">Single-particle Green's function</a>
* Coefficients of Legendre polynomials: G_{ij}(l)<br>
Path: /G1_LEGENDRE<br>
The indices are (i, j, l, real[0] or imaginary part[1]).
Here, i and j are flavors and l is the index of the polynomials.

* Imaginary-time data<br>
Path: /gtau/data<br>
The indices are (t, i, j, real[0] or imaginary part[1]).
Here, i and j are flavors and t is the index of imaginary time points.
The index t runs from 0 to ntau, which correspond to tau=0 and tau=beta, respectively.

* Matsubara-frequency data<br>
Path: /gf/data<br>
The indices are (m, i, j, real[0] or imaginary part[1]).
Here, i and j are flavors and m is the index of positive Matsubara frequencies.

## <a name="GF2">Two-particle Green's function</a>
* Mixed-basis data<br>
Path: /G2_LEGENDRE<br>
The indices are (i, j, k, l, il, il2, m), where i, j, k, l are flavors and il and i2 are the indices of Legendre polynomials.
m is the index of (non-negative) bosonic frequencies.

## <a name="TWOTIMEGF2">Two-time two-particle Green's function</a>
### Path
/TWO_TIME_G2_LEGENDRE