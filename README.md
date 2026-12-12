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
| [ggml](https://github.com/ggml-org/ggml) | Tensor library with computation graphs, reverse-mode gradients and built-in optimizers; widely used for quantized model inference | MIT; C core with optional accelerator backends (some in C++/CUDA) | **Related:** [neural-fortran](https://github.com/modern-fortran/neural-fortran) for training; quantized inference kernels are a separate comparison. |
| [Kautodiff](https://github.com/attractivechaos/kann/blob/master/kautodiff.h) | Computational graphs and reverse differentiation for array operations; engine within KANN | See [KANN](#neural-networks-and-machine-learning); C source, not a standalone compiler | **Related:** native AD libraries in the Fortran catalog; check tensor operations and graph execution separately. |
| [numx](https://github.com/NIKX-Tech/numx) | Forward-mode dual numbers and reverse-mode static tape, part of a broader numerical library | C99; upstream describes allocation-free operation; see repository license | **Related:** compare native forward/reverse-mode coverage; the static tape and embedded build are separate features. |

For transformation of existing source rather than building a computational graph, see [Tapenade, Enzyme, and Clad](#mixed-language-projects).

## Benchmarks and Benchmarking

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [HPL](https://netlib.org/benchmark/hpl/) | Distributed dense linear-system benchmark, including residual validation | Consult Netlib distribution terms; MPI and BLAS | **Related:** Fortran BLAS/LAPACK can supply numerical kernels; the benchmark driver is C. |
| [HPC Challenge](https://github.com/icl-utk-edu/hpcc) | Benchmark suite spanning dense solve, FFT, memory bandwidth, and communication | MPI and suitable BLAS; see component notices | **Related:** includes a C [STREAM implementation](https://github.com/icl-utk-edu/hpcc/blob/main/STREAM/stream.c); the [STREAM author’s repo](https://github.com/jeffhammond/STREAM) also supplies Fortran. |
| [LINPACK benchmark in C](https://www.netlib.org/benchmark/linpackc) | Classic single-node dense LU solve benchmark (`linpackc`) | Netlib source; single file, compile with chosen precision and unrolling flags | **Native:** the original LINPACK benchmark is Fortran; results are not comparable with HPL. |
| [NPB in C (OpenMP)](https://github.com/benchmark-subsetting/NPB3.0-omp-C) | C translation of the NAS Parallel Benchmarks kernels (CG, FT, MG, IS, EP) and pseudo-applications | See repository notices; OpenMP | **Native:** the [official NPB](https://www.nas.nasa.gov/software/npb.html) is mostly Fortran (IS is C). Compare problem classes and verification output. |
| [PolyBench/C](https://sourceforge.net/projects/polybench/) | Polyhedral kernel suite: dense linear algebra, stencils, data mining, dynamic programming | See upstream terms; header-driven problem sizes | **Not checked:** compare against a Fortran port only with matching sizes and initialization. |
| [STREAM](https://github.com/jeffhammond/STREAM) | Sustainable memory bandwidth (Copy, Scale, Add, Triad) | Author's license terms in source; OpenMP optional | **Native:** `stream.f` in the same repository. |

## Fast Fourier Transform

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [FFTS](https://github.com/anthonix/ffts) | Auto-tuned SIMD complex and real FFTs | See upstream license; CMake; architecture-specific code paths | **Related:** compare FFTPACK or FFTW bindings first. |
| [FFTW](https://www.fftw.org/) ([development source](https://github.com/FFTW/fftw3)) | Planner-based complex and real FFTs, multidimensional transforms, sine/cosine transforms | GPL; use release tarballs for typical builds; threads and MPI are optional | **Binding:** [upstream modern Fortran interface](https://www.fftw.org/fftw3_doc/Calling-FFTW-from-Modern-Fortran.html). **Native overlap:** [FFTPACK](https://github.com/fortran-lang/fftpack). |
| [KISS FFT](https://github.com/mborgerding/kissfft) | Compact mixed-radix FFT with several supported scalar representations | BSD-3-Clause; select numeric type consistently when building/using the library | **Binding:** `kissfft-f` is already listed in the Fortran catalog. |
| [meow_fft](https://github.com/JodiTheTigger/meow_fft) | Single-header mixed-radix complex and real FFT | See upstream license; header-only | **Related:** [FFTPACK](https://github.com/fortran-lang/fftpack) covers the same transform sizes without SIMD. |
| [muFFT](https://github.com/Themaister/muFFT) | SIMD (SSE/AVX) 1-D and 2-D complex and real FFTs | See upstream license; CMake | **Related:** FFTPACK or FFTW bindings. |
| [NFFT](https://github.com/NFFT/nfft) | Nonequispaced FFT, including NFST/NFCT, spherical and polar variants and iterative inversion | GPL-2.0; depends on FFTW | **Related:** see FINUFFT's Fortran interface under [Mixed-language projects](#mixed-language-projects); nonuniform transforms are a separate problem from regular-grid FFTs. |
| [Ooura FFT](https://www.kurims.kyoto-u.ac.jp/~ooura/fft.html) | Split-radix complex, real, cosine and sine transforms in 1-D, 2-D and 3-D | Permissive author notice in the archive; single-file sources | **Native:** the author distributes Fortran versions of the same routines. |
| [PFFT](https://github.com/mpip/pfft) | Distributed multidimensional FFT over a multidimensional process mesh | MPI and FFTW; see project notices | **Related:** [2DECOMP&FFT](https://github.com/2decomp-fft/2decomp-fft) offers a Fortran pencil-decomposition workflow. |
| [PFFFT](https://github.com/marton78/pffft) | SIMD-oriented real and complex FFTs | See upstream notices for this fork and inherited code; architecture-dependent SIMD | **Related:** compare FFTPACK or FFTW bindings first; investigate a wrapper only for a measured compact SIMD need. |

## Finite Elements

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [libCEED](https://github.com/CEED/libCEED) | Matrix-free finite-element operator evaluation using element restrictions, basis evaluation, and quadrature-point kernels | BSD-2-Clause; baseline C99, optional accelerator backends | **Binding:** [upstream Fortran interface](https://libceed.org/en/latest/gettingstarted/). No new wrapper needed for the core API. |
| [PETSc PetscFE](https://petsc.org/release/manualpages/FE/) | Finite-element spaces and discretization operators within PETSc | BSD-2-Clause; PETSc build and configured backends | **Binding:** [PETSc Fortran conventions](https://petsc.org/release/manual/fortran/); verify coverage per routine. |
| [FEM1D Sample](https://people.sc.fsu.edu/~jburkardt/c_src/fem1d_sample/fem1d_sample.html) | Evaluates a piecewise-linear 1-D finite-element function at sample points | Author-hosted C example; check source header | **Native:** the author links a Fortran edition. A small example rather than an FEM framework. |
| [FEM1D](https://people.sc.fsu.edu/~jburkardt/c_src/fem1d/fem1d.html) | Piecewise-linear Galerkin solution of a two-point boundary value problem | Author-hosted C example; check source header | **Native:** Fortran edition linked by author. Teaching code. |
| [FEM2D Poisson Rectangle](https://people.sc.fsu.edu/~jburkardt/c_src/fem2d_poisson_rectangle/fem2d_poisson_rectangle.html) | Quadratic triangular elements for the Poisson equation on a rectangle | Author-hosted C example; check source header | **Native:** Fortran edition linked by author. Teaching code. |

## Interpolation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [csa-c](https://github.com/sakov/csa-c) | Cubic spline approximation (smoothing) of scattered 2-D data | See upstream license; Make | **Related:** Renka's scattered-data codes (e.g. TOMS 660 QSHEP2D, TOMS 752 SRFPACK) are Fortran; compare smoothing versus interpolation. |
| [GSL Interpolation](https://www.gnu.org/software/gsl/doc/html/interp.html) | 1-D spline and monotone interpolation; bilinear and bicubic 2-D interpolation | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Related:** [bspline-fortran](https://github.com/jacobwilliams/bspline-fortran) provides multidimensional grid B-splines. |
| [Lagrange Interp 1D](https://people.sc.fsu.edu/~jburkardt/c_src/lagrange_interp_1d/lagrange_interp_1d.html) | Polynomial interpolation at prescribed 1-D nodes | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. |
| [nn-c](https://github.com/sakov/nn-c) | Natural-neighbour (Sibson and non-Sibsonian) and linear interpolation of scattered 2-D data | See upstream license; uses Triangle for Delaunay triangulation | **Related:** Renka's Fortran scattered-data interpolators; natural-neighbour weights are the capability to check. |
| [PWL Interp 1D](https://people.sc.fsu.edu/~jburkardt/c_src/pwl_interp_1d/pwl_interp_1d.html) | Piecewise-linear interpolation of tabulated 1-D data | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. |
| [Spline](https://people.sc.fsu.edu/~jburkardt/c_src/spline/spline.html) | Cubic, Hermite, B-spline, Bernstein and Overhauser interpolation and evaluation | Author-hosted C source; check source header | **Native:** Fortran 90 edition linked by author. |
| [TinySpline](https://github.com/msteinbeck/tinyspline) | B-splines, Bézier curves, NURBS, and curve operations such as knot insertion | MIT; ANSI C core and separate language wrappers | **Related:** Fortran grid interpolation is already available. Rational parametric curves and knot operations are a separate comparison. |

## Linear Algebra

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [BLIS](https://github.com/flame/blis) | Dense matrix and vector operations and optimized GEMM kernels | BSD-3-Clause; architecture-specific kernels and configurable threading | **Binding:** its BLAS compatibility interface can serve existing Fortran BLAS callers. This is independent of BLIS's typed C API. |
| [BLASFEO](https://github.com/giaf/blasfeo) | Dense kernels tuned for small and medium matrix sizes, used by HPIPM | BSD-2-Clause; target-specific kernels; portable targets also available | **Related:** ordinary BLAS is a baseline, not an equivalent to BLASFEO's packed matrix API. |
| [CLAPACK](https://www.netlib.org/clapack/) | f2c translation of LAPACK 3.2.1 | Netlib terms; requires f2c runtime; historical | **Native:** [LAPACK](https://github.com/Reference-LAPACK/lapack) itself. Prefer LAPACKE for new C code. |
| [libflame](https://github.com/flame/libflame) | Dense factorizations and eigensolvers written with FLAME algorithms; LAPACK-compatible interface | BSD-3-Clause; pairs with BLIS | **Binding:** its LAPACK-compatible layer can serve existing Fortran LAPACK callers. |
| [Lis](https://www.ssisc.org/lis/) | Iterative linear solvers, preconditioners and eigensolvers; extended precision options; MPI/OpenMP | BSD-3-Clause; autotools | **Binding:** upstream Fortran interface. |
| [Meschach](https://www.netlib.org/c/meschach/) | Dense and sparse matrices, factorizations, eigenvalues, iterative methods | Netlib-distributed; historical C library | **Related:** LAPACK and SPARSKIT cover the methods natively; useful mainly as a readable reference. |
| [PaStiX](https://gitlab.inria.fr/solverstack/pastix) | Parallel supernodal sparse direct solver (LU, LL^T, LDL^T), task-based runtimes | LGPL-3.0; CMake; SCOTCH or METIS for ordering | **Binding:** upstream Fortran interface; check index base and integer width. |
| [PLASMA](https://github.com/icl-utk-edu/plasma) | Task-based dense linear algebra (factorizations, solves, QR, eigen and SVD stages) on multicore with OpenMP tasks | BSD-3-Clause; requires BLAS/LAPACKE | **Related:** LAPACK provides the same operations; tiled layout and task scheduling are what differ. |
| [PRIMME](https://github.com/primme/primme) | Preconditioned iterative eigensolver and SVD (Davidson/Jacobi–Davidson family) for large sparse or matrix-free problems | BSD-3-Clause; BLAS/LAPACK | **Binding:** upstream Fortran 77 interface. |
| [QDLDL](https://github.com/osqp/qdldl) | Sparse LDL^T factorization of quasi-definite matrices | Apache-2.0; small CMake library | **Native:** the [scs-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/scs) port includes a native QDLDL backend. |
| [SLEPc](https://gitlab.com/slepc/slepc) | Large sparse eigenvalue, SVD, polynomial and nonlinear eigenproblems, matrix functions | BSD-2-Clause; built on PETSc | **Binding:** Fortran interface following PETSc conventions. |
| [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) | Sparse orderings, factorization and solves; start with C components such as AMD, CHOLMOD, and UMFPACK | Per-component licensing and dependencies; check BLAS/LAPACK and integer ABI for each build | **Related:** the catalog has native sparse solvers; compare ordering, definiteness and matrix format rather than the entire suite at once. |
| [SuperLU](https://github.com/xiaoyeli/superlu) | Pivoted supernodal sparse LU for general matrices | BSD-style upstream terms; external BLAS or configured fallback; distributed version is separate | **Binding:** see the repository's Fortran interface and examples; check the chosen API and index width. |
| [SuperLU_DIST](https://github.com/xiaoyeli/superlu_dist) | Distributed-memory sparse LU and triangular solves | BSD-style upstream terms; MPI plus configured numerical dependencies | **Binding:** the repository contains a Fortran interface; do not infer that serial SuperLU's interface is interchangeable. |

For mixed-language dense libraries and C interfaces to Fortran implementations, see [OpenBLAS and LAPACKE](#mixed-language-projects).

## Mesh Generation

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [GNU Triangulated Surface Library](https://gts.sourceforge.net/) | Triangulated surfaces, mesh simplification, and surface operations | LGPL; GLib dependency | **Not checked:** audit a specific geometry operation, rather than comparing it with a volume mesh generator. |
| [METIS](https://github.com/KarypisLab/METIS) / [ParMETIS](https://github.com/KarypisLab/ParMETIS) | Multilevel graph and mesh partitioning; fill-reducing nested-dissection orderings | METIS Apache-2.0; ParMETIS has separate terms; requires GKlib | **Related:** callable from Fortran (1-based numbering option), but no official Fortran module. |
| [Mmg](https://github.com/MmgTools/mmg) | 2-D and 3-D remeshing and surface adaptation | LGPL; check optional dependencies for the requested mesh variant | **Binding:** [upstream Fortran examples](https://mmgtools.org/tutorials/tutorials_libraries.html). |
| [p4est](https://github.com/cburstedde/p4est) | Parallel adaptive quadtrees and octrees, including refinement, balancing and partitioning | GPL; libsc; MPI for parallel use | **Related:** [ForestClaw](https://github.com/ForestClaw/forestclaw) uses p4est for patch management. It is not a general-purpose Fortran binding for p4est. |
| [SCOTCH](https://gitlab.inria.fr/scotch/scotch) | Graph, mesh and hypergraph partitioning, static mapping and sparse-matrix ordering; PT-SCOTCH for MPI | CeCILL-C; CMake | **Binding:** upstream Fortran interface. |
| [Triangle](https://www.cs.cmu.edu/~quake/triangle.html) | Constrained and conforming 2-D Delaunay triangulation, quality mesh generation, Voronoi diagrams | Free for non-commercial use; commercial use needs permission | **Related:** Burkardt's Fortran collection includes Delaunay codes such as GEOMPACK; no constrained quality mesher match checked. |
| [Zoltan](https://github.com/sandialabs/Zoltan) | Parallel partitioning, load balancing, coloring and data migration (geometric, graph and hypergraph) | BSD-style; MPI; standalone or within Trilinos | **Binding:** upstream Fortran 90 interface. |

### Computational geometry

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [jc_voronoi](https://github.com/JCash/voronoi) | Fortune's sweep-line 2-D Voronoi diagram, single header | MIT | **Related:** compare with Qhull and native Fortran Delaunay codes on degenerate inputs. |
| [Qhull](https://github.com/qhull/qhull) | Convex hulls, Delaunay triangulation, Voronoi diagrams, and halfspace intersections | See upstream COPYING; prefer the reentrant library for new integrations | **Related:** [SciFort](https://github.com/Beliavsky/scifort) covers parts of spatial computation; audit dimensions, degeneracies and halfspace operations separately. |
| [Shewchuk’s robust predicates](https://www.cs.cmu.edu/~quake/robust.html) | Adaptive precision 2-D/3-D orientation and in-circle/in-sphere tests | Author provides public-domain C source; heed floating-point assumptions and compiler flags | **Related:** reusable robustness tests for native geometry. Predicate agreement does not demonstrate triangulation parity. |

See [Gmsh and TetGen](#mixed-language-projects) for C-callable or C++ alternatives.

## Multiple Precision

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [FLINT](https://github.com/flintlib/flint) | Integer, rational and polynomial arithmetic; rigorous real and complex ball arithmetic incorporating Arb | LGPL-family upstream terms; GMP and MPFR for typical builds | **Related:** Fortran multiprecision numbers are not automatically rigorous balls with certified enclosures. Compare the ball API before proposing a wrapper. |
| [GMP](https://gmplib.org/) | Arbitrary-size integers and rationals, also multiprecision floating point | Dual LGPL/GPL terms as documented upstream; optional assembly paths | **Related:** compare exact integer/rational support separately from high-precision real arithmetic. |
| [GNU MPC](https://www.multiprecision.org/mpc/) | Correctly rounded complex arithmetic at configurable precision | LGPL; GMP and MPFR | **Related:** [MPFUN2020](https://github.com/jacobwilliams/MPFUN2020) is a native multiprecision alternative; do not assume matching correct-rounding guarantees. |
| [imath](https://github.com/creachadair/imath) | Arbitrary-precision integers and rationals in portable C | MIT | **Not checked.** |
| [libbf](https://bellard.org/libbf/) | Arbitrary-precision binary and decimal floating point with correctly rounded elementary functions; NTT multiplication | MIT; small C library | **Related:** MPFUN2020 offers native multiprecision; compare rounding guarantees. |
| [libquadmath](https://gcc.gnu.org/onlinedocs/libquadmath/) | IEEE binary128 (`__float128`) arithmetic and math functions | LGPL; part of GCC | **Native:** gfortran's `real(kind=16)` on x86 uses the same library; no wrapper needed. |
| [LibTomMath](https://github.com/libtom/libtommath) | Portable multiple-precision integer arithmetic | See upstream LICENSE; no GMP dependency | **Not checked:** consider when a compact pure-C integer-only dependency matters. |
| [mpdecimal](https://www.bytereef.org/mpdecimal/) | Correctly rounded arbitrary-precision decimal arithmetic (General Decimal Arithmetic spec) | BSD-2-Clause | **Not checked:** decimal semantics differ from binary multiprecision. |
| [MPFI](https://gitlab.inria.fr/mpfi/mpfi) | Multiprecision interval arithmetic on top of MPFR | LGPL; GMP and MPFR | **Not checked:** compare with FLINT ball arithmetic and any native interval packages. |
| [MPFR](https://www.mpfr.org/) | Correctly rounded multiprecision real arithmetic and elementary functions | LGPL; depends on GMP | **Binding:** [FMPFR](https://github.com/tkoenig1/FMPFR); verify desired routines and the installed MPFR version. |

## Neural Networks and Machine Learning

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [cONNXr](https://github.com/alrevuelta/cONNXr) | ONNX model inference in C for constrained environments | See upstream license; verify supported operators and opsets before use | **Related:** a native neural-network library is not necessarily an ONNX runtime. Check import and operator coverage separately. |
| [Darknet](https://github.com/pjreddie/darknet) | Convolutional and recurrent networks, including the original YOLO detectors | Public domain-style license; optional CUDA and OpenCV | **Related:** neural-fortran has convolutional layers; model-file compatibility is separate. |
| [FANN](https://github.com/libfann/fann) | Feed-forward neural nets with training algorithms and numeric variants | LGPL; C implementation and separate interfaces | **Related:** Fortran neural-network packages cover basic feed-forward training; compare saved models and training options if interoperability matters. |
| [Genann](https://github.com/codeplea/genann) | Small fully connected feed-forward network with backpropagation | zlib license; compact C source | **Related:** existing Fortran multilayer perceptrons cover this basic use case. |
| [KANN](https://github.com/attractivechaos/kann) | Neural network building blocks and training using a C AD graph engine | [MIT](https://github.com/attractivechaos/kann/blob/master/LICENSE.txt); check optional accelerator options | **Related:** compare [neural-fortran](https://github.com/modern-fortran/neural-fortran) by layer and training capability; see also [Automatic Differentiation](#automatic-differentiation). |
| [llama2.c](https://github.com/karpathy/llama2.c) | Single-file inference for Llama-2-architecture transformer models | MIT | **Related:** [llama2.f90](https://github.com/rbitr/llama2.f90) is a Fortran port; check model format and quantization support. |
| [llm.c](https://github.com/karpathy/llm.c) | GPT-2 training and inference in plain C (reference) and CUDA | MIT | **Not checked** for a native training counterpart. |
| [Tinn](https://github.com/glouw/tinn) | Tiny single-hidden-layer neural network in one C file | See upstream license | **Related:** existing Fortran MLPs cover this case. |

## Nonlinear Equations

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Bertini](https://bertini.nd.edu/) | Homotopy continuation for polynomial systems; adaptive precision path tracking, positive-dimensional solution sets | See upstream terms; MPI optional | **Related:** HOMPACK90 (TOMS 777) is a native Fortran homotopy code; numerical algebraic geometry features go beyond it. |
| [Bisection RC](https://people.math.sc.edu/Burkardt/c_src/bisection_rc/bisection_rc.html) | Reverse-communication bisection, with caller evaluation of residuals | Author-hosted C source; check source header | **Native:** Fortran version in Burkardt’s parallel collection. Scalar; see [Root Finding](#root-finding). |
| [FSOLVE](https://people.sc.fsu.edu/~jburkardt/c_src/fsolve/fsolve.html) | Powell hybrid method for nonlinear systems, simplified from MINPACK | Author-hosted C source; check source header | **Native:** MINPACK `hybrd`; Fortran editions linked by author. |
| [GSL Multiroots](https://www.gnu.org/software/gsl/doc/html/multiroots.html) | Newton, hybrid, and derivative-free solvers for systems of equations | GPL; part of GSL | **Related:** [MINPACK](https://github.com/fortran-lang/minpack) covers Powell hybrid methods; [nlesolver-fortran](https://github.com/jacobwilliams/nlesolver-fortran) offers another native interface. |
| [SUNDIALS KINSOL](https://sundials.readthedocs.io/en/latest/kinsol/) | Nonlinear systems with Newton-Krylov, fixed-point, and acceleration options | BSD-3-Clause; configured SUNDIALS vector and solver backends | **Binding:** SUNDIALS supplies an official Fortran interface. **Related:** small dense MINPACK problems are not the same as large matrix-free nonlinear systems. |

[CMINPACK](#optimization) is also a principal C entry for dense systems and least squares.

## Numerical Methods

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [finitediff](https://github.com/bjodah/finitediff) | Fornberg finite-difference weights on arbitrarily spaced nodes, including higher derivatives | See upstream license; independent C89 and Fortran 90 implementations | **Native:** use the Fortran implementation in the same repository. |
| [GNU Scientific Library](https://www.gnu.org/software/gsl/) | Broad numerical toolbox including differentiation, interpolation, polynomial algebra, and transforms | GPL; see [CMake mirror](https://github.com/ampl/gsl) and upstream build notes | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Native overlap:** [SciFort](https://github.com/Beliavsky/scifort), [stdlib](https://github.com/fortran-lang/stdlib), and the Fortran catalog by algorithm. |
| [John Burkardt's C collection](https://people.sc.fsu.edu/~jburkardt/c_src/c_src.html) | Small libraries and examples across approximation, quadrature, geometry, linear algebra, and differential equations | Check the license on the specific code; the website's terms do not automatically establish each source file's terms | **Native:** [parallel Fortran 90 collection](https://people.sc.fsu.edu/~jburkardt/f_src/f_src.html) and [classified Fortran index](https://github.com/Beliavsky/Burkardt-Fortran-90). |
| [Netlib C directory](https://www.netlib.org/c/) | Historical collection of C numerical codes (Meschach, linear programming, special functions, etc.) | Terms vary per file | **Related:** Netlib's Fortran libraries are the larger counterpart. |

### Signal Processing and Wavelets

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [CMSIS-DSP](https://github.com/ARM-software/CMSIS-DSP) | Fixed- and floating-point filters, FFTs, matrix operations, statistics and interpolation for embedded targets | Apache-2.0; portable C with Arm-optimized paths | **Not checked:** the fixed-point formats have no direct Fortran analogue. |
| [GSL Wavelets](https://www.gnu.org/software/gsl/doc/html/dwt.html) | Daubechies, Haar and B-spline discrete wavelet transforms in 1-D and 2-D | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Related:** native wavelet ports listed under wavelib. |
| [libsamplerate](https://github.com/libsndfile/libsamplerate) | Band-limited sinc and simpler sample-rate conversion | BSD-2-Clause; CMake | **Not checked:** compare resampling quality and streaming state with native filters. |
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
| [Quadrule](https://people.sc.fsu.edu/~jburkardt/c_src/quadrule/quadrule.html) | Large set of 1-D rules: Gauss–Legendre, Laguerre, Hermite, Jacobi, Chebyshev, Clenshaw–Curtis, Newton–Cotes and more | Author-hosted C source; check source header | **Native:** Fortran 90 edition linked by author. |
| [Sandia Rules](https://people.sc.fsu.edu/~jburkardt/c_src/sandia_rules/sandia_rules.html) | Nodes and weights for several rule families, including nested rules used in sparse grids | Author-hosted C source; see source headers | **Native:** [Sandia Rules in Fortran 90](https://people.math.sc.edu/Burkardt/f_src/sandia_rules/sandia_rules.html). |
| [Sparse Grid CC](https://people.sc.fsu.edu/~jburkardt/c_src/sparse_grid_cc/sparse_grid_cc.html) | Smolyak sparse grids based on Clenshaw–Curtis rules | Author-hosted C source; see source headers | **Native:** [Sparse Grid CC in Fortran 90](https://people.math.sc.edu/Burkardt/f_src/sparse_grid_cc/sparse_grid_cc.html). This is a sparse-grid construction, not Cubature's full tensor adaptive driver. |

## Ordinary Differential Equations and DAEs

See [Fortran ODEs](https://beliavsky.github.io/Fortran-code-on-GitHub/#ordinary-differential-equations). The small Burkardt codes below are examples or individual methods, not replacements for a complete stiff integrator.

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Backward Euler](https://people.sc.fsu.edu/~jburkardt/c_src/backward_euler/backward_euler.html) | First-order implicit timestepping example | Author-hosted C example; see source headers | **Related:** basic method already available in general time-stepping packages. No port suggested. |
| [C ODE Solver](https://people.sc.fsu.edu/~jburkardt/c_src/c_ode_solver/c_ode_solver.html) | Collection of explicit and implicit fixed- and adaptive-step methods, including BDF2/BDF3 examples | Author-hosted C sources; implicit examples use a nonlinear solver; see source headers | **Native:** the author links a Fortran 90 edition. |
| [DOPRI5 / DOP853 in C](http://www.unige.ch/~hairer/software.html) | Dormand–Prince 5(4) and 8(5,3) explicit Runge–Kutta with dense output | Hairer–Wanner terms on the page; C translations of the Fortran originals | **Native:** the Fortran originals are on the same page; modern ports also exist in the Fortran catalog. |
| [GSL ODE](https://www.gnu.org/software/gsl/doc/html/ode-initval.html) | Explicit and implicit Runge–Kutta, Bulirsch–Stoer, and multistep BDF/Adams (`msbdf`, `msadams`) with step control | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Native:** RKSUITE, ODEPACK and others in the Fortran catalog. |
| [liblsoda](https://github.com/sdwfrost/liblsoda) | C implementation of LSODA; automatic switching between nonstiff and stiff methods | MIT in repository; builds a shared C library | **Native:** [ODEPACK](https://github.com/jacobwilliams/odepack) contains LSODA. Prefer comparing interfaces and solver behavior to retranslating it. |
| [ODE](https://people.sc.fsu.edu/~jburkardt/c_src/ode/ode.html) | Shampine–Gordon variable-order Adams integration | Author-hosted C source; see source headers | **Native:** see the linked Fortran editions of this code. |
| [PETSc TS](https://petsc.org/release/manual/ts/) | Scalable ODE/DAE timestepping, including implicit and IMEX methods | BSD-2-Clause for PETSc; dependency choices include MPI and linear algebra backends | **Binding:** [PETSc for Fortran Users](https://petsc.org/release/manual/fortran/); check availability for the TS routine of interest. |
| [RK4](https://people.sc.fsu.edu/~jburkardt/c_src/rk4/rk4.html) | Classical fixed-step fourth-order Runge–Kutta | Author-hosted C example; see source headers | **Related:** widely available in native Fortran. Useful as a small C example, not as a port candidate. |
| [RKF45](https://people.sc.fsu.edu/~jburkardt/c_src/rkf45/rkf45.html) | Fehlberg embedded Runge–Kutta 4(5) for nonstiff problems | Author-hosted C source; see source headers | **Native:** Fortran 77 and Fortran 90 editions are linked from the author’s page. |
| [REBOUND](https://github.com/hannorein/rebound) | N-body integrators including IAS15 (adaptive 15th order), WHFast and Mercurius symplectic schemes | GPL-3.0; C with Python wrapper | **Not checked:** compare specific integrators with Fortran N-body codes. |
| [SUNDIALS](https://github.com/LLNL/sundials) | CVODE/CVODES for ODEs, IDA/IDAS for DAEs, and ARKODE for Runge–Kutta methods; selected packages support sensitivities | BSD-3-Clause; CMake; backends depend on configuration | **Binding:** [upstream Fortran modules](https://sundials.readthedocs.io/en/v7.7.0/Fortran/Introduction.html). Use these before writing a new binding. |

## Optimization

See [Fortran optimization](https://beliavsky.github.io/Fortran-code-on-GitHub/#optimization) and [root finding](https://beliavsky.github.io/Fortran-code-on-GitHub/#root-finding).

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [ASA047](https://people.sc.fsu.edu/~jburkardt/c_src/asa047/asa047.html) | Nelder–Mead simplex minimization (Applied Statistics AS 47) | Author-hosted C source; check source header | **Native:** the original is Fortran; Fortran 90 edition linked by author. |
| [c-cmaes](https://github.com/CMA-ES/c-cmaes) | Covariance Matrix Adaptation Evolution Strategy for derivative-free global optimization | See upstream license | **Not checked.** |
| [CMINPACK](https://github.com/devernay/cminpack) | Nonlinear equations and nonlinear least squares; C rewrite of MINPACK | MINPACK copyright notice; CMake build available | **Native:** [modern MINPACK](https://github.com/fortran-lang/minpack), the same algorithm family; use it before considering a reverse port. |
| [CSDP](https://github.com/coin-or/Csdp) | Interior-point semidefinite programming | EPL-2.0 in current source; BLAS/LAPACK | **Native:** [Rcsdp-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/Rcsdp) ports CSDP 6.1.1 via the R package and retains CPL-1.0 provenance. It is not a binding to current upstream CSDP. |
| [DAQP](https://github.com/darnstrom/daqp) | Dual active-set solver for convex QPs | MIT; CMake build available | **Native:** [daqp-fortran](https://github.com/jacobwilliams/daqp-fortran) ports DAQP and includes a comparison against upstream C. |
| [ECOS](https://github.com/embotech/ecos) | Interior-point SOCP; also supports exponential cones | GPL-3.0; compact ANSI C implementation | **Related:** SCS covers these cones by a different method. The catalog's QP solvers do not provide a like-for-like cone interface. Binding not checked. |
| [GLPK](https://www.gnu.org/software/glpk/) ([source mirror](https://github.com/Mizux/GLPK)) | Simplex and interior-point LP; mixed-integer linear programming | GPL; optional features depend on build configuration | **Not checked.** Compare MILP separately from continuous LP. |
| [HPIPM](https://github.com/giaf/hpipm) | Dense, optimal-control and tree-structured convex QP/QCQP | [BSD-2-Clause](https://github.com/giaf/hpipm/blob/master/LICENSE.txt); requires [BLASFEO](https://github.com/giaf/blasfeo); Make or CMake | **Related:** catalog QP solvers cover general convex QPs. Stage-structured QCQP is the capability to check separately. |
| [levmar](https://users.ics.forth.gr/~lourakis/levmar/) | Levenberg–Marquardt with unconstrained, box-constrained, and linearly constrained variants | GPL; see upstream for LAPACK-dependent variants | **Related:** MINPACK covers unconstrained nonlinear least squares, not the full constrained interface. |
| [libLBFGS](https://github.com/chokkan/liblbfgs) | Limited-memory BFGS and orthant-wise L1 optimization (OWL-QN) | MIT; optional SSE paths | **Related:** Fortran L-BFGS-B addresses box constraints. OWL-QN for an L1 penalty is a separate comparison. |
| [L-BFGS-B-C](https://github.com/stephenbeckr/L-BFGS-B-C) | C translation of L-BFGS-B 3.0 for bound-constrained optimization | BSD-3-Clause | **Native:** the original L-BFGS-B is Fortran. |
| [lp_solve](https://lpsolve.sourceforge.net/5.5/) ([source downloads](https://sourceforge.net/projects/lpsolve/)) | LP and mixed-integer LP | LGPL; C library and command-line solver | **Native overlap:** [lpSolve-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/lpSolve) covers the exported R computational core, including LP and MILP; it does not expose all of the underlying C library. |
| [MPFIT (cmpfit)](https://pages.physics.wisc.edu/~craigm/idl/cmpfit.html) | MINPACK Levenberg–Marquardt with parameter bounds, fixed and tied parameters | MINPACK-1 copyright notice | **Related:** MINPACK `lmdif`/`lmder`; parameter constraints are the added capability. |
| [OptimPack](https://github.com/emmt/OptimPack) | Large-scale nonlinear optimization, including limited-memory variable-metric and nonlinear conjugate-gradient methods | MIT; C library with configurable vector operations | **Related:** catalog L-BFGS-B covers part of the use case; no API equivalence claimed. |
| [OSQP](https://github.com/osqp/osqp) | Operator splitting for sparse convex QPs with two-sided linear inequalities | Apache-2.0; CMake and selectable linear algebra backends | **Binding:** [osqp-fortran](https://github.com/osqp/osqp-fortran) is already listed. Check which OSQP release the binding supports before adopting it. |
| [QPALM](https://github.com/kul-optec/QPALM) | Proximal augmented Lagrangian for convex and nonconvex QPs | See upstream license; uses LADEL sparse factorization | **Related:** native QP solvers cover convex problems; nonconvex QP support is the capability to check. |
| [qpSWIFT](https://github.com/qpSWIFT/qpSWIFT) | Sparse primal-dual interior-point QP | GPL-3.0; CMake build available | **Related:** existing QP codes cover the problem class. Sparse format, factorization strategy, and warm-start behavior are separate comparisons. |
| [SCS](https://github.com/cvxgrp/scs) | First-order splitting for convex quadratic cone programs, including SOC, PSD, exponential and power cones | MIT; [C build options](https://www.cvxgrp.org/scs/install/c.html) include alternative linear solvers; [BLAS/LAPACK required for PSD cones larger than 1 × 1](https://www.cvxgrp.org/scs/blas_lapack/index.html) | **Native:** [scs-fortran](https://github.com/Beliavsky/Fortran-from-R-packages/tree/main/scs) already provides SOC, real PSD, exponential and power cones with a native sparse QDLDL backend. It uses 1-based CSC and has no required external numerical libraries. No direct binding to current C SCS was verified here. |
| [SCIP](https://github.com/scipopt/scip) | Branch-cut-and-price framework for MILP and MINLP, constraint integer programming | Apache-2.0 (recent releases); LP solver such as SoPlex or HiGHS | **Not checked.** |

## Parallel Numerical Computing

This section groups numerical routines whose parallel decomposition is part of the method. It does not catalog general threading or messaging runtimes.

| Method or library | C entry | Fortran comparison |
| --- | --- | --- |
| Distributed FFT | [PFFT](#fast-fourier-transform) and [FFTW MPI](https://www.fftw.org/fftw3_doc/Distributed_002dmemory-FFTW-with-MPI.html) | [2DECOMP&FFT](https://github.com/2decomp-fft/2decomp-fft) and FFTW’s own MPI interfaces. |
| Sparse direct / multigrid | [SuperLU_DIST](#linear-algebra) and [hypre](#partial-differential-equations) | Start with upstream Fortran interfaces; compare storage, MPI communicator and accelerator requirements before changing solvers. |
| Distributed tree grids | [p4est](#mesh-generation) | Compare AMR use cases and existing host-solver integrations rather than just dimension and cell shape. |
| Graph and mesh partitioning | [METIS/ParMETIS, SCOTCH and Zoltan](#mesh-generation) | SCOTCH and Zoltan have Fortran interfaces; METIS is callable directly. |
| Dense task-parallel factorizations | [PLASMA](#linear-algebra) | ScaLAPACK is the distributed Fortran-era counterpart. |
| Large sparse eigenproblems | [SLEPc and PRIMME](#linear-algebra) | Both supply Fortran interfaces. |

## Partial Differential Equations

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [FD1D Heat Explicit](https://people.sc.fsu.edu/~jburkardt/c_src/fd1d_heat_explicit/fd1d_heat_explicit.html) | Explicit finite differences for the 1-D heat equation, with CFL check | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. Teaching code. |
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
| [Mersenne Twister (mt19937ar)](http://www.math.sci.hiroshima-u.ac.jp/m-mat/MT/emt.html) | Reference MT19937 32-bit and MT19937-64 generators | BSD-3-Clause in source | **Native:** Fortran versions are listed on the authors' page; check seeding against reference output. |
| [PCG-C](https://github.com/imneme/pcg-c) | Permuted congruential generators with fast generation and configurable streams | See upstream alternative license options; variants may require wide integer arithmetic | **Native:** `pcg-fortran` is listed in the Fortran catalog; check exact generator and test vectors. |
| [Random123](https://github.com/DEShawResearch/random123) | Counter-based Philox and Threefry with a C header interface | BSD-3-Clause; C, C++ and accelerator forms included | **Related:** compare Philox/Threefry stream definitions and bitwise test vectors, not just generator names. |
| [RANLIB (C)](https://people.sc.fsu.edu/~jburkardt/c_src/ranlib/ranlib.html) | Non-uniform variates: beta, binomial, chi-square, gamma, multinormal, Poisson and more | Author-hosted C source; check source header | **Native:** RANLIB was written in Fortran; Fortran 90 edition linked by author. |
| [RngStreams](https://github.com/umontreal-simul/RngStreams) | MRG32k3a with reproducible streams and substreams | See repository terms for the C implementation | **Related:** benchmark jump-ahead/substream semantics separately from availability of the base generator. |
| [TestU01](http://simul.iro.umontreal.ca/testu01/tu01.html) | Statistical test batteries (SmallCrush, Crush, BigCrush) for uniform generators | See upstream license | **Related:** Fortran generators can be tested by wrapping them as C callbacks. |
| [xoshiro / xoroshiro](https://prng.di.unimi.it/) | Reference xoshiro256**, xoshiro256+, xoroshiro128+ generators with jump functions | Public domain (CC0) | **Not checked:** verify any Fortran port against the reference outputs. |

For low-discrepancy sequences, see the quasi-random generators in [GSL](https://www.gnu.org/software/gsl/doc/html/qrng.html); they are not pseudorandom generators.

## Root Finding

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Brent](https://people.math.sc.edu/Burkardt/c_src/brent/brent.html) | Bracketed scalar zero finding and derivative-free scalar minimization | Author-hosted C library; check source header | **Native:** author links a Fortran 90 version. [roots-fortran](https://github.com/jacobwilliams/roots-fortran) includes multiple bracketed methods. |
| [GSL Roots](https://github.com/ampl/gsl/blob/master/roots/gsl_roots.h) | Bracketing methods and scalar derivative-based iteration | GPL; part of GSL | **Binding:** check [FGSL](https://github.com/reinh-bader/fgsl); compare native algorithms in roots-fortran separately. |
| [GSL Polynomials](https://www.gnu.org/software/gsl/doc/html/poly.html) | Closed-form quadratic/cubic roots and companion-matrix QR for general polynomials | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). **Related:** [polyroots-fortran](https://github.com/jacobwilliams/polyroots-fortran). |
| [MPSolve](https://github.com/robol/MPSolve) | Multiprecision polynomial root isolation (Aberth iteration) with guaranteed inclusion radii | GPL-3.0; GMP | **Related:** [polyroots-fortran](https://github.com/jacobwilliams/polyroots-fortran) includes Bini's Aberth-based PZEROS in double precision. |
| [Zero RC](https://people.sc.fsu.edu/~jburkardt/c_src/zero_rc/zero_rc.html) | Scalar zero solver with reverse communication | Author-hosted C source; check source header | **Related:** Fortran root libraries already have similar algorithms; reverse communication, rather than method name alone, determines interface parity. |

## Sorting

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [klib ksort](https://github.com/attractivechaos/klib/blob/master/ksort.h) | Generic C macro-based sorting and selection routines | Check the included source notice; header-based interface | **Related:** [Fortran stdlib sorting](https://stdlib.fortran-lang.org/page/specs/stdlib_sorting.html); compare indirect ordering and order-statistic selection separately. |
| [quadsort](https://github.com/scandum/quadsort) / [fluxsort](https://github.com/scandum/fluxsort) | Branchless stable merge sort and hybrid quicksort | Unlicense | **Related:** stdlib sorting; benchmark with the same key distributions. |
| [sort](https://github.com/swenson/sort) | Macro-instantiated C sorting routines, including stable and unstable algorithms | MIT; header-template approach | **Related:** stdlib already has stable and unstable sorting options. Stability and duplicate-key tests matter more than a long list of algorithms. |
| [Sort RC](https://people.sc.fsu.edu/~jburkardt/c_src/sort_rc/sort_rc.html) | Reverse-communication heapsort: caller does comparisons and swaps | Author-hosted C source; check source header | **Native:** Fortran edition linked by author. |
| [sortlib](https://github.com/arielf/sortlib) | C implementations of in-memory sorting methods for comparison | See upstream license; check reproducibility of benchmark flags | **Related:** use Fortran stdlib and vendor sort kernels as baselines, rather than translating the entire comparison suite. |

## Special Functions

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Cephes](https://netlib.org/cephes/) | Classical C approximations for special functions and probability distributions | Check the notice for the particular Netlib archive; historical code with multiple precision-specific components | **Related:** [SciFort](https://github.com/Beliavsky/scifort), AMOS and other catalog libraries already cover many functions. Compare domains, complex arguments and extreme tails before declaring a gap. |
| [CORE-MATH](https://core-math.gitlabpages.inria.fr/) | Correctly rounded elementary functions in binary32 and binary64 | MIT; some functions merged into glibc and LLVM libc | **Related:** Fortran intrinsics call the platform libm; no wrapper needed. |
| [GSL Special Functions](https://www.gnu.org/software/gsl/doc/html/specfunc.html) | Bessel, elliptic, gamma, hypergeometric and other special functions | GPL; part of GSL | **Binding:** [FGSL](https://github.com/reinh-bader/fgsl). For native options use the catalog's Special Functions section. |
| [libcerf](https://jugit.fz-juelich.de/mlz/libcerf) | Complex error/Faddeeva functions and Voigt profiles | Consult upstream notices; also see the [project manual packaged by Debian](https://manpages.debian.org/testing/libcerf-doc/cerf.3.en.html) | **Related:** compare real-axis and complex-plane behavior separately before considering a binding. |
| [OpenLibm](https://github.com/JuliaMath/openlibm) | Portable libm (elementary and some special functions), from FreeBSD msun | MIT/BSD/ISC per file | **Related:** Fortran intrinsics call libm; link-time substitution is possible. |
| [SLEEF](https://github.com/shibatch/sleef) | Vectorized elementary functions with documented ULP error bounds, plus DFT | Boost Software License 1.0 | **Not checked:** compilers may use it for vectorized intrinsics. |

## Statistics

| Project | Methods | License / build notes | Fortran |
| --- | --- | --- | --- |
| [Apophenia](https://github.com/b-k/apophenia) | Statistical models, maximum likelihood, bootstrap, and data handling via SQLite | GPL-2.0; GSL and SQLite | **Related:** fstatsmodels for model estimation. |
| [CDFLIB](https://people.sc.fsu.edu/~jburkardt/c_src/cdflib/cdflib.html) | CDFs and inverses for beta, binomial, chi-square, F, gamma, normal, Poisson, t and noncentral variants | Author-hosted C source; check source header | **Native:** DCDFLIB was written in Fortran; Fortran 90 edition linked by author. |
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
| [TA-Lib](https://github.com/TA-Lib/ta-lib) | About 150 technical-analysis indicators (moving averages, oscillators, candlestick patterns) | BSD-3-Clause | **Not checked.** |
| [Tulip Indicators](https://github.com/TulipCharts/tulipindicators) | Technical-analysis indicators in ANSI C | LGPL-3.0 | **Not checked.** |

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
- [ARPACK-NG](https://github.com/opencollab/arpack-ng): Fortran implicitly restarted Arnoldi/Lanczos eigensolver with an ISO C binding interface; listed to show that C users already have access to it.
- [CalculiX](http://www.calculix.de/): finite-element solver written in C and Fortran.
- [Ipopt](https://github.com/coin-or/Ipopt): C++ interior-point nonlinear optimizer with a C interface.
- [LIBSVM](https://github.com/cjlin1/libsvm) and [LIBLINEAR](https://github.com/cjlin1/liblinear): support vector machines and linear classifiers in C++ with C-style APIs.
- [MUMPS](https://mumps-solver.org/): Fortran parallel sparse direct solver with a C interface.
- [PRIMA](https://github.com/libprima/prima): modern Fortran reimplementation of Powell's derivative-free solvers (COBYLA, UOBYQA, NEWUOA, BOBYQA, LINCOA) with a C interface.

## Fortran wrapper and implementation candidates

1. **FLINT ball arithmetic: evaluate a small Fortran wrapper.** Start with two SciFort special functions and return midpoint and radius, not just a rounded double. Verify containment against higher-precision reference values and exercise a near-zero or cancellation case. Recheck existing interfaces before implementation and pin the FLINT release and build dependencies.
2. **Streaming tail quantiles: check t-digest coverage.** If a maintained native counterpart is not found, compare an independent implementation from the published method with the C code on merged streams, duplicate-heavy samples, and tail error. Review the exact C source terms before reusing code.
3. **HPIPM: evaluate a narrow Fortran wrapper.** Compare one stage-structured convex QP or QCQP with a flattened formulation. Preserving the structure should yield a practical advantage before taking on the BLASFEO dependency.
4. **SCS: compare before wrapping.** The native port already supports the target cones. A C binding would be justified for a specific upstream feature, backend, or measured performance gap. Compare matched SOC and PSD fixtures and sparse fill on representative problems before making that decision. Likewise, use or benchmark native Cubature before proposing another p-adaptive integrator.

For additions, prefer the upstream source link, a short description of the method, a license link, and a source-backed Fortran comparison. Keep bindings and independent implementations separate. Check the exact capability before calling something a gap: [DAQP](https://github.com/jacobwilliams/daqp-fortran) and [OSQP](https://github.com/osqp/osqp-fortran) are examples where both ecosystems already have useful code.

Related directories: [Awesome C](https://github.com/inputsh/awesome-c), [Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing), and [John Burkardt's C source collection](https://people.sc.fsu.edu/~jburkardt/c_src/c_src.html).
