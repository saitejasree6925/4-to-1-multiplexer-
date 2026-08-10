# 4-to-1-multiplexer-
4-to-1 Multiplexer

📌 Description

A 4-to-1 Multiplexer (MUX) is a combinational circuit that selects one of four input signals and sends the selected input to a single output using two select lines.

🔧 Inputs and Output

- Inputs: I0, I1, I2, I3
- Select Lines: S1, S0
- Output: Y

📊 Truth Table

S1| S0| Output Y
0| 0| I0
0| 1| I1
1| 0| I2
1| 1| I3

🧠 Working

The two select lines determine which input is connected to the output.

- "S1S0 = 00" → I0 is selected
- "S1S0 = 01" → I1 is selected
- "S1S0 = 10" → I2 is selected
- "S1S0 = 11" → I3 is selected

💻 Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- GitHub

▶️ Simulation

Compile the design and testbench:

iverilog -o mux_sim mux4to1.v mux4to1_tb.v

Run the simulation:

vvp mux_sim

Open the generated waveform:

gtkwave mux4to1.vcd

📁 Files

- "mux4to1.v" – Verilog design code
- "mux4to1_tb.v" – Testbench
- "mux4to1.vcd" – Simulation waveform

🎯 Applications

4-to-1 multiplexers are used in:

- Digital data selection
- Communication systems
- Processor and computer systems
- Data routing
- Digital switching circuits

👨‍💻 Author

Digital Logic Design Project
author:sai teja sree 
author:sai teja sree 