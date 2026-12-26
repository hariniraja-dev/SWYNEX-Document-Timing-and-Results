# SWYNEX TECHNOLOGIES
## VLSI DESIGN INTERNSHIP
### Task 4 – Document Timing and Results

**Project:** Digital Controller  
**Language:** Verilog HDL  
**Simulation Tool:** EDA Playground  
**Simulator:** Icarus Verilog  
**Waveform Viewer:** EPWave

## 1. Objective
To document the simulation waveforms, timing assumptions and validation results of the digital controller using Verilog HDL.

## 2. Tools Used
- EDA Playground
- Icarus Verilog
- EPWave
- Microsoft Excel
- Microsoft Word

## 3. Project Files
- `practice-data.csv` – supplied practice input data.
- `data-dictionary.csv` – input field descriptions.
- `validation-template.csv` – original validation template.
- `validation-results.csv` – selected validation results.
- `validation-results.xlsx` – Excel version of validation results.
- `Digital controller.v.txt` – Verilog design.
- `Testbench.v.txt` – Verilog testbench.

## 4. Simulation Results
- Original practice cases: 16
- Additional synthetic checks: 2
- Total checks: 18
- Passed: 18
- Failed: 0

All 18 executed checks passed, with expected and observed outputs matching.

## 5. Timing Assumptions
- The controller uses combinational logic.
- No clock signal is used in the design.
- The testbench applies input values sequentially.
- A simulation delay of `#10` time units is used between test cases.
- This delay is a testbench observation interval, not a measured hardware propagation delay.
- No physical timing signoff was performed.

## 6. Validation
The testbench includes:
- Normal operation check.
- Unknown (`X`) input check.
- High-impedance (`Z`) input check.

The additional X and Z cases are synthetic simulation checks.

## 7. Evidence
The `Evidence` folder contains:

1. `Simulation_output.jpeg` – console output showing simulation results.
2. `waveform.jpeg` – simple waveform observation.
3. `Waveform_Timing.jpeg` – combined waveform showing normal, X and Z input behaviour.

## 8. Workflow
1. Reviewed the supplied `practice-data.csv` containing 16 synthetic records.
2. Referenced `data-dictionary.csv` to understand the input fields.
3. Used the digital controller design and testbench from the preceding task.
4. Represented the 16 practice-data records as testbench input cases.
5. Executed the simulation using Icarus Verilog in EDA Playground.
6. Compared expected and observed outputs.
7. Generated and inspected waveforms using EPWave.
8. Saved simulation output and waveform screenshots as evidence.
9. Recorded selected validation results in `validation-results.csv`.

**Note:** The supplied CSV records were manually represented in the Verilog testbench. The testbench does not directly import or parse the CSV file. X and Z checks demonstrate Verilog simulation behaviour, not actual CSV missing-field validation.

## 9. Report
- `SWYNEX_Task_4_Simulation_Report.pdf` – final simulation report.

## 10. Limitations
- No physical hardware implementation was performed.
- No physical timing signoff was performed.
- X and Z checks do not represent actual CSV missing-field validation.
- The simulation does not establish real hardware delay or performance.

## Conclusion
The digital controller was simulated and its waveform behaviour was documented using EDA Playground, Icarus Verilog and EPWave.

All 16 supplied practice cases and two additional synthetic checks passed, with zero failures.

This task provided practical experience in simulation, waveform observation, timing assumptions, validation and technical documentation.
