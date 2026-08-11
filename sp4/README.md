# 8:1 Multiplexer using Verilog

## 📌 Project Overview

This project implements an **8:1 Multiplexer** using Verilog HDL.

An 8:1 Multiplexer is a combinational digital circuit that selects one input from eight input signals and transfers the selected input to a single output.

## 🔧 Specifications

* Number of data inputs: 8
* Number of select lines: 3
* Number of outputs: 1
* Design type: Combinational logic
* HDL: Verilog

## 📊 Truth Table

| S2 | S1 | S0 | Output |
| -- | -- | -- | ------ |
| 0  | 0  | 0  | I0     |
| 0  | 0  | 1  | I1     |
| 0  | 1  | 0  | I2     |
| 0  | 1  | 1  | I3     |
| 1  | 0  | 0  | I4     |
| 1  | 0  | 1  | I5     |
| 1  | 1  | 0  | I6     |
| 1  | 1  | 1  | I7     |

## 🧠 Working Principle

The three select lines determine which data input appears at the output.

```text
S = 000 → Y = I0
S = 001 → Y = I1
S = 010 → Y = I2
S = 011 → Y = I3
S = 100 → Y = I4
S = 101 → Y = I5
S = 110 → Y = I6
S = 111 → Y = I7
```

## 📁 Project Structure

```text
8-to-1-Multiplexer/
│
├── README.md
├── src/
│   └── mux8to1.v
├── testbench/
│   └── mux8to1_tb.v
└── simulation/
    └── simulation_results.txt
```

## 💻 Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## ▶️ Simulation

Compile the design and testbench using Icarus Verilog:

```bash
iverilog -o mux8to1_sim src/mux8to1.v testbench/mux8to1_tb.v
```

Run the simulation:

```bash
vvp mux8to1_sim
```

The testbench also generates a waveform file:

```text
mux8to1.vcd
```

Open the waveform using GTKWave:

```bash
gtkwave mux8to1.vcd
```

## 📈 Expected Simulation

For the input:

```text
I = 10110101
```

the output changes according to the select lines.

The testbench checks all eight select combinations from `000` to `111`.

## 🎯 Applications

8:1 multiplexers are used in:

* Digital electronics
* Data selection
* Communication systems
* Processor and control circuits
* FPGA design
* VLSI design
* Signal routing

## ✅ Result

The 8:1 Multiplexer was successfully designed and verified using Verilog HDL. The simulation confirms that the output correctly follows the input selected by the three select lines.

## 👩‍💻 Author

**Pushpa**

## 📜 License

This project is intended for educational purposes.
