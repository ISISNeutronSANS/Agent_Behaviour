# Data reduction: component instructions

Applies to ingestion, calibration, correction, normalisation and data reduction in this directory. Also follow the root `AGENTS.md`.

- Never silently overwrite raw measurements. Preserve links to original inputs and the sequence of processing steps.
- Track relevant instrument configuration, calibration identifiers, masks, backgrounds, normalisation and correction settings.
- Maintain explicit units, coordinate conventions, array dimensions, binning and uncertainty propagation.
- Handle missing, invalid or mismatched metadata explicitly; do not invent calibration values or silently substitute defaults.
- Test with small representative datasets, including missing metadata, zero counts, masked regions, invalid uncertainties and edge bins where applicable.
- Check conservation or normalisation expectations where scientifically justified; compare against independently validated reference cases.
- Ensure outputs contain enough provenance to reproduce the reduction; avoid adding large experimental binaries without following data policy.

**Evidence to report:** input fixture/provenance, correction sequence, expected outputs, uncertainty checks and calibration assumptions.
