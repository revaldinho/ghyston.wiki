# Ghyston & Goram - CPUs for FPGAs

Welcome to the Ghyston & Goram wiki!

This is a playground for CPU experiments. The aim is to build a multi-core system for software based retro-computing projects, with the system realised on easily available FPGA development boards.

## System Plan

![system_plan](system_plan.png)

The diagram above shows an outline plan for the Ghyston/Goram CPU system.

The main features are

- Dual CPU cores
  - FIFO/interrupt based inter-processor communication
  - Tightly coupled instruction and data memory per core
- A common bus system connecting CPUs to
  - a GPIO unit 
    - This unit can generate multiple interrupts based on combinations of pin events/states
  - a UART
  - a video shifter block
    - Coupled to a dual port RAM which is shared with one of the cores
    - The system will have the ability to drive a 640x240px VGA compatible output
  - a memory management unit
    - built-in cache RAM for instruction and data
    - handling of slow external memory

## The CPU Cores

Ghyston and Goram are the two CPU cores which will be used in the system. It will be possible to use one of each, but more likely the system will use two cores of the same type.

(The system will also accommodate the OPC6 and OPC7 CPUs. These CPUs are used as a reference in many comparisons for performance and FPGA utilization.)

Ghyston is the first, and currently only available CPU. Ghyston's key features are

- fully  pipe-lined, Harvard architecture
- 24 bit instruction word
- 32 bit data word
- 2 or 3 pipe stage implementations (build time options)
  - Cycles per Instruction (CPI) ~1.2 for the 2 pipe-stage option
  - CPI ~1.4 for the 3 pipe-stage option
- 16 entry general register file, with completion of one result per cycle to the general register file
- multiple interrupt lines

The CPU is still experimental and there are many `defines in the Verilog code to enable different features and instructions. For example it can be built with either a 2 stage or a 3 stage pipeline, and several instruction types including a single cycle 18x18 multiplier are optional compile time choices.

Goram exists only as an instruction set spreadsheet today. Goram will have much in common with Ghyston but some key differences

- 16 bit instruction word
- 32 bit data word
- 3 stage pipeline for ALU operations, 4 stages for LSU operations
- 16 entry general register file with completion of two results per cycle
  - LSU operations will have a dedicated write port to the register file
  - LSU operations can complete out of sequence wrt ALU operations

## Status

Currently the repository holds

- Verilog code for the Ghyston CPU
- Verilog code for a simple system and testbench
- an assembler and a few small test programs, including one to calculate large numbers of digits of Pi.  

The CPU is synthesizeable and the small system available for it includes tightly coupled data and instruction memories and a simple GPIO block.

The Ghyston CPU is still in development and instruction set may change.

The Goram CPU is not yet included here.