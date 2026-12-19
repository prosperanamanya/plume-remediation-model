# plume-remediation-model
Groundwater contaminant transport and pump-and-treat simulation using Python, FloPy, MODFLOW and MT3D-USGS
# Groundwater Contaminant Transport and Pump-and-Treat Simulation

A Python simulation of a hypothetical groundwater contamination event and a pump-and-treat cleanup, built with FloPy, MODFLOW-2005 and MT3D-USGS.

**Notebook:** `Plume_remediation_model.ipynb` (run in Google Colab)

## Problem
A leaking underground tank releases a contaminant into a shallow aquifer. Groundwater carries it downstream and forms a plume. Can an extraction well contain it?

## Approach
1. **Flow model (MODFLOW-2005):** steady-state groundwater flow from a higher head on the left boundary to a lower head on the right boundary.
2. **Transport model (MT3D-USGS):** a continuous contaminant source is carried by the flow and spreads by dispersion over 10 years.
3. **Two scenarios:** no remediation, and an extraction well downgradient of the source.

## Model setup (hypothetical)
| Parameter | Value |
|---|---|
| Domain | 500 m x 500 m, 50 x 50 cells of 10 m, one layer |
| Aquifer thickness | 10 m (confined) |
| Hydraulic conductivity | 10 m/day |
| Head boundaries | 10 m (left), 9 m (right) |
| Porosity | 0.3 |
| Longitudinal dispersivity | 10 m |
| Contaminant source | Continuous, 100 mg/L, near the upstream side |
| Extraction well | 100 m³/day, downgradient of the source |
| Simulation length | 10 years (outputs at 1, 5 and 10 years) |

## Results
- **No well:** the plume grows steadily and, by year 10, extends well past the well location toward the downstream boundary.
- **With the well:** the plume is drawn into the well and stays upstream of it at the plotted scale.

## Limitations
This is a simplified demonstration of method, not a real site study. The aquifer is hypothetical, with uniform soil properties, a single source and a single layer. The contaminant is treated as non-reactive (no sorption or degradation). A real project would calibrate the model against field data such as borehole logs, pumping tests and water samples.

## Tools
Python, FloPy, MODFLOW-2005, MT3D-USGS, NumPy, Matplotlib

## Next steps
- Test lower pumping rates to find the minimum rate that still contains the plume
- Add sorption and decay
- Try a heterogeneous aquifer
