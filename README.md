SWYNEX VLSI Design Internship – Task 03


Project Title


Digital Controller Testbench Simulation


Objective


To simulate a digital controller using Verilog and verify its output under different input conditions.


Tools Used


- EDA Playground

- Icarus Verilog

- EPWave waveform viewer


Design Description


The controller has four inputs: reset, enable, input_a and input_b.


The output logic is:


"output_y = (~reset) & enable & input_a & input_b"


Test Cases


1. Normal operation

2. One input disabled

3. Reset active

4. Missing input (undefined X)

5. Constraint violation (input_a = 2)


Results


The first three test cases produced the expected outputs. 
The missing-input test produced an undefined output (X).
 The constraint test produced 0 because the value 2 was truncated to a one-bit value.


Assumptions and Limitations


- The controller logic is a reconstructed practice baseline, not a confirmed copy of the previous task's source.

- All inputs are synthetic.

- The missing-input test uses an undefined value X.

- The constraint test demonstrates Verilog one-bit truncation.

- This is a basic simulation exercise, not hardware validation.


Evidence


- task3_waveform.png

- task3_validation.csv