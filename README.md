# COMP2120 Assignment 4

This repository contains the implementation of a CPU simulator for COMP2120.

## Files

- `sim2.py` - Main CPU simulator implementation
- `prog2` - Program 2 implementation
- `prog2_q1` - Program 2 Question 1 implementation
- `prog2_q3` - Program 2 Question 3 implementation
- `assignment4.pdf` - Assignment 4 PDF document

## CPU Simulator Features

The simulator (`sim2.py`) implements a complete CPU with the following components:

### Registers
- PC (Program Counter)
- A, B, C (ALU registers)
- MAR (Memory Address Register)
- MBR (Memory Buffer Register)
- TEMP (Temporary register)
- SP (Stack Pointer)
- RFOUT1, RFOUT2, RFIN (Register File ports)
- IR (Instruction Register)
- ZERO_FLAG (Zero flag)

### Memory
- RAM: 1024 words
- Register File: 32 registers

### Supported Instructions
- ADD, SUB, NOT, AND, OR (ALU operations)
- MOV (Move)
- LD, ST (Load/Store)
- B, BZ, BNZ (Branch instructions)
- PUSH, POP (Stack operations)
- CALL, RET (Function call/return)
- HLT (Halt)

## Usage

Run the simulator with a program file:
```bash
python3 sim2.py program_file
```

Run with debug mode:
```bash
python3 sim2.py -d program_file
```

## Program Files

The program files contain hexadecimal machine code instructions that can be executed by the simulator. Each line represents a 32-bit instruction in hexadecimal format.

## Requirements

- Python 3
- No additional dependencies required
