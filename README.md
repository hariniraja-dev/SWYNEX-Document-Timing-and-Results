# SWYNEX TECHNOLOGIES
## VLSI DESIGN INTERNSHIP
### Task 4 – Document Timing and Results

**Project:** Digital Controller  
**Language:** Verilog HDL  
**Simulation Tool:** EDA Playground  
**Simulator:** Icarus Verilog  
**Waveform Viewer:** EPWave

## 1. Objective
To document the simulation waveforms, timing observations and validation results of the digital controller using Verilog HDL.

## 2. Tools Used
- EDA Playground
- Icarus Verilog
- EPWave
- Microsoft Excel
- Microsoft Word

## 3. Simulation Overview
The digital controller uses four input signals:
- Reset
- Enable
- Input A
- Input B

It produces one output signal, Y.

The Boolean expression is:

`Y = (~reset) & enable & input_a & input_b`

The controller uses combinational logic and does not use a clock signal.

## 4. Timing Assumptions
- Inputs are applied sequentially through the testbench.
- A simulation delay of `#10` time units is used between test cases.
- This delay is a testbench observation interval, not a measured hardware propagation delay.
- No physical timing signoff was performed.

## 5. Validation Results
- Original practice-data cases: 16
- Additional synthetic simulation checks: 2
- Total checks: 18
- Passed: 18
- Failed: 0

Selected validation results are provided in `Validation_result.csv`.

The additional synthetic checks demonstrate unknown (X) and high-impedance (Z) input behaviour.

## 6. Evidence
The repository includes:

- `Simulation_output.jpeg` – simulation console output.
- `waveform.jpeg` – waveform observation.
- `Waveform_Timing.jpeg` – combined waveform showing normal, X and Z input behaviour.

## 7. Workflow
1. Reviewed the supplied practice data.
2. Referenced the data dictionary.
3. Used the digital controller design and testbench.
4. Represented the practice-data records as testbench input cases.
5. Executed the simulation using Icarus Verilog in EDA Playground.
6. Compared expected and observed outputs.
7. Generated and inspected waveforms using EPWave.
8. Saved screenshots and documented validation results.

## 8. Important Note
The supplied CSV records were manually represented in the Verilog testbench. The testbench does not directly import or parse the CSV file.

X and Z checks demonstrate Verilog simulation behaviour, not actual CSV missing-field validation.

## 9. Report
The Task 4 simulation report is included in this repository.

## Conclusion
The digital controller was simulated and its waveform behaviour was documented using EDA Playground, Icarus Verilog and EPWave.

All 16 supplied practice cases and two additional synthetic checks passed, with zero failures.

This task provided practical experience in simulation, waveform observation, timing assumptions, validation and technical documentation without physical signoff.
