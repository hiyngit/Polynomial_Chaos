# Polynomial Chaos — Project context

Version: 4.6. Internal agent: PC_agent. Team: hiyn_team.

## Goals
Provide accessible education and reproducible numerical experiments in generalized polynomial chaos, uncertainty quantification, basis selection, conditioning and computational efficiency.

## Architecture
Self-contained HTML, CSS and JavaScript in index.html. Browser-side numerical computation. No server required. Benford research is intentionally excluded.

## Mathematics
Orthogonal expansions under probability measures, Wiener–Askey correspondence, weighted numerical orthogonalization, Gram matrices, weighted relative L2 errors and Monte Carlo comparison. Total-degree basis size is binomial(d+p,p).

## Current limitations
Univariate numerical engine. Parameterized Gamma/Beta comparison uses numerical matched bases. Empirical diagnostics are in-sample. Full browser testing and independent numerical validation pending.

## Roadmap
1. Independent numerical and browser validation.
2. Explicit parameterized classical polynomial recurrences.
3. Multivariate gPC and Sobol sensitivity indices.
4. Sparse grids and adaptive approximation.
5. Stochastic ODE/PDE applications.

Maintain this document as implementation evolves.

## v4.2 interface revision
Four workspace tabs, sticky left controls, two-column chart grids, collapsible theory and detailed tables, responsive single-column fallback. Numerical algorithms unchanged. Browser rendering and live deployment verification pending.

## v4.3 interface revision
Removed elementary and high school introduction content; retained college, PhD and professional. Added compact result views and fixed-height desktop workspace with responsive fallback. Numerical algorithms unchanged. Browser and deployment verification pending.

## v4.4–4.6 interface revisions
Removed header branding, compacted desktop charts, restored 215–245 px controls after testing a wider layout, and added eight expandable mathematical introduction sections in a responsive two-column grid. Numerical algorithms unchanged. Browser rendering and deployment verification remain pending.
