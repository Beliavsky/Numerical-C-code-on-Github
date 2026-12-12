# Numerical C on GitHub

A directory of open-source C codes for numerical computing, arranged by method. A few author-hosted collections are included. See also [Fortran-code-on-GitHub](https://beliavsky.github.io/Fortran-code-on-GitHub/).

- [Optimization](#optimization)
- [Numerical Integration (Quadrature)](#numerical-integration-quadrature)
- [Ordinary Differential Equations and DAEs](#ordinary-differential-equations-and-daes)
- [Mixed-language projects](#mixed-language-projects)
- [Fortran wrapper and implementation candidates](#fortran-wrapper-and-implementation-candidates)

The main list covers codes with a numerical implementation in C, including C translations of older Fortran routines. It includes reusable methods, not application-specific programs in fields such as climate modeling or quantum chemistry. A program that constructs a quadrature rule is labeled as such; it is not an adaptive integrator.

The **Fortran** column distinguishes a binding to the same code from a native counterpart or a related method. “Not checked” means no determination was made. “No match found” describes this initial search of the Fortran catalog and upstream documentation, not the whole ecosystem. Build notes call out noteworthy dependencies or choices; they are not installation instructions or build-test results. License summaries are pointers to upstream terms, not a review of every bundled dependency.

## Optimization

See [Fortran optimization](https://beliavsky.github.io/Fortran-code-on-GitHub/#optimization) and [root finding](https://beliavsky.github.io/Fortran-code-on-GitHub/#root-finding).

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [CMINPACK](https://github.com/devernay/cminpack) | Nonlinear equations and nonlinear least squares; C rewrite of MINPACK | MINPACK copyright notice; CMake build available | **Native:** [modern MINPACK](https://github.com/fortran-lang/minpack), the same algorithm family; use it before considering a reverse port. |
| [CSDP](https://github.com/coin-or/Csdp) | Interior-point semidefinite programming | EPL-2.0 in current source; BLAS/LAPACK | **Not checked.** For a broader-cone C alternative, see SCS; its algorithms and interface differ. |
| [DAQP](https://github.com/darnstrom/daqp) | Dual active-set solver for convex QPs | MIT; CMake build available | **Native:** [daqp-fortran](https://github.com/jacobwilliams/daqp-fortran) ports DAQP and includes a comparison against upstream C. |
| [ECOS](https://github.com/embotech/ecos) | Interior-point SOCP; also supports exponential cones | GPL-3.0; compact ANSI C implementation | **Related:** SCS covers these cones by a different method. The catalog's QP solvers do not provide a like-for-like cone interface. Binding not checked. |
| [GLPK](https://www.gnu.org/software/glpk/) ([source mirror](https://github.com/Mizux/GLPK)) | Simplex and interior-point LP; mixed-integer linear programming | GPL; optional features depend on build configuration | **Not checked.** Compare MILP separately from continuous LP. |
| [HPIPM](https://github.com/giaf/hpipm) | Dense, optimal-control and tree-structured convex QP/QCQP | [BSD-2-Clause](https://github.com/giaf/hpipm/blob/master/LICENSE.txt); requires [BLASFEO](https://github.com/giaf/blasfeo); Make or CMake | **Related:** catalog QP solvers cover general convex QPs. Stage-structured QCQP is the capability to check separately. |
| [levmar](https://users.ics.forth.gr/~lourakis/levmar/) | Levenberg–Marquardt with unconstrained, box-constrained, and linearly constrained variants | GPL; see upstream for LAPACK-dependent variants | **Related:** MINPACK covers unconstrained nonlinear least squares, not the full constrained interface. |
| [libLBFGS](https://github.com/chokkan/liblbfgs) | Limited-memory BFGS and orthant-wise L1 optimization (OWL-QN) | MIT; optional SSE paths | **Related:** Fortran L-BFGS-B addresses box constraints. OWL-QN for an L1 penalty is a separate comparison. |
| [lp_solve](https://lpsolve.sourceforge.net/5.5/) ([source downloads](https://sourceforge.net/projects/lpsolve/)) | LP and mixed-integer LP | LGPL; C library and command-line solver | **Not checked.** Compare MILP capability before considering a wrapper. |
| [OptimPack](https://github.com/emmt/OptimPack) | Large-scale nonlinear optimization, including limited-memory variable-metric and nonlinear conjugate-gradient methods | MIT; C library with configurable vector operations | **Related:** catalog L-BFGS-B covers part of the use case; no API equivalence claimed. |
| [OSQP](https://github.com/osqp/osqp) | Operator splitting for sparse convex QPs with two-sided linear inequalities | Apache-2.0; CMake and selectable linear algebra backends | **Binding:** [osqp-fortran](https://github.com/osqp/osqp-fortran) is already listed. Check which OSQP release the binding supports before adopting it. |
| [qpSWIFT](https://github.com/qpSWIFT/qpSWIFT) | Sparse primal-dual interior-point QP | GPL-3.0; CMake build available | **Related:** existing QP codes cover the problem class. Sparse format, factorization strategy, and warm-start behavior are separate comparisons. |
| [SCS](https://github.com/cvxgrp/scs) | First-order splitting for convex quadratic cone programs, including SOC, PSD, exponential and power cones | MIT; [C build options](https://www.cvxgrp.org/scs/install/c.html) include alternative linear solvers; [BLAS/LAPACK required for PSD cones larger than 1 × 1](https://www.cvxgrp.org/scs/blas_lapack/index.html) | **No match found in this pass** for a maintained Fortran binding to SCS or a native drop-in exposing the same cone set. Existing QP coverage is not a substitute. |

## Numerical Integration (Quadrature)

See [Fortran numerical integration](https://beliavsky.github.io/Fortran-code-on-GitHub/#numerical-integration-quadrature).

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Alpert rule](https://people.sc.fsu.edu/~jburkardt/c_src/alpert_rule/alpert_rule.html) | Hybrid rules including logarithmic and inverse-square-root endpoint singularities | Author-hosted C source; see source headers | **Native:** the author links a Fortran 90 version. |
| [Cuba](https://feynarts.de/cuba/) | Multidimensional integration: Vegas, Suave, Divonne, and Cuhre | LGPL; check upstream parallel execution and platform notes | **Binding:** upstream documents calls from Fortran. Audit individual algorithms before proposing a native implementation. |
| [Cubature](https://github.com/stevengj/cubature) | Vector-valued adaptive integration on hyperrectangles; subdivision (`hcubature`) and nested Clenshaw–Curtis refinement (`pcubature`) | GPL-2.0-or-later in the [p-adaptive source](https://github.com/stevengj/cubature/blob/master/pcubature.c); standalone C sources or CMake | **Related:** the catalog's `dcuhre` covers adaptive subdivision. Burkardt has native Clenshaw–Curtis grids; that does not by itself provide the same p-adaptive driver or vector error criteria. |
| [GNU Scientific Library](https://www.gnu.org/software/gsl/) ([CMake mirror](https://github.com/ampl/gsl)) | One-dimensional adaptive, weighted and fixed quadrature; Monte Carlo integration; also optimizers and ODE solvers | GPL; GSL CBLAS or a suitable alternative where needed | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Native overlap:** [QUADPACK](https://github.com/jacobwilliams/quadpack) for many 1-D methods, not all of GSL. |
| [Hermite rule](https://people.sc.fsu.edu/~jburkardt/c_src/hermite_rule/hermite_rule.html) | Constructs Gauss–Hermite rules for Gaussian-weighted integrals on the real line | Author-hosted C rule generator; see source headers | **Native:** see Alan Miller's Hermite quadrature in the Fortran catalog. |
| [Legendre rule](https://people.sc.fsu.edu/~jburkardt/c_src/legendre_rule/legendre_rule.html) | Constructs Gauss–Legendre quadrature rules | Author-hosted C rule generator; see source headers | **Native:** the author links a Fortran 90 version. |
| [Patterson rule](https://people.sc.fsu.edu/~jburkardt/c_src/patterson_rule/patterson_rule.html) | Nested Gauss–Patterson nodes and weights | Author-hosted C source; see source headers | **Native:** Fortran versions are linked from the author’s page. |
| [Sandia Rules](https://people.sc.fsu.edu/~jburkardt/c_src/sandia_rules/sandia_rules.html) | Nodes and weights for several rule families, including nested rules used in sparse grids | Author-hosted C source; see source headers | **Native:** [Sandia Rules in Fortran 90](https://people.math.sc.edu/Burkardt/f_src/sandia_rules/sandia_rules.html). |
| [Sparse Grid CC](https://people.sc.fsu.edu/~jburkardt/c_src/sparse_grid_cc/sparse_grid_cc.html) | Smolyak sparse grids based on Clenshaw–Curtis rules | Author-hosted C source; see source headers | **Native:** [Sparse Grid CC in Fortran 90](https://people.math.sc.edu/Burkardt/f_src/sparse_grid_cc/sparse_grid_cc.html). This is a sparse-grid construction, not Cubature's full tensor adaptive driver. |

## Ordinary Differential Equations and DAEs

See [Fortran ODEs](https://beliavsky.github.io/Fortran-code-on-GitHub/#ordinary-differential-equations). The small Burkardt codes below are examples or individual methods, not replacements for a complete stiff integrator.

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Backward Euler](https://people.sc.fsu.edu/~jburkardt/c_src/backward_euler/backward_euler.html) | First-order implicit timestepping example | Author-hosted C example; see source headers | **Related:** basic method already available in general time-stepping packages. No port suggested. |
| [C ODE Solver](https://people.sc.fsu.edu/~jburkardt/c_src/c_ode_solver/c_ode_solver.html) | Collection of explicit and implicit fixed- and adaptive-step methods, including BDF2/BDF3 examples | Author-hosted C sources; implicit examples use a nonlinear solver; see source headers | **Native:** the author links a Fortran 90 edition. |
| [liblsoda](https://github.com/sdwfrost/liblsoda) | C implementation of LSODA; automatic switching between nonstiff and stiff methods | MIT in repository; builds a shared C library | **Native:** [ODEPACK](https://github.com/jacobwilliams/odepack) contains LSODA. Prefer comparing interfaces and solver behavior to retranslating it. |
| [ODE](https://people.sc.fsu.edu/~jburkardt/c_src/ode/ode.html) | Shampine–Gordon variable-order Adams integration | Author-hosted C source; see source headers | **Native:** see the linked Fortran editions of this code. |
| [PETSc TS](https://petsc.org/release/manual/ts/) | Scalable ODE/DAE timestepping, including implicit and IMEX methods | BSD-2-Clause for PETSc; dependency choices include MPI and linear algebra backends | **Binding:** [PETSc for Fortran Users](https://petsc.org/release/manual/fortran/); check availability for the TS routine of interest. |
| [RK4](https://people.sc.fsu.edu/~jburkardt/c_src/rk4/rk4.html) | Classical fixed-step fourth-order Runge–Kutta | Author-hosted C example; see source headers | **Related:** widely available in native Fortran. Useful as a small C example, not as a port candidate. |
| [RKF45](https://people.sc.fsu.edu/~jburkardt/c_src/rkf45/rkf45.html) | Fehlberg embedded Runge–Kutta 4(5) for nonstiff problems | Author-hosted C source; see source headers | **Native:** Fortran 77 and Fortran 90 editions are linked from the author’s page. |
| [SUNDIALS](https://github.com/LLNL/sundials) | CVODE/CVODES for ODEs, IDA/IDAS for DAEs, and ARKODE for Runge–Kutta methods; selected packages support sensitivities | BSD-3-Clause; CMake; backends depend on configuration | **Binding:** [upstream Fortran modules](https://sundials.readthedocs.io/en/v7.7.0/Fortran/Introduction.html). Use these before writing a new binding. |

## Mixed-language projects

These are useful to C programmers but are not counted in the C list.

- [NLopt](https://github.com/stevengj/nlopt): mixed-source suite of local and global optimizers. It has a C API and [documented Fortran usage](https://nlopt.readthedocs.io/en/latest/NLopt_Fortran_Reference/). Check individual algorithm provenance and licenses before extracting a routine.
- [HiGHS](https://github.com/ERGO-Code/HiGHS): C++ LP, MIP and QP solver with C and Fortran APIs. Worth comparing against other LP/MIP software, but not a C implementation.
- [Clarabel.rs](https://github.com/oxfordcontrol/Clarabel.rs): Rust interior-point conic solver with a separately supplied C interface in [Clarabel.cpp](https://github.com/oxfordcontrol/Clarabel.cpp). Compare cone coverage and accuracy with SCS; do not count either as a C implementation of Clarabel.

## Fortran wrapper and implementation candidates

1. **SCS: wrap first.** The clearest gap in this pass. Start with the C library's sparse CPU API, a second-order cone example and a small positive-semidefinite example. Compare objective, primal and dual residuals, and status against the same C examples. Pin the upstream release, integer width and floating-point type; verify the PSD build on Windows as well as Linux. SCS's MIT license makes it a practical candidate, subject to the selected backend's terms.
2. **P-adaptive multidimensional quadrature: implement from the method, not by translating GPL source into a permissively licensed project.** Trial scope: smooth scalar and vector integrands on one- to three-dimensional finite boxes, nested Clenshaw–Curtis points, evaluation reuse, and explicit error estimates. Compare evaluation counts and accuracy against `pcubature`, a subdivision method, and analytic integrals; include a nonsmooth case to expose the limits. Reuse suitable native rule generators if their terms permit it.
3. **HPIPM: evaluate a narrow wrapper.** Start with one stage-structured convex QP or QCQP, not the whole API. A simple finite-horizon control problem can be solved both by HPIPM and by a flattened formulation for comparison. The wrapper is worthwhile if preserving structure pays for the BLASFEO build and installation burden; do not translate its numerical backend just to test that premise.

For additions, prefer the upstream source link, a short description of the method, a license link, and a source-backed Fortran comparison. Keep bindings and independent implementations separate. Check the exact capability before calling something a gap: [DAQP](https://github.com/jacobwilliams/daqp-fortran) and [OSQP](https://github.com/osqp/osqp-fortran) are examples where both ecosystems already have useful code.

Related directories: [Awesome C](https://github.com/inputsh/awesome-c), [Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing), and [John Burkardt's C source collection](https://people.sc.fsu.edu/~jburkardt/c_src/c_src.html).
