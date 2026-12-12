# Scientific algorithms: component instructions

Applies to numerical kernels, physical models and scientific algorithms in this directory. Also follow the root `AGENTS.md`.

- Identify the governing equations, parameter conventions, units, domains and assumptions before editing an algorithm.
- Preserve public model semantics, output shapes, unit conventions and scientifically meaningful defaults unless the task explicitly changes them.
- Check dimensions, limiting cases, invariants, singularities, convergence and numerical stability.
- Compare changed results with an independent analytical or trusted numerical reference where available; do not use only old output as scientific truth.
- Justify numerical tolerances and investigate discrepancies rather than blindly updating snapshots.
- Assess precision, conditioning, vectorisation, performance and platform variation when relevant.
- Document changes to physical assumptions or interpretation and request scientific review for substantive model changes.

**Evidence to report:** reference used, parameter range tested, tolerances, discrepancies and unresolved scientific risks.
