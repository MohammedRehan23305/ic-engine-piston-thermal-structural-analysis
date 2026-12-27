# Thermal and Structural Analysis of an IC Engine Piston Using ANSYS

**Author:** Shaik Mohammed Rehan  
**Field:** Mechanical Engineering  
**Institution:** Annamacharya Institute of Technology and Sciences, Kadapa  
**Software:** ANSYS Workbench 2027 R1 (Student)

## Project Overview

This project investigates the thermal and structural behaviour of an Internal Combustion (IC) Engine Piston using ANSYS Workbench.

The objective is to evaluate temperature distribution, total deformation and Von Mises stress under combustion-side thermal loading and gas pressure.

Two aluminium alloys, **6061-T6 and AA4032-T6**, are analysed and compared to understand their performance under the same operating conditions.

The analysis uses a Steady-State Thermal system linked to a Static Structural system.

## Objectives

- Analyse the temperature distribution across the piston.
- Evaluate thermal deformation under operating conditions.
- Determine Von Mises stress distribution.
- Compare the performance of 6061-T6 and AA4032-T6.
- Examine the relationship between thermal expansion and structural behaviour.
- Validate simulation results using reaction-force and strength checks.

## Geometry and Model Specifications

| Parameter | Value |
|---|---:|
| Piston outer diameter | 80 mm |
| Piston height | 65 mm |
| Crown thickness | 8 mm |
| Pin bore diameter | 20 mm |
| Model | Quarter-symmetry piston |

Some dimensions, including wall thickness, boss diameter and pin-axis height, are modelling assumptions documented in the project report.

## Materials Analysed

### 1. Aluminium 6061-T6

- Young's Modulus: 69 GPa
- Poisson's Ratio: 0.33
- Thermal Conductivity: 167 W/m·°C
- Coefficient of Thermal Expansion: 23.6 × 10⁻⁶ /°C

### 2. Aluminium AA4032-T6

- Young's Modulus: 78.6 GPa
- Poisson's Ratio: 0.34
- Thermal Conductivity: 138 W/m·°C
- Coefficient of Thermal Expansion: Temperature-dependent

## Simulation Methodology

The analysis was performed using two linked ANSYS systems:

1. **Steady-State Thermal Analysis**
   - Applied combustion-side temperature and convection boundary conditions.
   - Evaluated the temperature distribution throughout the piston.

2. **Static Structural Analysis**
   - Imported the thermal results.
   - Applied 5 MPa gas pressure.
   - Evaluated total deformation and Von Mises stress.

### Meshing

- Element type: Quadratic tetrahedral elements
- Element size: 2.4 mm
- Nodes: 12,350
- Solid elements: 6,811

## Simulation Results

| Parameter | 6061-T6 | AA4032-T6 |
|---|---:|---:|
| Temperature range (°C) | 167.1–300 | 156.4–300 |
| Maximum deformation (mm) | 0.287 | 0.243 |
| Underside centre stress (MPa) | 34.6 | 34.9 |
| Wall stress (MPa) | 79 | 83 |
| Temperature at wall stress point (°C) | 239 | 232 |

### Key Findings

- AA4032-T6 showed approximately 15% lower maximum deformation than 6061-T6.
- AA4032-T6 exhibited a cooler skirt region.
- Both materials experienced similar underside centre stresses.
- The wall stress values indicate that further strength evaluation is necessary.
- Neither material can be declared safe based on the current analysis.

## Project Files

```text
Piston_Final/
│
├── Geometry/
│   └── Piston_Quarter_Split.step
│
├── ANSYS_Projects/
│   ├── piston_AA4032.wbpz
│   └── piston_6061.wbpz
│
├── Report/
│   ├── Piston_ANSYS_Report.docx
│   └── Piston_ANSYS_Report.pdf
│
├── Validation/
│   └── Validation.xlsx
│
├── Screenshots/
│   └── ANSYS simulation screenshots
│
└── README.txt
```

## Validation

The project includes additional validation checks:

- Pressure force calculation.
- Reaction-force comparison.
- Comparison with an earlier Mechanical APDL result.
- Mesh convergence study performed separately using CalculiX.

The reaction-force check gives approximately 25,133 N for the full piston, consistent with the applied pressure.

## Limitations

The current model does not include:

- Piston ring grooves.
- Detailed fillets.
- Oil galleries.
- A modelled piston pin and contact interactions.
- Fatigue analysis.
- Plastic deformation.
- Inertia effects.
- Transient thermal loading.

The reported stress peak at the pin-bore support edge is a numerical artefact associated with the simplified support condition and should not be interpreted as a physical stress value.

The strength estimates are preliminary and require verification using reliable high-temperature material data.

## Future Improvements

- Improve crown cooling conditions.
- Optimise piston wall thickness.
- Include fillets and realistic piston geometry.
- Introduce piston pin and contact modelling.
- Perform transient thermal analysis.
- Investigate high-temperature aluminium alloys such as AA2618.
- Verify material properties using reliable engineering references.

## Conclusion

This project demonstrates the application of Finite Element Analysis (FEA) to investigate the thermal and structural behaviour of an IC engine piston.

The comparison indicates that AA4032-T6 reduces maximum deformation compared with 6061-T6. However, reduced deformation alone does not establish adequate structural strength.

Further optimisation and more realistic operating-condition modelling are required before either material can be considered suitable for the intended application.

---

**Keywords:** ANSYS, IC Engine Piston, Thermal Analysis, Static Structural Analysis, FEA, Aluminium 6061-T6, AA4032-T6, Von Mises Stress, Thermal Deformation.
