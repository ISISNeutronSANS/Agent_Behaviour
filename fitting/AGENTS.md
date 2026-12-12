# Fitting and optimisation: component instructions

Applies to fitting models, parameter handling, objective functions, optimisers and inference in this directory. Also follow the root `AGENTS.md`.

- Preserve explicit parameter names, units, bounds, constraints, transformations and definitions of the objective or likelihood.
- Distinguish measurement errors, numerical errors, parameter uncertainty and model inadequacy.
- Validate weighting, covariance handling, residual definitions, degrees of freedom and reported fit statistics where applicable.
- Test synthetic cases with known parameters, noisy data, degenerate/poorly identifiable parameters and boundary solutions.
- Check convergence and failure reporting, initialisation sensitivity, reproducible random generators and numerical stability.
- Do not treat a converged optimiser as proof of a correct model or unique solution; surface diagnostics and limitations.
- Validate changed predictions against analytical limits or independent implementations where possible.

**Evidence to report:** test cases, recovery accuracy, objective conventions, tolerances and convergence diagnostics.
