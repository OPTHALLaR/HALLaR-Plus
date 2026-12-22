# HALLaR+

[User guide](docs/guide.md) · [Examples](examples/README.md) · [Paper](https://arxiv.org/abs/2611.10812) · [Citation](#citation)

HALLaR+ is a C solver for large-scale semidefinite programs (SDPs) on CPUs. It extends the low-rank augmented Lagrangian method of [HALLaR](https://github.com/OPTHALLaR/HALLaR) to problems with unbounded feasible regions. **No prescribed trace bound is required.**

The method is described in [A Low-Rank Augmented Lagrangian Frank-Wolfe-Based Method for SDPs with Unbounded Feasible Regions](https://arxiv.org/abs/2611.10812).

The companion solver for NVIDIA GPUs is [cuHALLaR+](https://github.com/OPTHALLaR/cuHALLaR-Plus).

## Problem statement

In standard equality form, HALLaR+ solves the primal and dual problems

$$
\begin{aligned}
P_{\ast} &= \min_{X \succeq 0} && C \bullet X && \text{subject to} && \mathcal{A}(X) = b, \\
D_{\ast} &= \max_{p} && -b^\top p && \text{subject to} && C + \mathcal{A}^*(p) \succeq 0.
\end{aligned}
$$

Here $C \bullet X = \mathrm{Tr}(CX)$ and $\mathcal{A}^*$ is the adjoint of the linear map $\mathcal{A}$. By setting $X = YY^\top$, the method can evaluate the objective and constraints using the low-rank factor $Y$ without forming the dense matrix $X$.

The solver also accepts multiple positive semidefinite (PSD) and nonnegative variable blocks, affine inequalities, second-order cone constraints and semidefinite constraints.

## Getting started

> This repository contains documentation and text examples. The CPU executable is not included.

Once `hallar_u` is available, run the [two-diagonal example](examples/two-diagonal.dat-s) from the repository root.

```sh
./bin/hallar_u examples/two-diagonal.dat-s
```

Look for `Status = solved` and a `Primal Obj` close to **−1**. The example minimizes $-X_{12}$ over positive semidefinite matrices of order two with unit diagonal. The all-ones matrix attains the minimum.

### Environment requirements

Linux x86-64 with glibc 2.34 or later, OpenBLAS, double-precision FFTW 3 and the GNU OpenMP runtime. CUDA is not required.

## Input formats

| Format | Use | Example |
| --- | --- | --- |
| Sparse SDPA (`.dat-s`) | Sparse matrices and multiple variable blocks | [Two PSD blocks](examples/blocks.dat-s) |
| Hybrid Sparse Low-Rank (`.hslr`) | Sparse and low-rank terms, including Kronecker objectives | [Hybrid data](examples/hybrid.hslr) · [Kronecker objective](examples/kron.hslr) |
| Complex SDPA or HSLR (`.dat-c`, `.hslr-c`) | Hermitian matrices | [Rank-one measurement](examples/hermitian.hslr-c) |
| PhaseLift (`.phr`) | Coded-diffraction phase retrieval | [File layout](docs/guide.md#phase-retrieval) |
| QAPLIB (`.dat`) | Quadratic assignment relaxation | [Three facilities](examples/qap3.dat) |

For a model with one equality followed by one inequality, run

```sh
./bin/hallar_u examples/mixed.hslr --n-equalities 1
```

The [same model in sparse SDPA](examples/mixed.dat-s) uses the same option. Both formulations have optimal value **−0.4**.

## Options and output

For general full-cone SDPs, `--eps` controls primal feasibility, complementarity and dual feasibility. The relative objective gap has its own tolerance, `--eps-gap`. Both default to `1e-5`. To set all four tolerances to `1e-4`, run

```sh
./bin/hallar_u examples/blocks.dat-s --eps 1e-4 --eps-gap 1e-4
```

Check the final `Status` and `Tested objective gap`. The [user guide](docs/guide.md#reading-the-output) explains the `KKT_STATS` and `RESULT` records and the separate PhaseLift status convention.

## Authors

[Jacob M. Aguirre](mailto:aguirre@gatech.edu) · [Renato D. C. Monteiro](mailto:monteiro@isye.gatech.edu) · [Arnesh Sujanani](mailto:arneshmurlisujanani@cuhk.edu.hk)

## Citation

If you use HALLaR+ in your research, please cite the [method paper](https://arxiv.org/abs/2611.10812).

```bibtex
@article{aguirre2026low,
  author  = {Aguirre, Jacob M. and Monteiro, Renato D. C. and Sujanani, Arnesh},
  title   = {A Low-Rank Augmented Lagrangian {Frank-Wolfe}-Based Method
             for {SDPs} with Unbounded Feasible Regions},
  journal = {arXiv preprint arXiv:2611.10812},
  year    = {2026},
  doi     = {10.48550/arXiv.2611.10812}
}
```
