# Numerical C on GitHub

A directory of open-source C codes for numerical computing, arranged by method. A few author-hosted collections are included. See also [Fortran-code-on-GitHub](https://beliavsky.github.io/Fortran-code-on-GitHub/) and [Fortran-from-R-packages](https://github.com/Beliavsky/Fortran-from-R-packages).

This is a cross-reference to the reusable numerical methods categories in the Fortran catalog, not a comprehensive list of individual projects. It includes numerical benchmarking, parallel algorithms, sorting, and reusable geometry and signal-processing methods. It leaves out domain catalogs such as earth science, climate and weather, and quantum chemistry, along with general development tools and data formats.

**Scope:** the main list covers numerical implementations in C, including C translations of older Fortran routines and C subsystems of larger projects. A C API alone does not qualify; see [Mixed-language projects](#mixed-language-projects). The Fortran column distinguishes existing bindings, native implementations and related methods. “No match found” is a search result, not a claim of absence. Build and license notes are pointers to upstream information; the projects have not all been built or audited.

## Contents

- [Automatic Differentiation](#automatic-differentiation)
- [Benchmarks and Benchmarking](#benchmarks-and-benchmarking)
- [Fast Fourier Transform](#fast-fourier-transform)
- [Finite Elements](#finite-elements)
- [Interpolation](#interpolation)
- [Linear Algebra](#linear-algebra)
- [Mesh Generation](#mesh-generation)
  - [Computational geometry](#computational-geometry)
- [Multiple Precision](#multiple-precision)
- [Neural Networks and Machine Learning](#neural-networks-and-machine-learning)
- [Nonlinear Equations](#nonlinear-equations)
- [Numerical Methods](#numerical-methods)
  - [Signal Processing and Wavelets](#signal-processing-and-wavelets)
- [Numerical Integration (Quadrature)](#numerical-integration-quadrature)
- [Ordinary Differential Equations and DAEs](#ordinary-differential-equations-and-daes)
- [Optimization](#optimization)
- [Parallel Numerical Computing](#parallel-numerical-computing)
- [Partial Differential Equations](#partial-differential-equations)
  - [Computational Fluid Dynamics](#computational-fluid-dynamics)
- [Random Number Generation](#random-number-generation)
- [Root Finding](#root-finding)
- [Sorting](#sorting)
- [Special Functions](#special-functions)
- [Statistics](#statistics)
- [Time Series](#time-series)
- [Mixed-language projects](#mixed-language-projects)
- [Fortran wrapper and implementation candidates](#fortran-wrapper-and-implementation-candidates)

## Automatic Differentiation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Kautodiff](https://github.com/attractivechaos/kann/blob/master/kautodiff.h) | Computational graphs and reverse differentiation for array operations; engine within KANN | See [KANN](#neural-networks-and-machine-learning); C source, not a standalone compiler | **Related:** native AD libraries in the Fortran catalog; check tensor operations and graph execution separately. |
| [numx](https://github.com/NIKX-Tech/numx) | Forward-mode dual numbers and reverse-mode static tape, part of a broader numerical library | C99; upstream describes allocation-free operation; see repository license | **Related:** compare native forward/reverse-mode coverage; the static tape and embedded build are separate features. |

For transformation of existing source rather than building a computational graph, see [Tapenade, Enzyme, and Clad](#mixed-language-projects).

## Benchmarks and Benchmarking

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [HPL](https://netlib.org/benchmark/hpl/) | Distributed dense linear-system benchmark, including residual validation | Consult Netlib distribution terms; MPI and BLAS | **Related:** Fortran BLAS/LAPACK can supply numerical kernels; the benchmark driver is C. |
| [HPC Challenge](https://github.com/icl-utk-edu/hpcc) | Benchmark suite spanning dense solve, FFT, memory bandwidth, and communication | MPI and suitable BLAS; see component notices | **Related:** includes a C [STREAM implementation](https://github.com/icl-utk-edu/hpcc/blob/main/STREAM/stream.c); the [STREAM author’s repo](https://github.com/jeffhammond/STREAM) also supplies Fortran. |

## Fast Fourier Transform

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [FFTW](https://www.fftw.org/) ([development source](https://github.com/FFTW/fftw3)) | Planner-based complex and real FFTs, multidimensional transforms, sine/cosine transforms | GPL; use release tarballs for typical builds; threads and MPI are optional | **Binding:** [upstream modern Fortran interface](https://www.fftw.org/fftw3_doc/Calling-FFTW-from-Modern-Fortran.html). **Native overlap:** [FFTPACK](https://github.com/fortran-lang/fftpack). |
| [KISS FFT](https://github.com/mborgerding/kissfft) | Compact mixed-radix FFT with several supported scalar representations | BSD-3-Clause; select numeric type consistently when building/using the library | **Binding:** `kissfft-f` is already listed in the Fortran catalog. |
| [PFFT](https://github.com/mpip/pfft) | Distributed multidimensional FFT over a multidimensional process mesh | MPI and FFTW; see project notices | **Related:** [2DECOMP&FFT](https://github.com/2decomp-fft/2decomp-fft) offers a Fortran pencil-decomposition workflow. |
| [PFFFT](https://github.com/marton78/pffft) | SIMD-oriented real and complex FFTs | See upstream notices for this fork and inherited code; architecture-dependent SIMD | **Related:** compare FFTPACK or FFTW bindings first; investigate a wrapper only for a measured compact SIMD need. |

## Finite Elements

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [libCEED](https://github.com/CEED/libCEED) | Matrix-free finite-element operator evaluation using element restrictions, basis evaluation, and quadrature-point kernels | BSD-2-Clause; baseline C99, optional accelerator backends | **Binding:** [upstream Fortran interface](https://libceed.org/en/latest/gettingstarted/). No new wrapper needed for the core API. |
| [PETSc PetscFE](https://petsc.org/release/manualpages/FE/) | Finite-element spaces and discretization operators within PETSc | BSD-2-Clause; PETSc build and configured backends | **Binding:** [PETSc Fortran conventions](https://petsc.org/release/manual/fortran/); verify coverage per routine. |
| [FEM1D Sample](https://people.sc.fsu.edu/~jburkardt/c_src/fem1d_sample/fem1d_sample.html) | Evaluates a piecewise-linear 1-D finite-element function at sample points | Author-hosted C example; check source header | **Native:** the author links a Fortran edition. A small example rather than an FEM framework. |

## Interpolation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [GSL Interpolation](https://www.gnu.org/software/gsl/doc/html/interp.html) | 1-D spline and monotone interpolation; bilinear and bicubic 2-D interpolation | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Related:** [bspline-fortran](https://github.com/jacobwilliams/bspline-fortran) provides multidimensional grid B-splines. |
| [Lagrange Interp 1D](https://people.sc.fsu.edu/~jburkardt/c_src/lagrange_interp_1d/lagrange_interp_1d.html) | Polynomial interpolation at prescribed 1-D nodes | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. |
| [PWL Interp 1D](https://people.sc.fsu.edu/~jburkardt/c_src/pwl_interp_1d/pwl_interp_1d.html) | Piecewise-linear interpolation of tabulated 1-D data | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. |
| [TinySpline](https://github.com/msteinbeck/tinyspline) | B-splines, Bézier curves, NURBS, and curve operations such as knot insertion | MIT; ANSI C core and separate language wrappers | **Related:** Fortran grid interpolation is already available. Rational parametric curves and knot operations are a separate comparison. |

## Linear Algebra

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [BLIS](https://github.com/flame/blis) | Dense matrix and vector operations and optimized GEMM kernels | BSD-3-Clause; architecture-specific kernels and configurable threading | **Binding:** its BLAS compatibility interface can serve existing Fortran BLAS callers. This is independent of BLIS's typed C API. |
| [BLASFEO](https://github.com/giaf/blasfeo) | Dense kernels tuned for small and medium matrix sizes, used by HPIPM | BSD-2-Clause; target-specific kernels; portable targets also available | **Related:** ordinary BLAS is a baseline, not an equivalent to BLASFEO's packed matrix API. |
| [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) | Sparse orderings, factorization and solves; start with C components such as AMD, CHOLMOD, and UMFPACK | Per-component licensing and dependencies; check BLAS/LAPACK and integer ABI for each build | **Related:** the catalog has native sparse solvers; compare ordering, definiteness and matrix format rather than the entire suite at once. |
| [SuperLU](https://github.com/xiaoyeli/superlu) | Pivoted supernodal sparse LU for general matrices | BSD-style upstream terms; external BLAS or configured fallback; distributed version is separate | **Binding:** see the repository's Fortran interface and examples; check the chosen API and index width. |
| [SuperLU_DIST](https://github.com/xiaoyeli/superlu_dist) | Distributed-memory sparse LU and triangular solves | BSD-style upstream terms; MPI plus configured numerical dependencies | **Binding:** the repository contains a Fortran interface; do not infer that serial SuperLU's interface is interchangeable. |

For mixed-language dense libraries and C interfaces to Fortran implementations, see [OpenBLAS and LAPACKE](#mixed-language-projects).

## Mesh Generation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [GNU Triangulated Surface Library](https://gts.sourceforge.net/) | Triangulated surfaces, mesh simplification, and surface operations | LGPL; GLib dependency | **Not checked:** audit a specific geometry operation, rather than comparing it with a volume mesh generator. |
| [Mmg](https://github.com/MmgTools/mmg) | 2-D and 3-D remeshing and surface adaptation | LGPL; check optional dependencies for the requested mesh variant | **Binding:** [upstream Fortran examples](https://mmgtools.org/tutorials/tutorials_libraries.html). |
| [p4est](https://github.com/cburstedde/p4est) | Parallel adaptive quadtrees and octrees, including refinement, balancing and partitioning | GPL; libsc; MPI for parallel use | **Related:** [ForestClaw](https://github.com/ForestClaw/forestclaw) uses p4est for patch management. It is not a general-purpose Fortran binding for p4est. |

### Computational geometry

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Qhull](https://github.com/qhull/qhull) | Convex hulls, Delaunay triangulation, Voronoi diagrams, and halfspace intersections | See upstream COPYING; prefer the reentrant library for new integrations | **Related:** [SciFort](https://github.com/Beliavsky/scifort) covers parts of spatial computation; audit dimensions, degeneracies and halfspace operations separately. |
| [Shewchuk’s robust predicates](https://www.cs.cmu.edu/~quake/robust.html) | Adaptive precision 2-D/3-D orientation and in-circle/in-sphere tests | Author provides public-domain C source; heed floating-point assumptions and compiler flags | **Related:** reusable robustness tests for native geometry. Predicate agreement does not demonstrate triangulation parity. |

See [Gmsh and TetGen](#mixed-language-projects) for C-callable or C++ alternatives.

## Multiple Precision

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [FLINT](https://github.com/flintlib/flint) | Integer, rational and polynomial arithmetic; rigorous real and complex ball arithmetic incorporating Arb | LGPL-family upstream terms; GMP and MPFR for typical builds | **Related:** Fortran multiprecision numbers are not automatically rigorous balls with certified enclosures. Compare the ball API before proposing a wrapper. |
| [GMP](https://gmplib.org/) | Arbitrary-size integers and rationals, also multiprecision floating point | Dual LGPL/GPL terms as documented upstream; optional assembly paths | **Related:** compare exact integer/rational support separately from high-precision real arithmetic. |
| [GNU MPC](https://www.multiprecision.org/mpc/) | Correctly rounded complex arithmetic at configurable precision | LGPL; GMP and MPFR | **Related:** [MPFUN2020](https://github.com/jacobwilliams/MPFUN2020) is a native multiprecision alternative; do not assume matching correct-rounding guarantees. |
| [LibTomMath](https://github.com/libtom/libtommath) | Portable multiple-precision integer arithmetic | See upstream LICENSE; no GMP dependency | **Not checked:** consider when a compact pure-C integer-only dependency matters. |
| [MPFR](https://www.mpfr.org/) | Correctly rounded multiprecision real arithmetic and elementary functions | LGPL; depends on GMP | **Binding:** [FMPFR](https://github.com/tkoenig1/FMPFR); verify desired routines and the installed MPFR version. |

## Neural Networks and Machine Learning

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [cONNXr](https://github.com/alrevuelta/cONNXr) | ONNX model inference in C for constrained environments | See upstream license; verify supported operators and opsets before use | **Related:** a native neural-network library is not necessarily an ONNX runtime. Check import and operator coverage separately. |
| [FANN](https://github.com/libfann/fann) | Feed-forward neural nets with training algorithms and numeric variants | LGPL; C implementation and separate interfaces | **Related:** Fortran neural-network packages cover basic feed-forward training; compare saved models and training options if interoperability matters. |
| [Genann](https://github.com/codeplea/genann) | Small fully connected feed-forward network with backpropagation | zlib license; compact C source | **Related:** existing Fortran multilayer perceptrons cover this basic use case. |
| [KANN](https://github.com/attractivechaos/kann) | Neural network building blocks and training using a C AD graph engine | [MIT](https://github.com/attractivechaos/kann/blob/master/LICENSE.txt); check optional accelerator options | **Related:** compare [neural-fortran](https://github.com/modern-fortran/neural-fortran) by layer and training capability; see also [Automatic Differentiation](#automatic-differentiation). |

## Nonlinear Equations

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Bisection RC](https://people.math.sc.edu/Burkardt/c_src/bisection_rc/bisection_rc.html) | Reverse-communication bisection, with caller evaluation of residuals | Author-hosted C source; check source header | **Native:** Fortran version in Burkardt’s parallel collection. Scalar; see [Root Finding](#root-finding). |
| [GSL Multiroots](https://www.gnu.org/software/gsl/doc/html/multiroots.html) | Newton, hybrid, and derivative-free solvers for systems of equations | GPL; part of GSL | **Related:** [MINPACK](https://github.com/fortran-lang/minpack) covers Powell hybrid methods; [nlesolver-fortran](https://github.com/jacobwilliams/nlesolver-fortran) offers another native interface. |
| [SUNDIALS KINSOL](https://sundials.readthedocs.io/en/latest/kinsol/) | Nonlinear systems with Newton-Krylov, fixed-point, and acceleration options | BSD-3-Clause; configured SUNDIALS vector and solver backends | **Binding:** SUNDIALS supplies an official Fortran interface. **Related:** small dense MINPACK problems are not the same as large matrix-free nonlinear systems. |

[CMINPACK](#optimization) is also a principal C entry for dense systems and least squares.

## Numerical Methods

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [finitediff](https://github.com/bjodah/finitediff) | Fornberg finite-difference weights on arbitrarily spaced nodes, including higher derivatives | See upstream license; independent C89 and Fortran 90 implementations | **Native:** use the Fortran implementation in the same repository. |
| [GNU Scientific Library](https://www.gnu.org/software/gsl/) | Broad numerical toolbox including differentiation, interpolation, polynomial algebra, and transforms | GPL; see [CMake mirror](https://github.com/ampl/gsl) and upstream build notes | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Native overlap:** [SciFort](https://github.com/Beliavsky/scifort), [stdlib](https://github.com/fortran-lang/stdlib), and the Fortran catalog by algorithm. |
| [John Burkardt's C collection](https://people.sc.fsu.edu/~jburkardt/c_src/c_src.html) | Small libraries and examples across approximation, quadrature, geometry, linear algebra, and differential equations | Check the license on the specific code; the website's terms do not automatically establish each source file's terms | **Native:** [parallel Fortran 90 collection](https://people.sc.fsu.edu/~jburkardt/f_src/f_src.html) and [classified Fortran index](https://github.com/Beliavsky/Burkardt-Fortran-90). |

### Signal Processing and Wavelets

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [liquid-dsp](https://github.com/jgaeddert/liquid-dsp) | FIR/IIR filters, multirate processing, resampling, and modulation | MIT; check optional build dependencies | **Related:** compare [SciFort](https://github.com/Beliavsky/scifort) signal methods operation by operation, particularly multirate and streaming state. |
| [SpeexDSP](https://github.com/xiph/speexdsp) | Resampling and basic audio DSP, including echo cancellation | BSD-style upstream terms; fixed-point and floating-point build options | **Related:** compare just the reusable resampler first; speech-specific processing is outside this catalog’s core scope. |
| [wavelib](https://github.com/rafat/wavelib) | Discrete, stationary, maximal-overlap, packet and continuous wavelet transforms | [BSD-2-Clause](https://github.com/rafat/wavelib/blob/master/COPYRIGHT); CMake | **Related native implementations:** [wavelets](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/wavelets) and [waveslim](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/waveslim) cover DWT and MODWT. Audit packet transforms, CWT and boundary conventions separately. |

## Numerical Integration (Quadrature)

See [Fortran numerical integration](https://beliavsky.github.io/Fortran-code-on-GitHub/#numerical-integration-quadrature).

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Alpert rule](https://people.sc.fsu.edu/~jburkardt/c_src/alpert_rule/alpert_rule.html) | Hybrid rules including logarithmic and inverse-square-root endpoint singularities | Author-hosted C source; see source headers | **Native:** the author links a Fortran 90 version. |
| [Cuba](https://feynarts.de/cuba/) | Multidimensional integration: Vegas, Suave, Divonne, and Cuhre | LGPL; check upstream parallel execution and platform notes | **Binding:** upstream documents Fortran calls. **Related native implementation:** [cubature-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/cubature) documents Cuba-style Cuhre, Divonne, Suave and Vegas methods; do not assume numerical equivalence to a given Cuba release. |
| [Cubature](https://github.com/stevengj/cubature) | Vector-valued adaptive integration on hyperrectangles; subdivision (`hcubature`) and nested Clenshaw–Curtis refinement (`pcubature`) | GPL-2.0-or-later in the [p-adaptive source](https://github.com/stevengj/cubature/blob/master/pcubature.c); standalone C sources or CMake | **Native:** [cubature-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/cubature) provides both h-adaptive and p-adaptive Clenshaw–Curtis methods for scalar or vector integrands. It is a port via the R package, not a binding. |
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

## Optimization

See [Fortran optimization](https://beliavsky.github.io/Fortran-code-on-GitHub/#optimization) and [root finding](https://beliavsky.github.io/Fortran-code-on-GitHub/#root-finding).

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [CMINPACK](https://github.com/devernay/cminpack) | Nonlinear equations and nonlinear least squares; C rewrite of MINPACK | MINPACK copyright notice; CMake build available | **Native:** [modern MINPACK](https://github.com/fortran-lang/minpack), the same algorithm family; use it before considering a reverse port. |
| [CSDP](https://github.com/coin-or/Csdp) | Interior-point semidefinite programming | EPL-2.0 in current source; BLAS/LAPACK | **Native:** [Rcsdp-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/Rcsdp) ports CSDP 6.1.1 via the R package and retains CPL-1.0 provenance. It is not a binding to current upstream CSDP. |
| [DAQP](https://github.com/darnstrom/daqp) | Dual active-set solver for convex QPs | MIT; CMake build available | **Native:** [daqp-fortran](https://github.com/jacobwilliams/daqp-fortran) ports DAQP and includes a comparison against upstream C. |
| [ECOS](https://github.com/embotech/ecos) | Interior-point SOCP; also supports exponential cones | GPL-3.0; compact ANSI C implementation | **Related:** SCS covers these cones by a different method. The catalog's QP solvers do not provide a like-for-like cone interface. Binding not checked. |
| [GLPK](https://www.gnu.org/software/glpk/) ([source mirror](https://github.com/Mizux/GLPK)) | Simplex and interior-point LP; mixed-integer linear programming | GPL; optional features depend on build configuration | **Not checked.** Compare MILP separately from continuous LP. |
| [HPIPM](https://github.com/giaf/hpipm) | Dense, optimal-control and tree-structured convex QP/QCQP | [BSD-2-Clause](https://github.com/giaf/hpipm/blob/master/LICENSE.txt); requires [BLASFEO](https://github.com/giaf/blasfeo); Make or CMake | **Related:** catalog QP solvers cover general convex QPs. Stage-structured QCQP is the capability to check separately. |
| [levmar](https://users.ics.forth.gr/~lourakis/levmar/) | Levenberg–Marquardt with unconstrained, box-constrained, and linearly constrained variants | GPL; see upstream for LAPACK-dependent variants | **Related:** MINPACK covers unconstrained nonlinear least squares, not the full constrained interface. |
| [libLBFGS](https://github.com/chokkan/liblbfgs) | Limited-memory BFGS and orthant-wise L1 optimization (OWL-QN) | MIT; optional SSE paths | **Related:** Fortran L-BFGS-B addresses box constraints. OWL-QN for an L1 penalty is a separate comparison. |
| [lp_solve](https://lpsolve.sourceforge.net/5.5/) ([source downloads](https://sourceforge.net/projects/lpsolve/)) | LP and mixed-integer LP | LGPL; C library and command-line solver | **Native overlap:** [lpSolve-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/lpSolve) covers the exported R computational core, including LP and MILP; it does not expose all of the underlying C library. |
| [OptimPack](https://github.com/emmt/OptimPack) | Large-scale nonlinear optimization, including limited-memory variable-metric and nonlinear conjugate-gradient methods | MIT; C library with configurable vector operations | **Related:** catalog L-BFGS-B covers part of the use case; no API equivalence claimed. |
| [OSQP](https://github.com/osqp/osqp) | Operator splitting for sparse convex QPs with two-sided linear inequalities | Apache-2.0; CMake and selectable linear algebra backends | **Binding:** [osqp-fortran](https://github.com/osqp/osqp-fortran) is already listed. Check which OSQP release the binding supports before adopting it. |
| [qpSWIFT](https://github.com/qpSWIFT/qpSWIFT) | Sparse primal-dual interior-point QP | GPL-3.0; CMake build available | **Related:** existing QP codes cover the problem class. Sparse format, factorization strategy, and warm-start behavior are separate comparisons. |
| [SCS](https://github.com/cvxgrp/scs) | First-order splitting for convex quadratic cone programs, including SOC, PSD, exponential and power cones | MIT; [C build options](https://www.cvxgrp.org/scs/install/c.html) include alternative linear solvers; [BLAS/LAPACK required for PSD cones larger than 1 × 1](https://www.cvxgrp.org/scs/blas_lapack/index.html) | **Native:** [scs-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/scs) already provides SOC, real PSD, exponential and power cones with a native sparse QDLDL backend. It uses 1-based CSC and has no required external numerical libraries. No direct binding to current C SCS was verified here. |

## Parallel Numerical Computing

This section groups numerical routines whose parallel decomposition is part of the method. It does not catalog general threading or messaging runtimes.

| Method or library | C entry | Fortran comparison |
| --- | --- | --- |
| Distributed FFT | [PFFT](#fast-fourier-transform) and [FFTW MPI](https://www.fftw.org/fftw3_doc/Distributed_002dmemory-FFTW-with-MPI.html) | [2DECOMP&FFT](https://github.com/2decomp-fft/2decomp-fft) and FFTW’s own MPI interfaces. |
| Sparse direct / multigrid | [SuperLU_DIST](#linear-algebra) and [hypre](#partial-differential-equations) | Start with upstream Fortran interfaces; compare storage, MPI communicator and accelerator requirements before changing solvers. |
| Distributed tree grids | [p4est](#mesh-generation) | Compare AMR use cases and existing host-solver integrations rather than just dimension and cell shape. |

## Partial Differential Equations

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [hypre](https://github.com/hypre-space/hypre) | Scalable iterative solvers and algebraic/geometric multigrid for discretized systems | Check upstream dual-license options; MPI and optional device backends | **Binding:** Fortran interfaces are supplied for parts of hypre. Check the precise matrix and solver API. |
| [PETSc SNES and DM](https://petsc.org/release/manual/) | Nonlinear solver and mesh/discretization infrastructure used to solve PDEs; see also TS and PetscFE | BSD-2-Clause; portable CPU and configurable distributed backends | **Binding:** [upstream Fortran support](https://petsc.org/release/manual/fortran/). |

### Computational Fluid Dynamics

General-purpose flow algorithms only; no project listings by scientific domain.

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Gerris](https://gerris.dalembert.upmc.fr/) | Adaptive finite-volume incompressible flow; included for its reusable mesh and numerical methods | GPL; historical C code, see build prerequisites | **Related:** native fluid solvers are not necessarily comparable in AMR, discretization or interface. See [Basilisk](#mixed-language-projects) for a C-dialect successor. |

## Random Number Generation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [dSFMT](https://github.com/MersenneTwister-Lab/dSFMT) | SIMD-oriented Mersenne Twister variant generating double-precision uniforms | See upstream BSD-style terms; select period and target consistently | **Related:** same broad family as Mersenne Twister, but different state, sequence and output format. |
| [PCG-C](https://github.com/imneme/pcg-c) | Permuted congruential generators with fast generation and configurable streams | See upstream alternative license options; variants may require wide integer arithmetic | **Native:** `pcg-fortran` is listed in the Fortran catalog; check exact generator and test vectors. |
| [Random123](https://github.com/DEShawResearch/random123) | Counter-based Philox and Threefry with a C header interface | BSD-3-Clause; C, C++ and accelerator forms included | **Related:** compare Philox/Threefry stream definitions and bitwise test vectors, not just generator names. |
| [RngStreams](https://github.com/umontreal-simul/RngStreams) | MRG32k3a with reproducible streams and substreams | See repository terms for the C implementation | **Related:** benchmark jump-ahead/substream semantics separately from availability of the base generator. |

For low-discrepancy sequences, see the quasi-random generators in [GSL](https://www.gnu.org/software/gsl/doc/html/qrng.html); they are not pseudorandom generators.

## Root Finding

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Brent](https://people.math.sc.edu/Burkardt/c_src/brent/brent.html) | Bracketed scalar zero finding and derivative-free scalar minimization | Author-hosted C library; check source header | **Native:** author links a Fortran 90 version. [roots-fortran](https://github.com/jacobwilliams/roots-fortran) includes multiple bracketed methods. |
| [GSL Roots](https://github.com/ampl/gsl/blob/master/roots/gsl_roots.h) | Bracketing methods and scalar derivative-based iteration | GPL; part of GSL | **Binding:** check [FGSL](https://github.com/reinh-bader/fgsl); compare native algorithms in roots-fortran separately. |
| [Zero RC](https://people.sc.fsu.edu/~jburkardt/c_src/zero_rc/zero_rc.html) | Scalar zero solver with reverse communication | Author-hosted C source; check source header | **Related:** Fortran root libraries already have similar algorithms; reverse communication, rather than method name alone, determines interface parity. |

## Sorting

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [klib ksort](https://github.com/attractivechaos/klib/blob/master/ksort.h) | Generic C macro-based sorting and selection routines | Check the included source notice; header-based interface | **Related:** [Fortran stdlib sorting](https://stdlib.fortran-lang.org/page/specs/stdlib_sorting.html); compare indirect ordering and order-statistic selection separately. |
| [sort](https://github.com/swenson/sort) | Macro-instantiated C sorting routines, including stable and unstable algorithms | MIT; header-template approach | **Related:** stdlib already has stable and unstable sorting options. Stability and duplicate-key tests matter more than a long list of algorithms. |
| [sortlib](https://github.com/arielf/sortlib) | C implementations of in-memory sorting methods for comparison | See upstream license; check reproducibility of benchmark flags | **Related:** use Fortran stdlib and vendor sort kernels as baselines, rather than translating the entire comparison suite. |

## Special Functions

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Cephes](https://netlib.org/cephes/) | Classical C approximations for special functions and probability distributions | Check the notice for the particular Netlib archive; historical code with multiple precision-specific components | **Related:** [SciFort](https://github.com/Beliavsky/scifort), AMOS and other catalog libraries already cover many functions. Compare domains, complex arguments and extreme tails before declaring a gap. |
| [GSL Special Functions](https://www.gnu.org/software/gsl/doc/html/specfunc.html) | Bessel, elliptic, gamma, hypergeometric and other special functions | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). For native options use the catalog's Special Functions section. |
| [libcerf](https://jugit.fz-juelich.de/mlz/libcerf) | Complex error/Faddeeva functions and Voigt profiles | Consult upstream notices; also see the [project manual packaged by Debian](https://manpages.debian.org/testing/libcerf-doc/cerf.3.en.html) | **Related:** compare real-axis and complex-plane behavior separately before considering a binding. |

## Statistics

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [GSL Statistics](https://github.com/ampl/gsl/blob/master/statistics/gsl_statistics_double.h) | Descriptive statistics, weighted summaries, and related routines | GPL; part of GSL | **Related:** Fortran stdlib and the catalog’s Statistics section cover basic moments. Check weighting, NaN policy, and robust statistics individually. |
| [HdrHistogram C](https://github.com/HdrHistogram/HdrHistogram_c) | Bounded-memory histograms for recording values across a large dynamic range | See upstream licenses; recording and serialized interchange are separate capabilities | **Not checked:** useful when a bounded-range histogram is required; not the same as a t-digest. |
| [Rmath](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#The-standalone-Rmath-library) | R probability densities, CDFs, quantiles, random variates and supporting math, outside the R interpreter | Check R source terms and standalone build conventions; [source mirror adapted for Julia](https://github.com/JuliaStats/Rmath-julia) has callback differences | **Related:** [fstatsmodels](https://github.com/Beliavsky/fstatsmodels) and [SciFort](https://github.com/Beliavsky/scifort) cover parts of the statistical/numerical space; check distributions and tail/quantile accuracy individually. |
| [t-digest-c](https://github.com/RedisBloom/t-digest-c) | Mergeable approximate streaming quantiles, with emphasis on tails | See upstream license; confirm the chosen pinned release before bundling | **No match found in the catalog search** for the exact t-digest algorithm. Compare with native exact batch quantiles and other streaming sketches, not just their API names. |

## Time Series

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [CTSA](https://github.com/rafat/ctsa) | Univariate time-series models, ARIMA/SARIMAX and model selection | See upstream license; ANSI C | **Related:** [fstatsmodels](https://github.com/Beliavsky/fstatsmodels). Check search/selection policy and likelihood semantics rather than treating AutoARIMA as a new likelihood. |
| [kalman-clib](https://github.com/sunsided/kalman-clib) | Small linear Kalman filter for embedded targets | MIT; C configuration selects state and measurement sizes | **Related:** compare the small fixed-allocation interface separately from general native state-space methods. |
| [libeemd](https://github.com/myzhang1029/libeemd) ([upstream](https://bitbucket.org/luukko/libeemd)) | Empirical mode decomposition, including ensemble variants | GPL; check numerical and threading dependencies in the chosen build | **Not checked:** audit noise-assisted ensemble behavior separately from ordinary EMD or wavelet methods. |

For frequency-domain filtering and decomposition, see [Signal Processing and Wavelets](#signal-processing-and-wavelets).

## Mixed-language projects

These are useful to C programmers but are not counted in the C list.

- [NLopt](https://github.com/stevengj/nlopt): mixed-source suite of local and global optimizers. It has a C API and [documented Fortran usage](https://nlopt.readthedocs.io/en/latest/NLopt_Fortran_Reference/). Check individual algorithm provenance and licenses before extracting a routine.
- [HiGHS](https://github.com/ERGO-Code/HiGHS): C++ LP, MIP and QP solver with C and Fortran APIs. Worth comparing against other LP/MIP software, but not a C implementation.
- [Clarabel.rs](https://github.com/oxfordcontrol/Clarabel.rs): Rust interior-point conic solver with a separately supplied C interface in [Clarabel.cpp](https://github.com/oxfordcontrol/Clarabel.cpp). Compare cone coverage and accuracy with SCS; do not count either as a C implementation of Clarabel.


- [Basilisk](https://basilisk.fr/): numerical PDE toolkit in the Basilisk C dialect, which requires its `qcc` translation/build workflow rather than plain ISO C.
- [Clad](https://github.com/vgvassilev/clad), [Enzyme](https://enzyme.mit.edu/), and [Tapenade](https://tapenade.gitlabpages.inria.fr/tapenade/): AD tools that can work with C code. Clad uses Clang; Enzyme differentiates LLVM IR; Tapenade transforms supported C and Fortran source. These are tools for C and/or Fortran users, not C numerical libraries.
- [FINUFFT](https://github.com/flatironinstitute/finufft): nonuniform FFTs in C++ with C and [Fortran interfaces](https://finufft.readthedocs.io/en/latest/fortran.html). The nonuniform problem is separate from regular-grid FFTs.
- [Gmsh](https://gmsh.info/) and [TetGen](https://wias-berlin.de/software/tetgen/): C++ mesh generators. Gmsh supplies C and Fortran interfaces; that does not make its meshing core C.
- [LAPACKE](https://netlib.org/lapack/lapacke.html): C interface to LAPACK's Fortran routines, useful to C programmers but not a reason to reverse-port the kernels.
- [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS): optimized BLAS with native C and assembly kernels alongside mixed-language code, including LAPACK. The Fortran BLAS ABI is a primary interface. Listed here to separate the full distribution from C-only implementations.
- [MFEM](https://mfem.org/): C++ finite-element library; a useful comparator for high-order numerical methods, not part of the C list.

## Fortran wrapper and implementation candidates

1. **FLINT ball arithmetic: evaluate a small Fortran wrapper.** Start with two SciFort special functions and return midpoint and radius, not just a rounded double. Verify containment against higher-precision reference values and exercise a near-zero or cancellation case. Recheck existing interfaces before implementation and pin the FLINT release and build dependencies.
2. **Streaming tail quantiles: check t-digest coverage.** If a maintained native counterpart is not found, compare an independent implementation from the published method with the C code on merged streams, duplicate-heavy samples, and tail error. Review the exact C source terms before reusing code.
3. **HPIPM: evaluate a narrow Fortran wrapper.** Compare one stage-structured convex QP or QCQP with a flattened formulation. Preserving the structure should yield a practical advantage before taking on the BLASFEO dependency.
4. **SCS: compare before wrapping.** The native port already supports the target cones. A C binding would be justified for a specific upstream feature, backend, or measured performance gap. Compare matched SOC and PSD fixtures and sparse fill on representative problems before making that decision. Likewise, use or benchmark native Cubature before proposing another p-adaptive integrator.

For additions, prefer the upstream source link, a short description of the method, a license link, and a source-backed Fortran comparison. Keep bindings and independent implementations separate. Check the exact capability before calling something a gap: [DAQP](https://github.com/jacobwilliams/daqp-fortran) and [OSQP](https://github.com/osqp/osqp-fortran) are examples where both ecosystems already have useful code.

Related directories: [Awesome C](https://github.com/inputsh/awesome-c), [Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing), and [John Burkardt's C source collection](https://people.sc.fsu.edu/~jburkardt/c_src/c_src.html).
