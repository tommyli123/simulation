---
name: freecad-cantilever-study
description: Set up and run a linear static thickness study for a cantilever sensor mount in FreeCAD FEM with Gmsh and CalculiX. Use for the example sensor mount or a comparable rectangular cantilever deflection study.
---

# FreeCAD cantilever thickness study

When coordinating a full study, use the project agents. Give `freecad_modeler` ownership of the FreeCAD model and runs. In parallel, ask `fem_verifier` for independent beam estimates using only the input dimensions, material, load, and limit. Once solver artifacts exist, send them to the verifier for review. Keep a single writer for the FreeCAD model.

## Example inputs

Use the user's dimensions and loads when supplied. The default study is a single rectangular aluminum solid with these inputs:

| Parameter | Value |
|---|---|
| Length along +X | 100 mm |
| Width along Y | 20 mm |
| Thickness along Z | 6, 8, and 10 mm |
| Young's modulus | 69 GPa |
| Poisson's ratio | 0.33 |
| Support | Entire end face at X = 0 fixed in translation |
| Load | 100 N total, distributed over the end face at X = 100 mm, along −Z |
| Deflection limit | 0.75 mm downward |
| Other loads | None |

## Model, solve, and capture evidence

1. Check that the installed FreeCAD FEM workbench can invoke Gmsh and CalculiX. For the first case, prefer the GUI when available so the support, force direction, mesh, and deformed shape can be inspected. Use an available supported scripting route when appropriate. Record versions where available and identify any run blocked by missing tooling.
2. Build one parametric solid and change its thickness for each case. After each recompute, verify the end-face references against their geometry and verify a downward force totaling 100 N. Keep the material, load, support, and element order consistent across cases.
3. Mesh with Gmsh and solve with CalculiX. Use a consistent refinement series for each thickness, with sufficient elements through the thickness. Start with three progressively finer meshes and record the mesh settings, element order and count, solver status, and results for each run. Keep run files distinct by thickness and refinement level.
4. Extract the signed, area-weighted mean Z displacement on the free end face and the summed Z reaction on the fixed face. If the result viewer only exposes nodal values, use face interpolation and integration from the mesh or explicitly label an approximation. Preserve the solver logs and record how the values were extracted.
5. Save the editable `.FCStd` model and a comparison table with thickness, mesh levels, displacement, reaction, beam estimate, verification status, and disposition against the limit. Use the verifier's findings to identify the thinnest tested, verified candidate. Record incomplete or blocked cases explicitly.

[FreeCAD FEM walkthrough](https://blog.freecad.org/2025/09/16/getting-started-with-fem/)
