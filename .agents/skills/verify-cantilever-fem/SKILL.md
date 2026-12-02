---
name: verify-cantilever-fem
description: Independently check a rectangular cantilever FEM study against beam theory, force equilibrium, and mesh refinement. Use to review FreeCAD and CalculiX deflection results for the sensor mount example or a comparable cantilever.
---

# Verify cantilever FEM results

## Calculate the baseline

Use consistent N and mm units. For a rectangular section bending through its thickness, compute `I = b*t^3/12` and the downward tip deflection magnitude `F*L^3/(3*E*I)`. Use `E = 69000 N/mm²` for the example. Calculate from the stated inputs before reading FEM displacements when possible. The beam estimate assumes an ideal clamp, a slender beam, and linear elasticity. A solid model can differ because of shear deformation and the local clamp constraint.

## Review the solver evidence

- Confirm the solved geometry and material, the fixed and loaded end faces, the total force and direction, and solver completion. Compare like quantities across runs. Check that the signed, area-weighted mean Z displacement points downward before comparing its magnitude with the limit. Flag a peak displacement or an unweighted node average if used instead.
- Compare the fixed-face Z reaction with the expected upward force. For the example, expect +100 N. Use a 1% relative force residual as a tutorial screening threshold. Cite the source of the reaction values and flag missing reaction output.
- Compare the two finest meshes using `abs(fine - previous)/abs(fine)` on displacement magnitudes. Use 2% as a tutorial screening threshold and inspect the full refinement trend. Flag irregular refinement or a design close enough to the limit that observed mesh variation could change the decision.
- Compare the finest-mesh displacement with the beam estimate. Investigate differences above 5% as a tutorial diagnostic, starting with the bending axis, units, constraints, applied load, and displacement extraction. Report the measured discrepancy and any explanation supported by evidence.
- Return one finding per thickness with the beam estimate, finest displacement, mesh change, reaction residual, and disposition. Distinguish estimates, solver results, and unavailable evidence. Apply any study-specific tolerances the user supplies in place of these tutorial defaults.
