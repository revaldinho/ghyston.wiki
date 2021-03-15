# Ghyston & Goram - CPUs for FPGAs

Welcome to the Ghyston & Goram wiki!

This is a playground for CPU experiments. The aim is to build a multi-core system for software based retro-computing projects, with the system realised on easily available FPGA development boards.

## Status

Currently the repository holds

- Verilog code for the Ghyston CPU
- Verilog code for a simple system and testbench
- an assembler and a few small test programs, including one to calculate large numbers of digits of Pi.  

The CPU is synthesizeable and the small system available for it includes tightly coupled data and instruction memories and a simple GPIO block.

The Ghyston CPU is still in development and instruction set may change.

The Goram CPU is not yet included here.

## Contents
- [Ghyston & Goram - CPUs for FPGAs](#ghyston---goram---cpus-for-fpgas)
  * [Status](#status)
  * [Contents](#contents)
  * [System Plan](#system-plan)
  * [The CPU Cores](#the-cpu-cores)
  * [The Ghyston CPU](#the-ghyston-cpu)
    + [Ghyston Architecture](#ghyston-architecture)
      - [Condition Codes](#condition-codes)
    + [Pipe-Lining Options](#pipe-lining-options)
      - [Three Stage Pipe Version](#three-stage-pipe-version)
      - [Two Stage Pipe Version](#two-stage-pipe-version)
      - [Memory Handling](#memory-handling)
        * [Instruction Memory](#instruction-memory)
        * [Data Memory](#data-memory)
    + [Ghyston Instruction Set](#ghyston-instruction-set)
      - [Instruction Set Summary](#instruction-set-summary)
      - [Ghyston Instruction Word Format](#ghyston-instruction-word-format)
      - [Instruction Set Descriptions](#instruction-set-descriptions)
        * [ADD - addition](#add---addition)
        * [AND - bitwise logical AND](#and---bitwise-logical-and)
        * [ASL - arithmetic shift left](#asl---arithmetic-shift-left)
        * [ASR - arithmetic shift right](#asr---arithmetic-shift-right)
        * [BCLR - clear bit](#bclr---clear-bit)
        * [BSET - set bit](#bset---set-bit)
        * [BTST - test bit](#btst---test-bit)
        * [BRA - branch relative to PC on condition](#bra---branch-relative-to-pc-on-condition)
        * [CMP - compare](#cmp---compare)
        * [DJNZ - decrement register and jump if non-zero](#djnz---decrement-register-and-jump-if-non-zero)
        * [JMP - unconditional jump to new program location](#jmp---unconditional-jump-to-new-program-location)
        * [JR - branch relative to register on condition](#jr---branch-relative-to-register-on-condition)
        * [JRSR - jump to subroutine relative to register on condition](#jrsr---jump-to-subroutine-relative-to-register-on-condition)
        * [JSR - unconditional jump to subroutine](#jsr---unconditional-jump-to-subroutine)
        * [LDB - load byte from memory](#ldb---load-byte-from-memory)
        * [LDH - load half-word from memory](#ldh---load-half-word-from-memory)
        * [LDW - load word from memory](#ldw---load-word-from-memory)
        * [LMOV - long immediate move](#lmov---long-immediate-move)
        * [LMOVT - long immediate move top](#lmovt---long-immediate-move-top)
        * [LSR - logical shift right](#lsr---logical-shift-right)
        * [MOV - register move](#mov---register-move)
        * [MUL - multiply](#mul---multiply)
        * [OR - bitwise logical OR](#or---bitwise-logical-or)
        * [ROL - rotate left through carry](#rol---rotate-left-through-carry)
        * [ROR - rotate right through carry](#ror---rotate-right-through-carry)
        * [STB - store byte to memory](#stb---store-byte-to-memory)
        * [STH - store half-word to memory](#sth---store-half-word-to-memory)
        * [STW - store word from memory](#stw---store-word-from-memory)
        * [SUB - subtraction](#sub---subtraction)
        * [XOR - bitwise logical XOR](#xor---bitwise-logical-xor)
  * [The Ghyston Assembler](#the-ghyston-assembler)
        * [Assembler Directives](#assembler-directives)
        * [Comments](#comments)
        * [Macros](#macros)
        * [EQU](#equ)
        * [LABEL](#label)
        * [BYTE, HALF, WORD](#byte--half--word)
        * [ALIGN, WALIGN](#align--walign)
        * [STRINGs](#strings)
    + [Example Code](#example-code)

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

It's likely that both cores in the final system will be identical, but that's not certain. So long as the cores can share the same busses there may be good reason to mix CPU types. 

There are a couple of different CPU designs in this project to choose between.

Ghyston is the first, and currently only available CPU. This is a fully pipelined, Harvard Architecture CPU with a 24bit instruction word and a 32bit data word. The CPU is still experimental and there are many `defines in the Verilog code to enable different features and instructions. For example it can be built with either a 2 stage or a 3 stage pipeline, and several instruction types including a single cycle 18x18 multiplier are optional compile time choices.

Goram is planned to be a more sophisticated design. Again, this will be fully pipelines but will have a longer pipe and the ability to complete load/store operations out of sequence. It's likely that Goram will be a 16b instruction word/32 bit data word design, to make better use of the limited RAM in the cheaper FPGAs, but this is still under consideration.

The system will also accommodate the OPC6 and OPC7 CPUs. These CPUs are used as a reference in many comparisons for performance and FPGA utilization.

## The Ghyston CPU

### Ghyston Architecture

Ghyston is a fully pipelined Harvard Architecture machine and able to complete one instruction every cycle.

It is a 3 operand machine - most instructions can specify a destination register and either two source registers or a single source register and an immediate operand. For example

```
add	r1, r2, r3
sub	r4, r5, 0x123
```

Ghyston has a general purpose register file of 16 32bit entries. Several of these have special purposes

- R15 is an alias for the Program Counter (PC)
- R14 is used as a link register for subroutine calls
- R13 is an alias for the Processor Status Register (PSR)

The Processor Status Register holds all the condition code flags and controls interrupt operation. The bit allocation within the PSR is as follows

| Bit number | Name | Read/Write | Function |
| ---------- | ---- |---------- | ---- |
| 15 | HWI3  |   RO       | Hardware interrupt 3 |
| 14 | HWI2  |   RO       | Hardware interrupt 2 |
| 13 | HWI1  |   RO       | Hardware interrupt 1 |
| 12 | HWI0  |   RO       | Hardware interrupt 0 |
| 11 | SWI3  |   RW       | Software Interrupt 3 |
| 10 | SWI2  |   RW       | Software Interrupt 2 |
| 9  | SWI1  |   RW       | Software Interrupt 1 |
| 8  | SWI0  |   RW       | Software Interrupt 0 |
| 7  | -     |   -        | unused               |
| 6  | -     |   -        | unused               |
| 5  | -     |   -        | unused               |
| 4  | EI    |   RW       | Interrupt Enable     |
| 3  | V     |   RW       | Overflow             |
| 2  | S     |   RW       | Sign                 |
| 1  | C     |   RW       | Carry                |
| 0  | Z     |   RW       | Zero                 |

#### Condition Codes

Ghyston offers conditional branch and jump unstructions where conditions can be set according to the following table.

| Mnemonic | Equation | Description |
| -- | --- | ------ |
| EQ | Z=1 | Equal  |
| NE | Z=0 | Not equal |
| CS | C=1 | Unsigned higher or same (or carry set). |
| CC | C=0 | Unsigned lower (or carry clear). |
| MI | S=1 | Negative. The mnemonic stands for "minus". |
| PL | S=0 | Positive or zero. The mnemonic stands for "plus". |
| VS | V=1 | Signed overflow. The mnemonic stands for "V set". |
| VC | V=0 | No signed overflow. The mnemonic stands for "V clear". |
| HI | C=1 AND Z=0 | Unsigned higher. |
| LS | C=0 OR  Z=1 | Unsigned lower or same. |
| GE | S=V | Signed greater than or equal. |
| LT | S!=V | Signed less than. |
| GT | Z=0 AND S==V | Signed greater than. |
| LE | Z=1 OR S!=V | Signed less than or equal. |
| AL | 1  | Always - unconditional |


### Pipe-Lining Options

The CPU can be built either with a 3 stage or a 2 stage pipeline.

#### Three Stage Pipe Version

![Ghyston3Pipe](Ghyston3Pipe.png)

The pipe organisation is a follows

1. Instruction fetch
2. Decoding and register reads (two operands)
3. ALU execution or Data memory load/store

Stage 3 may complete one result into the register file every cycle.

Any results completed in stage 3 need to be bypassed through to the following instruction in stage 2, to avoid the need to stall the pipeline for any pair of instructions where the result of the first is used as an operand in the second. This is effectively the critical timing path for the CPU independent of any system timing paths.

#### Two Stage Pipe Version

![Ghyston2Pipe](Ghyston2Pipe.png)

The alternative two stage pipe organisation is a follows

1. Instruction fetch/Decoding and register reads (two operands)
2. ALU execution or Data memory load/store

The overall arrangement is very similar to the 3 pipe version, except that the instruction fetch and decoding/register reads has all been squashed into a single cycle. This works well when all instructions come from local memory - the overall cycle time is still limited by ALU operations bypassing through the register file to subsequent instructions. In the case where instructions are fetched from slower RAM, so some complex arrangement of difference source (e.g. TCM, cache, external memory) then it may be better to revert to the 3 pipe version, allocating an entire cycle for the instruction fetch.

The advantage of the two stage pipeline, is reduced instruction latency. Following every branch instruction, all following instruction in the pipe need to be invalidated and the pipeline starts to fill again from the first stage. The two stage pipe is quicker to refill compared with the three stage pipe.

#### Memory Handling

##### Instruction Memory					

All instruction memory addressing is WORD oriented.				

Long Call/Jump instructions can address up to 256K words with an immediate operand.	

A larger address space is addressable when using register based EAD calculations.				
					

##### Data Memory					

Ghyston is a load/store machine: only load and store instructions can access data memory.

Data memory addresses operate as follows		

- Word-wide loads and stores treat addresses as Word Addresses
- Half-wide loads and stores treat addresses as half-word addresses			
- Byte wide loads and stores treat addresses as byte addresses		

This addressing scheme is shown in the diagram below

![DataAddressing](DataAddressing.png)

Bytes are in little endian order - the least signficant byte is held in the lowest bits of a word wide memory	

Internal logic ensures that sub-words are shifted to the correct data output bits when writing to RAM.

Sub words reads always write data to the lowest significant byte(s) of a register, and zero extend higher bytes.			

All sub-word accesses must be aligned on subword boundaries. Misaligned accesses will wrap-around within the word size			

Load/Store instructions can only address up to 16K units of memory using an immediate operand but a larger address space is addressable when using registers.				
For best performance a 32bit wide memory should be directly connected to the CPU, but if restricting programs to only half or byte wide load/store operations, then a narrower memory can be used instead. In the planned system a memory controller will present a 32bit wide interface to the CPU and will deal with any slow or narrow memory accesses by stalling the CPU while assembling the required data words.	

### Ghyston Instruction Set

#### Instruction Set Summary
The following table provides a brief summary of the Ghyston instruction set.

![GhystonInstrSet](GhystonInstrSet.png)

Instructions with red background have not yet been implemented.

The following instructions have optional `defines in the code

- DJNZ
  - evaluating cycle efficiency/code reduction vs MHz and LUT usage
- MUL
  - when implemented as an 18x18 multiplier in Spartan 6, max speed is limited to ~100MHz
  - when implemented as a 32x32 in Spartan 6, max speed is limited to ~75MHz
- Shift Operations
  - a full barrel shifter is provided but still evaluating whether limiting shift distance to 0-15bits is better than a full 0-31bit shifter. In the Spartan 6 CPU, the larger distance becomes the CPU critical path.	

#### Ghyston Instruction Word Format

All instructions in the table above are mapped to one of the following instruction formats.

![GhystonInstrFormats](GhystonInstrFormats.png)

#### Instruction Set Descriptions

##### ADD - addition

```
ADD Rd, Rs1, Rs2
ADD Rd, Rs1, imm10
```

Rd <- Rs1 + operand2

Perform a 32bit addition of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |

##### AND - bitwise logical AND

```
AND Rd, Rs1, Rs2
AND Rd, Rs1, imm10
```

Rd <- Rs1 & operand2

Perform a bitwise logical AND of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is zero-extended to 32 bits, allowing a range of 0-0x3FF to be specified.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | 0 | Y |

##### ASL - arithmetic shift left

```
ASL     Rd, Rs1, Rs2
ASL     Rd, Rs1, imm

```
Rd <- (Rs1 << operand2)

Shift the contents of the register Rs1 left by the amount specified in the second operand and store in the destination register.

The carry is set to the last outgoing bit at the left hand side, with zeroes shifted into the work from the right hand side.

Shifts may be limited to 0-15 places.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | Y | Y |

##### ASR - arithmetic shift right

```
ASR     Rd, Rs1, Rs2
ASR     Rd, Rs1, imm
```
Rs <- (Rs1 >> operand2)

Shift the contents of the register Rs1 right by the amount specified in the second operand and store in the destination register.

The carry is set to the last outgoing bit at the right hand side. The original sign bit of Rs1 is replicated in the bits entering from the left hand side.

Shifts may be limited to 0-15 places.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | Y | Y |

##### BCLR - clear bit

```
BCLR     Rd, Rs1, Rs2
BCLR     Rd, Rs1, imm
```
Copy the value held in Rs1 to Rd, with the bit indexed by the second operand cleared.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

##### BSET - set bit

```
BCLR     Rd, Rs1, Rs2
BCLR     Rd, Rs1, imm

```
Copy the value held in Rs1 to Rd, with the bit indexed by the second operand set.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

##### BTST - test bit

```
BCLR     Rs1, Rs2
BCLR     Rs1, imm

```

Test the bit of Rs1 indexed by the second operand, setting the Zero bit if clear, and resetting it if set.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | x    |      | Y    |

##### BRA - branch relative to PC on condition

```
BRA <cond> Rs1
BRA <cond> imm10
```

PC <- (cond==True) ? PC + operand : PC+1

Evaluation the condition code and if true then branch to a location relative to the PC.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= imm10 < 512.

Condition codes are not affected by the branch instruction.

##### CMP - compare

```
CMP Rd, Rs1, Rs2
CMP Rd, Rs1, imm10
```

result <- Rs1 - operand2

Perform a 32bit substraction of the two operands, setting condition codes appropriately but without storing any result.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |

##### DJNZ - decrement register and jump if non-zero

```
DJNZ Rs1, Rs2
DJNZ Rs1, imm10
```
Rs1 <- Rs1 - 1 : PC <- (RS1 !=0 ) PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is non-zero, add the second operand to the PC and jump to the new address.

A 10 bit immediate can be used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

##### JMP - unconditional jump to new program location

```
JMP Rs1
JMP imm18
```

PC <- operand2

Jump directly to the new program location provided by the single operand.

An 18 bit immediate operand can be used. This is zero-extended to 32bits, allowing a numeric range of 0-262142 (ie 256K words).

Condition codes are not affected by the jump instruction.

##### JR - branch relative to register on condition

```
JR <cond> Rs1, Rs2
JR <cond> Rs1, imm10
```

PC <- (cond==True) ? Rs1 + operand2 : PC+1

Evaluate the condition code and if true then branch to a location relative to the first source register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric offset of -512 <= imm10 < 512.

The JR instruction is also used to return from subroutines, jumping to the value of the link register (R14) with zero offset. The assembler provides a 'RET Rd' synonym for this instruction.

Condition codes are not affected by jump instructions.

##### JRSR - jump to subroutine relative to register on condition

```
JRSR <cond> Rs1, Rs2
JRSR <cond> Rs1, imm10
```

Rlink <- PC+1 ; PC <- (cond==True) ? Rs1 + operand2 : PC+1

Store the location of the next instruction in the link register (R14), and then evaluate the condition code and if true then branch to a location relative to the first source register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric offset of -512 <= imm10 < 512.

Condition codes are not affected by jump instructions.

##### JSR - unconditional jump to subroutine

```
JSR Rs1
JSR imm18
```

Rlink <- PC+1 ; PC <- operand2

Store the location of the next instruction in the link register (R14) and then jump to the new program location provided by the single operand.

An 18 bit immediate operand can be used. This is zero-extended to 32bits, allowing a numeric range of 0-262142 (ie 256K words).

Condition codes are not affected by jump instructions.

##### LDB - load byte from memory

```
LDB Rd, Rs1
LDB Rd, imm14
```

Rd <- (memory[operand] & 0xFF)

Load the destination register with a zero-extended byte from the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | 0 |   | Y |

##### LDH - load half-word from memory

```
LDH Rd, Rs1
LDH Rd, imm14
```

Rd <- (memory[operand] & 0xFFFF)

Load the destination register with a zero-extended half-word from the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | 0 |   | Y |

##### LDW - load word from memory

```
LDW Rd, Rs1
LDW Rd, imm14
```

Rd <- (memory[operand] & 0xFFFF)

Load the destination register with a full word from the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

##### LMOV - long immediate move

```
MOV Rd, imm16
```

Rd <- operand & 0xFFFF

Load the destination register with an immediate value.

A 16 bit immediate is used, zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 65536.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | 0 |   | Y |

##### LMOVT - long immediate move top

```
MOVT Rd, imm16
```

Rd <- (operand & 0xFFFF) <<16 | Rd[15:0]

Load the upper half-word of the destination register with an immediate value, retaining the value already in place in the lower half.

A 16 bit immediate is used, zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 65536.

LMOV and LMOVT can be used together to load full 32bit immediate values into a register, e.g.

```
MOV     R4, 0x1234
MOVT    R4, 0x5678
```
leaves the 32bit value 0x56781234 in register R4

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

##### LSR - logical shift right

```
LSR     Rd, Rs1, Rs2
LSR     Rd, Rs1, imm
```
Rd <- (Rs1 >> operand2)

Shift the contents of the register Rs1 right by the amount specified in the second operand.

The carry is set to the last outgoing bit at the right hand side, with zeroes in the bits entering from the left hand side.

Shifts may be limited to 0-15 places.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | 0 | Y | Y |


##### MOV - register move

```
MOV Rd, Rs1
MOV Rd, imm14
```

Rd <- operand

Load the destination register with either a copy of the contents of a source register, or an immediate value.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y  |   | Y |


##### MUL - multiply

```
MUL Rd, Rs1, Rs2
MUL Rd, Rs1, imm10
```

Rd <- Rs1 * operand2

Perform an unsigned 18x18 multiplication of the two operands, truncating the result to 32bits.

A 10 bit immediate can be used for one of the operands. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 1024.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |


##### OR - bitwise logical OR

```
OR Rd, Rs1, Rs2
OR Rd, Rs1, imm10
```

Rd <- Rs1 | operand2

Perform a bitwise logical OR of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is zero-extended to 32 bits, allowing a range of 0-0x3FF to be specified.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | 0 | Y |

##### ROL - rotate left through carry

```
ROL     Rd, Rs1, Rs2
ROL     Rd, Rs1, imm
```
{Rd,C} <- {Rs1,C} ROTL operand2

Rotate the contents of the register Rs1 left, through the carry bit and by the amount specified in the second operand.

Shifts may be limited to 0-15 places.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | Y | Y |

##### ROR - rotate right through carry

```
ROR     Rd, Rs1, Rs2
ROR     Rd, Rs1, imm
```
{Rd,C} <- {Rs1,C} ROTR operand2

Rotate the contents of the register Rs1 right, through the carry bit and by the amount specified in the second operand.

Shifts may be limited to 0-15 places.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | Y | Y |

##### STB - store byte to memory

```
STB Rd, Rs1
STB Rd, imm14
```

memory[operand]  = Rd & 0xFF

Write the lowest byte of the destination register to the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

When writing to subwords in a 32b wide data RAM, byte enables are used to ensure the other bytes in the same word are left unaltered.

Condition codes are not affected by store operations.

##### STH - store half-word to memory

```
STH Rd, Rs1
STH Rd, imm14
```

memory[operand]  = Rd & 0xFFFF

Write the low half-word of the destination register to the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

When writing to subwords in a 32b wide data RAM, byte enables are used to ensure the other bytes in the same word are left unaltered.

Condition codes are not affected by store operations.

##### STW - store word from memory

```
LDW Rd, Rs1
LDW Rd, imm14
```

memory[operand] <- Rd

Write the destination register to the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition codes are not affected by store operations.

##### SUB - subtraction

```
SUB Rd, Rs1, Rs2
SUB Rd, Rs1, imm10
```

Rd <- Rs1 - operand2

Perform a 32bit substraction of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |

##### XOR - bitwise logical XOR

```
XOR Rd, Rs1, Rs2
XOR Rd, Rs1, imm10
```

Rd <- Rs1 | operand2

Perform a bitwise logical XOR of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is zero-extended to 32 bits, allowing a range of 0-0x3FF to be specified.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | 0 | Y |


## The Ghyston Assembler 

See the on-line help for up to date assembler options by running

```
python3 asm_2432.py -h

USAGE:

  asm_2432 is an assembler for the 2432 CPU

REQUIRED SWITCHES ::

  -f --filename  <filename>      specify the assembler source file

OPTIONAL SWITCHES ::

  -o --output    <filename>      specify file name for assembled code

  -g --format    <bin|hex>       set the file format for the assembled code
                                 - default is hex

  -n --nolisting                 suppress the listing to stdout while the
                                 program runs

  -s, --start_adr                sets the number of the first byte to be written
                                 out (must be even)

  -z, --size                     sets the number of bytes to be written out (must
                                 be even)

  -h --help                      print this help message

  If no output filename is provided the assembler just produces the normal
  listing output to stdout.

EXAMPLES ::

  python3 asm_2432.py -f test.s -o test.bin -g bin
```

The assembler runs in three passes

1. Expansion of macros
2. Evaluation of expressions and calculation of all labels
3. code generation

##### Assembler Directives

The assembler is based on the previous OPC project code, providing macros (including local labels), and other directive as follows

##### Comments

Comments starting with either a semi-colon or a hash symbol can be placed anywhere on a line. All text to the right hand side of the comment symbol is ignored.

The semi-colon is the preferred comment symbol. This makes it easier to combine the assembler with a preprocessor such as filepp or cpp, to handle more sophisticated macro processing and conditional code expansion.

##### Macros

```
MACRO  name ( op0, op1  ...)
   @L1:  ...
ENDMACRO
```

Macros can use local labels internally, with the label preceded by the @ sign.

The expansion of macro arguments is a simple text find and replace. Conventionally all arguments are surrounded by underscore symbols to avoid any unexpected clashes. e.g.

```
MACRO  WRDIG( _reg_or_data_ )
  mov   r1, _reg_or_data_
  add   r1, r1, 48
  jsr   oswrch
ENDMACRO
```

##### EQU

```
EQU	     	RESULTS, <python expression>
```

EQU can be used to define numeric tokens. The assembler uses the Python parser to evaluate the expression, so any valid python can be used where all other tokens or labels are considered numeric variables.

##### LABEL

```
LABEL:
```

Label definitions appear as the first field on a line, followed by a colon. 

##### BYTE, HALF, WORD

```
WORD  <python expression>, <python expression> ...
BYTE  <python expression>, <python expression> ...
HALF <python expression>, <python expression> ...
```

Data can be generated using the WORD, HALF and BYTE directives. Each of these can be followed by a comma separated series of python expressions defining the numeric values

*NB The current version of the assembler only creates data for the instruction memory - these directives are not useful in this situation, but will be more useful once the assembler is updated to generate separate code and data segments.*

##### ALIGN, WALIGN

The ALIGN, WALIGN directives are still available, forcing code to be aligned to word boundaries after any use of BYTE or STRING directives.

##### STRINGs

The assembler provides three different ways of generating string data

```
STRING     "string"
BSTRING    "string"
PBSTRING	 "string"
```

STRING distributes the string data as one ASCII character per word, filling words in ascending order with the characters from left to right.

BSTRING (Byte string) distributes the string data as one ASCII character per bytes, filling bytes from low to high, words from low to high with the characters from left to right.

PBSTRING (Pascal byte string) works as BSTRING, but precedes the STRING data with a single byte holding the string length.

*NB The current version of the assembler only creates data for the instruction memory - these directives are not useful in this situation, but will be more useful once the assembler is updated to generate separate code and data segments.*

### Example Code

The best way to show the assembler syntax is with some code. Below is a listing for the complete Pi spigot program.

```
# -----------------------------------------------------------------------------
# G h y s t o n - 2 4 3 2  * A S S E M B L E R
# -----------------------------------------------------------------------------
#
# ADDRESS : CODE   : SOURCE
#---------:--------:-----------------------------------------------------------

00000000             ;filepp: Checking for file: pi-spigot-rev.s...found!
00000000             ;filepp: Added input file: "pi-spigot-rev.s"
00000000             ;filepp: Output file:
00000000             ;filepp: Parsing pi-spigot-rev.s...
00000000                     ;;
00000000                     ;; Program to generate Pi using the Spigot Algorithm from
00000000                     ;;
00000000                     ;; http://web.archive.org/web/20110716080608/http://www.mathpropress.com/stan/bibliography/spigot.pdf
00000000                     ;;
00000000                     ;; Full 32b version, with collect-9s algorithm for correcting pre-digit overflow
00000000                     ;;
00000000                     ;; Translated from the OPC7 version.
00000000             
00000000                     ;; define this to optimize for hardware multiplier but limited to 18x18 operation
00000000             ;pi-spigot-rev.s:11: Defined "MUL18X18" to be "1"
00000000                     ;; Need to define one and only one of the following defines for the division
00000000                     ;; #define NOUNROLL_UDIV
00000000                     ;; #define UNROLL_UDIV2 1
00000000             ;pi-spigot-rev.s:15: Defined "UNROLL_UDIV4" to be "1"
00000000                     ;; #define UNROLL_UDIV8 1
00000000                     ;; #define UNROLL_UDIV16 1
00000000                     ;;  Define this if full 0-31 place shifts are implemented
00000000                     ;; #define SHIFT_32
00000000                     ;; Define this if native DJNZ is implemented
00000000             ;pi-spigot-rev.s:21: Defined "DJNZ_INSTR" to be "1"
00000000             ; MACRO   WRCH( _reg_or_data_ )
00000000             ;         mov     r1, _reg_or_data_
00000000             ;         jsr     oswrch
00000000             ; ENDMACRO
00000000             
00000000             ; MACRO   WRDIG( _reg_or_data_ )
00000000             ;         mov     r1, _reg_or_data_
00000000             ;         add     r1, r1, 48
00000000             ;         jsr     oswrch
00000000             ; ENDMACRO
00000000             
00000000             ; MACRO   HALT( )
00000000             ;         movi    r0, 0xFFFF
00000000             ;         movti   r0, 0x00FF
00000000             ;         sto     r0, r0
00000000             ; ENDMACRO
00000000             
00000000             ; MACRO   DJNZ ( _reg_, _label_)
00000000             ; ;pi-spigot-rev.s:40: Ifdef: DJNZ_INSTR defined
00000000             ;         djnz    _reg_, _reg_, _label_
00000000             ; ENDMACRO
00000000                     ; Register Map
00000000                     ; (r15  = PC)
00000000                     ; r14   = stack pointer
00000000                     ; r13   = link register
00000000                     ; r12   = inner loop counter
00000000                     ; r11   = Q (Result)
00000000                     ; r10   = denominator
00000000                     ; r9    = outer loop counter
00000000                     ; r8    = predigit
00000000                     ; r7    = remainder pointer
00000000                     ; r6    = nines counter
00000000                     ; r5    = c
00000000                     ; r3,r4 = local registers
00000000                     ; r1,r2 = temporary registers, parameters and return registers
00000000                     ; (r0   =0)
00000000             
00000000                     EQU     digits,   16          ; 16
00000000                     EQU     cols,     1+(digits*10//3)            ; 1 + (digits * 10/3)
00000000             
00000000   18d000            mov     r13,r0                ; Initialise r13 to stop PUSH/POP ever loading Xs to stack for regression runs
00000001   1fe3fe            mov     r14, 0x0FFE           ; Set stack to grow down from here for monitor
00000002   1c0001            mov     r0, output_data       ; setup a variable to point to the output data area
00000003   340000            sto.w   r0, output_ptr
00000004             
00000004   580040            jmp     start                ; Program start at 0x1000 for use with monitor/copro
00000005             
00000005                     ORG     0x100
00000100             start:
00000100   1c8000            mov     r8,0
00000101   1c4000            mov     r4,0
00000102   1c5000            mov     r5,0                 ; zero C
00000103             
00000103                     ;; trivial banner
00000103             ;        WRCH    (0x4f)
00000103   1c101f            mov     r1, 0x4f
00000104   5c0061            jsr     oswrch
00000105             ;        WRCH    (0x6b)
00000105   1e101b            mov     r1, 0x6b
00000106   5c0061            jsr     oswrch
00000107             ;        WRCH    (0x20)
00000107   1e1000            mov     r1, 0x20
00000108   5c0061            jsr     oswrch
00000109             
00000109   1c6000            mov     r6,0                    ; zero nines counter
0000010a                                                     ; Initialise remainder/denominator array using temp vars
0000010a   1c2002            mov     r2,2                    ; r2=const 2 for initialisation, used as data for rem[] and increment val
0000010b   1f3046            mov     r3,cols+remain-1        ; loop counter i starts at index = 1
0000010c   300230    L1:     sto.w   r2,r3                   ; store remainder value to pointer
0000010d   ac3301            sub     r3, r3, 1               ; next loop counter
0000010e   f40340            cmp     r3, remain-1
0000010f   471ffd            bra nz  L1
00000110             
00000110   1d9000            mov     r9,digits               ; set up outer loop counter (digits)
00000111   1cb000    L3:     mov     r11,0                   ; r11 = Q
00000112                     ;
00000112                     ; All loop counters count down from
00000112                     ; RHS of the arrays in this loop
00000112                     ;
00000112   1fc005            mov     r12,cols-1              ; r4 inner loop counter
00000113   1f7046            mov     r7,remain+cols-1
00000114   1ea01b            mov     r10,(cols-1)*2 + 1      ; initial denominator at furthest column + 2 (pre decrement before use)
00000115             
00000115   102070    L4:     ld.w    r2,r7                   ; r2 <- *remptr = r[i]
00000116             
00000116             ;pi-spigot-rev.s:105: Ifdef: MUL18X18 defined
00000116   9c120a            mul     r1, r2, 10
00000117   acaa02            sub     r10, r10, 2             ; next denominator
00000118   a01b10            add     r1,r11,r1               ; Q <- Q + (r[i]*10)
00000119   1820a0            mov     r2,r10
0000011a   5d005a            jsr     udiv1632                ; Compute Q % denom, Q // denom
0000011b   18b010            mov     r11,r1                  ; Q<- Quotient
0000011c   300270            sto.w   r2, r7                  ; rem[i] <- r2
0000011d   ac7701            sub     r7, r7, 1               ; dec remptr
0000011e   accc01            sub     r12, r12, 1             ; decr loop counter
0000011f   440f03            bra  z  L10                     ; break out if zero
00000120             
00000120             ;pi-spigot-rev.s:122: Ifdef: MUL18X18 defined
00000120   98bbc0            mul     r11, r11, r12           ; Q <- Q * i
00000121   47fff4            bra     L4                      ; loop again
00000122             
00000122   1810b0    L10:    mov     r1,r11                  ; result (Q) = C + Q//10
00000123   1c200a            mov     r2,10
00000124   5d005a            jsr     udiv1632
00000125   a0b150            add     r11,r1,r5               ; result (Q) = quotient + C
00000126   185020            mov     r5,r2                   ; (new) C = remainder from division
00000127             
00000127   f40b09            cmp     r11,9                   ; Is result a 9 ?
00000128   441f03            bra nz  L4b                     ; No, move on
00000129   a46601            add     r6, r6, 1               ; Yes, increment 9s counter
0000012a   45ff07            bra     SDCL6                   ; and continue with loop
0000012b             
0000012b   f40b0a    L4b:    cmp     r11,10                  ; Is result 10 and needing correction?
0000012c   441f09            bra nz  SDCL5                   ; if no correction needed then continue else start corrections
0000012d   a48801            add     r8, r8, 1               ; increment predigit
0000012e   1cb000            mov     r11,0                   ; Zero result
0000012f             ;        WRDIG   (r8)                    ; write predigit as ASCII
0000012f   181080            mov     r1, r8
00000130   a71100            add     r1, r1, 48
00000131   5c0061            jsr     oswrch
00000132   f40600            cmp     r6, 0
00000133   4d1f0d            bsr  nz PRINTZEROES             ; Now write out any nines as 0s
00000134   44ff0c            bra     SDCL6b
00000135             
00000135   f50900    SDCL5:  cmp     r9,digits
00000136   440f06            bra z   SDCL6a                  ; if first digit nothing to print yet
00000137             ;SDCL8:  WRDIG   (r8)                    ; write predigit as ASCII
00000137             SDCL8:
00000137   181080            mov     r1, r8
00000138   a71100            add     r1, r1, 48
00000139   5c0061            jsr     oswrch
0000013a   f40600            cmp     r6, 0
0000013b   4d1f07            bsr  nz PRINTNINES              ; Now write out any nines
0000013c             
0000013c   f4090f    SDCL6a: cmp     r9,digits-1             ; Print the decimal point if this is the first digit printed
0000013d   441f03            bra nz  SDCL6b
0000013e             ;        WRCH    (46)
0000013e   1e100e            mov     r1, 46
0000013f   5c0061            jsr     oswrch
00000140             
00000140   1880b0    SDCL6b: mov     r8,r11                  ; set predigit = Q
00000141   ac9901    SDCL6:  sub     r9, r9, 1               ; dec loop counter
00000142   441fff            bra nz  L3
00000143             
00000143             ;SDCL7:  WRDIG    (r8)                    ; Print last predigit (ASCII) and any nines we are holding
00000143             SDCL7:
00000143   181080            mov     r1, r8
00000144   a71100            add     r1, r1, 48
00000145   5c0061            jsr     oswrch
00000146   f40600            cmp     r6, 0
00000147   4c1f0b            bsr  nz PRINTNINES
00000148             
00000148             L7b:
00000148             ;        WRCH    (10)                   ; Print Newline to finish off
00000148   1c100a            mov     r1, 10
00000149   5c0061            jsr     oswrch
0000014a             ;        WRCH    (13)
0000014a   1c100d            mov     r1, 13
0000014b   5c0061            jsr     oswrch
0000014c             
0000014c             
0000014c             ;END:    HALT ()
0000014c             END:
0000014c   6f0fff            movi    r0, 0xFFFF
0000014d   73003f            movti   r0, 0x00FF
0000014e   300000            sto     r0, r0
0000014f   47fffd            bra     END
00000150             
00000150             
00000150                     ; -----------------------------------------------------------------
00000150                     ;
00000150                     ; PRINTZEROES/PRINTNINES
00000150                     ;
00000150                     ; Print a string of nines or zeroes depending on the entry point.
00000150                     ; The number of digits is given by the value in r6 on entry.
00000150                     ;
00000150                     ; Entry
00000150                     ; - R6 holds a non-zero number of digits to print
00000150                     ; - R14 holds return address
00000150                     ;
00000150                     ; Exit
00000150                     ; - R6 holds zero
00000150                     ; - R2, R1, R0 used as workspace and trashed (inc by oswrch)
00000150                     ; - all other registers preserved
00000150                     ; ------------------------------------------------------------------
00000150             PRINTZEROES:
00000150   1f2000            mov     r2, 48
00000151   44ff02            bra     PZN0
00000152             PRINTNINES:
00000152   1f2009            mov     r2, 48+9
00000153   1830e0    PZN0:   mov     r3, r14         ; save return address before nested calls to oswrch
00000154   181020    PZN1:   mov     r1, r2
00000155   5c0061            jsr     oswrch
00000156             ;        DJNZ    (r6, PZN1)
00000156             ;pi-spigot-rev.s:40: Ifdef: DJNZ_INSTR defined
00000156   5766fe            djnz    r6, r6, PZN1
00000157   44f300            ret     r3
00000158             
00000158             
00000158             ;pi-spigot-rev.s:207: Ifndef: MUL18X18 defined
00000158             	;; -----------------------------------------------------------------
00000158             	;;
00000158             	;; udiv32 (udiv16)
00000158             	;;
00000158             	;; Divide 32(16) bit N by 32(16) bit D and return integer dividend and remainder
00000158             	;;
00000158             	;; Entry
00000158             	;; - R1 holds N (in lower 16b for udiv 16)
00000158             	;; - R2 holds D
00000158             	;; - R14 holds return address
00000158             	;;
00000158             	;; Exit
00000158             	;; - R1 holds Quotient
00000158             	;; - R2 holds remainder
00000158             	;; - C = 0 if successful ; C = 1 if divide by zero
00000158             	;; - R3,R0 used as workspace and trashed
00000158             	;; - all other registers preserved
00000158             	;;
00000158             	;; Register Usage
00000158             	;; - R1 = N:Quotient (N shifts out of LHS/Q in from RHS)
00000158             	;; - R2 = Divisor
00000158             	;; - R3 = Remainder
00000158             	;; - R0 = loop counter
00000158             	;; -----------------------------------------------------------------
00000158             	;;
00000158             	;; For 16b operation, N must be moved to the upper 16 bits of R1 to
00000158             	;; start so that left shifts immediately move valid bits into the carry.
00000158             	;;
00000158             	;; Routine returns on divide by zero with carry flag set.
00000158             	;;
00000158             	;; ------------------------------------------------------------------
00000158             
00000158             ; MACRO  DIVSTEP ( )
00000158             ; 	asl     r1, r1, 1       ; left shift N with MSB exiting into carry
00000158             ; 	rol     r3, r3, 1       ; left shift R and import carry into LSB
00000158             ; 	cmp     r3, r2          ; compare R with D
00000158             ; 	bra  mi @next           ; skip ahead if negative ..
00000158             ; 	sub     r3, r3, r2      ; ..otherwise do subtract for real..
00000158             ; 	add     r1, r1, 1       ; ..and increment quotient
00000158             ; @next:
00000158             ; ENDMACRO
00000158             
00000158             udiv32:
00000158   620000    	movi    r0,32           ; loop counter
00000159   44ff08            bra     udiv_0
0000015a                     ;; Determine whether to use 16 or 32 bit division depending on whether
0000015a                     ;; any bits in the upper half-word of either operatnd are set
0000015a             udiv1632:
0000015a   880120            or      r0, r1, r2
0000015b             ;pi-spigot-rev.s:292: Ifdef: SHIFT_32 not defined
0000015b   bc0008            lsr     r0, r0, 8
0000015c   bc0008            lsr     r0, r0, 8
0000015d   471ffb            bra  nz udiv32
0000015e             udiv16:
0000015e   610000    	movi    r0,16           ; loop counter
0000015f             ;pi-spigot-rev.s:301: Ifdef: SHIFT_32 not defined
0000015f   cc1108            asl     r1, r1, 8
00000160   cc1108            asl     r1, r1, 8
00000161             udiv_0:
00000161   603000    	movi    r3,0           ; Initialise R
00000162   f40200    	cmp     r2,0           ; check D != 0
00000163   440e00    	ret  z  r14            ; bail out if zero (and carry will be set also)
00000164             ;pi-spigot-rev.s:311: Ifdef: NOUNROLL_UDIV not defined
00000164             ;pi-spigot-rev.s:315: Ifdef: UNROLL_UDIV2 not defined
00000164             ;pi-spigot-rev.s:321: Ifdef: UNROLL_UDIV4 defined
00000164   bc0002            lsr     r0,r0,2         ; divide loop counter by 4
00000165             udiv_1:
00000165             ;        DIVSTEP ()
00000165   cc1101    	asl     r1, r1, 1       ; left shift N with MSB exiting into carry
00000166   d43301    	rol     r3, r3, 1       ; left shift R and import carry into LSB
00000167   f00320    	cmp     r3, r2          ; compare R with D
00000168   444f03    	bra  mi DIVSTEP_11next           ; skip ahead if negative ..
00000169   a83320    	sub     r3, r3, r2      ; ..otherwise do subtract for real..
0000016a   a41101    	add     r1, r1, 1       ; ..and increment quotient
0000016b             DIVSTEP_11next:
0000016b             ;        DIVSTEP ()
0000016b   cc1101    	asl     r1, r1, 1       ; left shift N with MSB exiting into carry
0000016c   d43301    	rol     r3, r3, 1       ; left shift R and import carry into LSB
0000016d   f00320    	cmp     r3, r2          ; compare R with D
0000016e   444f03    	bra  mi DIVSTEP_12next           ; skip ahead if negative ..
0000016f   a83320    	sub     r3, r3, r2      ; ..otherwise do subtract for real..
00000170   a41101    	add     r1, r1, 1       ; ..and increment quotient
00000171             DIVSTEP_12next:
00000171             ;        DIVSTEP ()
00000171   cc1101    	asl     r1, r1, 1       ; left shift N with MSB exiting into carry
00000172   d43301    	rol     r3, r3, 1       ; left shift R and import carry into LSB
00000173   f00320    	cmp     r3, r2          ; compare R with D
00000174   444f03    	bra  mi DIVSTEP_13next           ; skip ahead if negative ..
00000175   a83320    	sub     r3, r3, r2      ; ..otherwise do subtract for real..
00000176   a41101    	add     r1, r1, 1       ; ..and increment quotient
00000177             DIVSTEP_13next:
00000177             ;        DIVSTEP ()
00000177   cc1101    	asl     r1, r1, 1       ; left shift N with MSB exiting into carry
00000178   d43301    	rol     r3, r3, 1       ; left shift R and import carry into LSB
00000179   f00320    	cmp     r3, r2          ; compare R with D
0000017a   444f03    	bra  mi DIVSTEP_14next           ; skip ahead if negative ..
0000017b   a83320    	sub     r3, r3, r2      ; ..otherwise do subtract for real..
0000017c   a41101    	add     r1, r1, 1       ; ..and increment quotient
0000017d             DIVSTEP_14next:
0000017d             ;pi-spigot-rev.s:329: Ifdef: UNROLL_UDIV8 not defined
0000017d             ;pi-spigot-rev.s:341: Ifdef: UNROLL_UDIV16 not defined
0000017d             ;        DJNZ    (r0,udiv_1)
0000017d             ;pi-spigot-rev.s:40: Ifdef: DJNZ_INSTR defined
0000017d   5600f8            djnz    r0, r0, udiv_1
0000017e   801110    	and     r1, r1, r1      ; clear carry
0000017f   182030    	mov     r2, r3          ; put remainder into r2 for return
00000180   44fe00    	ret     r14
00000181                     ; --------------------------------------------------------------
00000181                     ;
00000181                     ; oswrch
00000181                     ;
00000181                     ; Output a single ascii character to the uart
00000181                     ;
00000181                     ; Entry:
00000181                     ;       r1 is the character to output
00000181                     ; Exit:
00000181                     ;       r2 used as temporary
00000181                     ; ---------------------------------------------------------------
00000181             oswrch:
00000181             oswrch_loop:
00000181   140000            ld.w    r0, output_ptr
00000182   300100            sto.w   r1, r0
00000183   a40001            add     r0, r0, 1
00000184   340000            sto.w   r0, output_ptr
00000185   44fe00            ret     r14
00000186             
00000186             
00000186                     ; DATA MEM defines
00000186                     EQU     output_ptr,              0
00000186                     EQU     output_data,             1
00000186                     EQU     remain_minus_one,        0x100
00000186                     EQU     remain,                  0x101
00000186             
00000186             
00000186             ;pi-spigot-rev.s:391: Parsing pi-spigot-rev.s done. (391 lines processed)

Assembled 139 words of code with 0 errors and 0 warnings.

Symbol Table:

DIVSTEP_11next                   0x0000016B (00000363)
DIVSTEP_12next                   0x00000171 (00000369)
DIVSTEP_13next                   0x00000177 (00000375)
DIVSTEP_14next                   0x0000017D (00000381)
END                              0x0000014C (00000332)
L1                               0x0000010C (00000268)
L10                              0x00000122 (00000290)
L3                               0x00000111 (00000273)
L4                               0x00000115 (00000277)
L4b                              0x0000012B (00000299)
L7b                              0x00000148 (00000328)
PC                               0x00000187 (00000391)
PRINTNINES                       0x00000152 (00000338)
PRINTZEROES                      0x00000150 (00000336)
PZN0                             0x00000153 (00000339)
PZN1                             0x00000154 (00000340)
SDCL5                            0x00000135 (00000309)
SDCL6                            0x00000141 (00000321)
SDCL6a                           0x0000013C (00000316)
SDCL6b                           0x00000140 (00000320)
SDCL7                            0x00000143 (00000323)
SDCL8                            0x00000137 (00000311)
cols                             0x00000036 (00000054)
digits                           0x00000010 (00000016)
oswrch                           0x00000181 (00000385)
oswrch_loop                      0x00000181 (00000385)
output_data                      0x00000001 (00000001)
output_ptr                       0x00000000 (00000000)
remain                           0x00000101 (00000257)
remain_minus_one                 0x00000100 (00000256)
start                            0x00000100 (00000256)
udiv16                           0x0000015E (00000350)
udiv1632                         0x0000015A (00000346)
udiv32                           0x00000158 (00000344)
udiv_0                           0x00000161 (00000353)
udiv_1                           0x00000165 (00000357)



```

