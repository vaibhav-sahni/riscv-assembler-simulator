# RISC-V Assembler and Simulator

An assembler and a simulator for a subset of the RISC-V RV32I instruction set, written in Python. Built for the Computer Organization course at IIIT Delhi, February to April 2025.

- **Assembler** (`SimpleAssembler/`): turns RISC-V assembly into 32-bit machine code, with labels and error reporting (invalid syntax, unknown registers, bad labels, out-of-range immediates).
- **Simulator** (`SimpleSimulator/`): runs the machine code and writes the program counter and all 32 registers after every instruction, then a dump of data memory.
- **Bonus** (`SimpleBonus/`): both tools extended with `mul`, `rst` (reset registers) and `rvrs` (reverse bits).

Supported instructions: `add sub slt srl or and addi lw sw jalr beq bne blt bge bltu jal`.

## Run it

Needs Python 3.

```bash
python3 SimpleAssembler/assembler.py program.asm program.bin
python3 SimpleSimulator/simulator.py program.bin trace.txt
```

## Tests

`automatedTesting/` is the grading harness provided by the course, with its test programs and expected outputs:

```bash
cd automatedTesting
python3 src/main.py --linux
```

## Team

Pranav Aggarwal, Pramag Basantia, Nikhil Agrawal and Vaibhav Sahni. The assembler and simulator were split evenly across the team; Nikhil Agrawal wrote the error handling.
