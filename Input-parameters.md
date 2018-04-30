# Table of Contents
- [Basic parameters](#basic_params)
- [Model definition](#model)
- [Control parameters for Monte Carlo](#control_params)
- [Measurement of single-particle Green's function](#G1)
- [Measurement of two-particle Green's function](#G2)
- [Measurement of density-density correlation](#nncor)
- [Measurement of equal-time Green's function](#equal_time_G1)

To show all available control parameters, just type "hybmat --help".
## <a name="basic_params">Basic parameters</a>
### timelimit
The time (in units of seconds)
which the program should run before exiting.

### thermalization_time<br>
Thermalization time (in units of second). The default value is 25 % of timelimit (a very conservative choice).

### SEED
SEED is used as a seed for initializing a pseudorandom number generator on rank 0.
With multi processes, SEED + k is used as a seed for initializing a pseudorandom number generator on rank k.
You may want to run the CT-HYB solver multiple times with different values of SEED
to estimate the error bars of some observable.
In such cases, you should keep the above implementation detail to avoid using duplication of seeds.
For instance, you may specify numbers which differ by large numbers than the number of processes to SEED.

### algorithm<br>
The algorithm used for
evaluating the trace for the local Hilbert space. The default value is
"complex-matrix", which is the complex-number version of the matrix
algorithm. If all of the hopping matrix, the Coulomb tensor, the
hybridization function are real, you can use "real-matrix", which is
the real-number version of the matrix algorithm. In this implementation,
we assume real numbers for internal floating-point operations, but the
formats of input and output files are the same as those of the complex
version.

## <a name="model">Model definition</a>
### [model]
#### n_tau_hyb
This specifies the number of segments on the interval
[0,beta] and the number of Matsubara frequencies used for input and
output data. Note that the number of imaginary-time points is N\_TAU+1.
For instance, the imaginary-time points will be \tau=0, beta/2, beta for
N\_TAU=2.

#### beta
Inverse temperature

#### sites
The number of sites or orbitals in the impurity.

#### spins
The number of spins per site or orbital. The total
number of "flavors" is sites\*spins.

#### delta\_input\_file
Text file containing \Delta\_{ij}(\tau). The file
must have N\_TAU+1 lines. Each line has five columns.
The index j runs first. The imaginary-time index runs last. The imaginary part of
F(\tau) should be zero when using the real-number solver.<br>
> 1st column: the index of imaginary-time points (from 0 to N\_TAU in increasing order),<br>
> 2nd column: the flavor index i,<br>
> 3rd column: the flavor index j,<br>
> 4th column: real part of F,<br>
> 5th column: imaginary part of F.<br>

#### hopping\_matrix\_input\_file
Text file containing the hopping
matrix (H\_{ij}) within the impurity. The file must have
FLAVORS\*FLAVORS lines. Each line has four columns.<br>
> 1st column: the flavor index i (from 0 to FLAVORS-1),<br>
> 2nd column: the flavor index j (from 0 to FLAVORS-1),<br>
> 3rd column: real part of hopping,<br>
> 4th column: imaginary part of hopping.<br>

The Hamiltonian reads H = \sum\_{ij} H\_{ij}
c^\dagger\_i c\_j. The index j runs first.

#### coulomb\_tensor\_input\_file
Text file containing the Coulomb
tensor U\_{ijkl} within the impurity. The Hamiltonian reads H = 0.5
\sum\_{ijkl} U\_{ijkl} c\^\dagger\_i c\^\dagger\_j c\_k c\_l. One does not
have to symmetrize the tensor. The Hamiltonian matrix is constructed
following the above definition "literally". The users must make sure
that the Coulomb tensor is hermite.<br>
The first line specifies the number of non-zero elements in the Coulomb
tensor. From the second line, each line must contain seven columns.<br>
> 1st column: the index of non-zero elements in the tensor (from 0 in
increasing order),<br>
> 2nd column: the flavor index i (from 0 to FLAVORS-1),<br>
> 3rd column: the flavor index j (from 0 to FLAVORS-1),<br>
> 4th column: the flavor index k (from 0 to FLAVORS-1),<br>
> 5th column: the flavor index l (from 0 to FLAVORS-1),<br>
> 6th column: real part of U\_{ijkl},<br>
> 7th column: imaginary part of U\_{ijkl}<br>

For instance, a single-orbital single-site impurity model with onsite
U=4 may be defined as
> 1<br>
> 0   0 1 1 0   8.0 0.0
 
An alternative definition will be the following.
> 2<br>
> 0   0 1 1 0   4.0 0.0<br>
> 1   1 0 0 1   4.0 0.0

#### basis_input_file
The name of a text file containing the transformation matrix for the single-particle basis.
The default value is a unit matrix.
Each line of the text file should be as follows.
> i   j    Re   Im

Re and Im are the real and imaginary parts of U_ij.
The index j runs first.
The total number of lines is N^2 where N is the number of flavors.

Caution: the results of the measurements are transformed back to the original basis except for the density-density correlation function. This quantity is always measured in the transformed basis.

#### outer_cutoff_energy
Cutoff energy of "outer cutoff" (see the paper for details). The cutoff energy is measured from the lowest eigenvalue.

#### inner_outer_cutoff_energy
Cutoff energy for "inner outer cutoff" (see the paper for details). The cutoff energy is measured from the lowest eigenvalue.

## <a name="control_params">Control parameters for Monte Carlo</a>
### [update]
#### swap_vector
Definition of global updates in which the flavors of creation and annihilation operators are exchanged.
The value is a string consisting of integers separated by spaces.
The number of elements must be divisible by the number of flavors (FLAVORS).
Each group consists of FLAVORS integers:
the i-th element specifies to which flavor the flavor i is relabeled to.

Let us consider a three-orbital Hubbard-type impurity model.
> Example 1: swap_vector="1 0 2 3 4 5"

This defines a spin-flip update for orbital 0.

> Example 2: swap_vector="4 5 0 1 2 3"

This relabels orbital 0, 1, 2 by 2, 0, 1, respectively.

> Example 3: swap_vector="1 0 2 3 4 5  4 5 0 1 2 3"

This defines the above two updates.

A global spin flip, which flips all the spins,
is always defined irrespectively of the value of swap_vector.
All reverse processes are automatically generated to keep the balance condition of the Monte Carlo dynamics.
For Example 2, the code will perform three updates:
- the global spin flip
- orbital 0->2, orbital 1->0, orbital 2->1
- orbital 0->1, orbital 1->2, orbital 2->0 (reverse process)

## <a name="G1">Measurement of single-particle Green's function</a>
### [measurement.G1]
#### n\_legendre<br>
The number of Legendre polynomials
for measuring the single-particle Green's function. The default value is
100, which is a reasonable value for most of practical calculations.
During a simulation, the coefficients of the Green's function are
measured and accumulated. Once the simulation is done, G(\tau) and
G(i \omega_n) are evaluated from the coefficients of the Legendre
polynomials. If you take a too large value, G(\tau) may become too noisy.

#### n\_tau<br>
G(\tau) is computed on a uniform mesh of measurement.G1.\_tau + 1 points.

#### n\_matsubara<br>
G(i \omega_n) is computed on a uniform mesh of measurement.G1.n_matsubara frequencies.

## <a name="G2">Measurement of two-particle Green's function</a>
We measure the two-particle Green's function in terms of the mixed representation of Legendre polynomials and bosonic Matsubara frequencies proposed by L. Boehnke et at. (2011).
For the definition, please refer to Eqs.~(25) and (D.1) in our [CPC paper](http://www.sciencedirect.com/science/article/pii/S0010465517300036).

### [measurement.G2]
#### on<br>
Set this to 1 to activate the measurement.

#### n\_legendre<br>
The number of Legendre polynomials.

#### n\_bosonic\_freq<br>
The number of positive bosonic Matsubara frequencies.

#### max\_matrix\_size (default value=5)<br>
In our implementation, we reduce the size of the inverse matrix before the measurement (Refer to Appendix D of our CPC paper).
This parameter sets the maximum linear dimension of the matrix.
You should not change this parameter unless you know what exactly this parameter means.

## <a name="nncor">Measurement of density-density correlation</a>
###[measurement.nn_corr]
#### n_tau<br>
Specifies the number of imaginary-time points on the interval [0,beta/2] for measuring
density-density correlation functions
> \<c^\dagger\_i(tau) c\_i(tau) c^\dagger\_j(0)c\_j(0)>.

For instance, the
imaginary-time points will be 0, beta/4, beta/2 for nn_cor=3.

#### n_def<br>
The number of correlation functions to be computed.

#### def<br>
The name of a text file containing the definition of density-density correlation functions to be measured.
The first line of the text file should be the number of correlation functions.
From the second line, each line must contain three columns.
> 1st column: the index of correlation functions (from 0 in increasing order),<br>
> 2nd column: the flavor index i,<br>
> 3rd column: the flavor index j


## <a name="equal_time_G1">Measurement of equal-time Green's function</a>
###[measurement.equal_time_G1]
#### on<br>
Set this to 1 to activate the measurement. All diagonal- and off-diagonal components will be measured by worm sampling.
> \<c^\dagger\_i c\_j>.