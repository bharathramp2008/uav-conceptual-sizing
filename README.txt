# UAV Conceptual Sizing (First-Year Study)

First-principles conceptual sizing model for a small electric fixed-wing UAV (non-certified, B.Tech Year 1 portfolio project).

## Baseline Results
- Design wing loading ($W/S$): 107.2 N/m² (90% of 119.1 N/m² stall limit)
- Converged takeoff mass ($m_{\text{TO}}$): 4.186 kg
- Wingspan ($b$): 1.86 m
- Cruise electrical power: 131.6 W
- Payload +33% mass impact: +23.81%

## Folder Structure
- `workbook/uav_conceptual_sizing_model.xlsx` — 5-tab sizing, convergence, and sensitivity workbook
- `figures/` — constraint diagram, mass convergence chart, and perturbation table screenshots
- `report/UAV_conceptual_sizing_memo.pdf` — short technical memo

## Limitations
- Textbook estimates for aerodynamics, propulsion efficiency, and battery energy density
- Fixed 28% structural mass fraction; no 3D CFD, spar sizing, stability analysis, or lab testing