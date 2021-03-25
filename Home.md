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

- [Ghyston & Goram - CPUs for FPGAs](#ghyston---goram---cpus-for-fpgas)
  * [Status](#status)
  * [System Plan](#system-plan)
  * [The CPU Cores](#the-cpu-cores)
  * [The Ghyston CPU](#the-ghyston-cpu)
    + [Ghyston Architecture](#ghyston-architecture)
      - [Condition Codes](#condition-codes)
    + [Pipe-Line Options](#pipe-line-options)
      - [Three Stage Pipe Version](#three-stage-pipe-version)
      - [Two Stage Pipe Version](#two-stage-pipe-version)
    + [Ghyston Instruction Word Format](#ghyston-instruction-word-format)
    + [Ghyston Instruction Set](#ghyston-instruction-set)
      - [ADD - addition](#add---addition)
      - [AND - bitwise logical AND](#and---bitwise-logical-and)
      - [ASL - arithmetic shift left](#asl---arithmetic-shift-left)
      - [ASR - arithmetic shift right](#asr---arithmetic-shift-right)
      - [BCLR - clear bit](#bclr---clear-bit)
      - [BSET - set bit](#bset---set-bit)
      - [BTST - test bit](#btst---test-bit)
      - [CMP - compare](#cmp---compare)
      - [DJNZ - decrement register and jump if non-zero](#djnz---decrement-register-and-jump-if-non-zero)
      - [JMP - unconditional jump to new program location](#jmp---unconditional-jump-to-new-program-location)
      - [JR - branch relative to register on condition](#jr---branch-relative-to-register-on-condition)
      - [JRSR - jump to subroutine relative to register on condition](#jrsr---jump-to-subroutine-relative-to-register-on-condition)
      - [JSR - unconditional jump to subroutine](#jsr---unconditional-jump-to-subroutine)
      - [LD - load word from memory](#ld---load-word-from-memory)
      - [LSR - logical shift right](#lsr---logical-shift-right)
      - [MOV - register move](#mov---register-move)
      - [MOVI - long immediate move](#movi---long-immediate-move)
      - [MOVTI - long immediate move top](#movti---long-immediate-move-top)
      - [MUL - multiply](#mul---multiply)
      - [NEG - Negate - 2's complement inversion](#neg---negate---2-s-complement-inversion)
      - [OR - bitwise logical OR](#or---bitwise-logical-or)
      - [ROL - rotate left through carry](#rol---rotate-left-through-carry)
      - [ROR - rotate right through carry](#ror---rotate-right-through-carry)
      - [STO - store word to memory](#sto---store-word-to-memory)
      - [SUB - subtraction](#sub---subtraction)
      - [XOR - bitwise logical XOR](#xor---bitwise-logical-xor)
      - [ZLOOP - Zero Overhead Loop](#zloop---zero-overhead-loop)
    + [Provisional Instructions](#provisional-instructions)
  * [The Ghyston Assembler](#the-ghyston-assembler)
    + [Instruction Synonyms](#instruction-synonyms)
    + [Assembler Directives](#assembler-directives)
      - [Comments](#comments)
      - [Macros](#macros)
      - [CODE](#code)
      - [DATA](#data)
      - [EQU](#equ)
      - [LABEL](#label)
      - [BYTE, HALF, WORD](#byte--half--word)
      - [ALIGN, WALIGN](#align--walign)
      - [STRINGs](#strings)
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

Goram is planned to be a more sophisticated design. Again, this will be fully pipelined but will have a longer pipe and the ability to complete load/store operations out of sequence. Goram will be a 16b instruction word/32 bit data word design, to make better use of the limited RAM in the cheaper FPGAs.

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


### Pipe-Line Options

The CPU can be built either with a 3 stage or a 2 stage pipeline.

#### Three Stage Pipe Version

![Ghyston3Pipe](Ghyston3Pipe.png)

The pipe organisation is as follows

1. Instruction fetch
2. Decoding and register reads (two operands)
3. ALU execution or Data memory load/store

Stage 3 may complete one result into the register file every cycle.

Any results completed in stage 3 need to be bypassed through to the following instruction in stage 2, to avoid the need to stall the pipeline for any pair of instructions where the result of the first is used as an operand in the second. This is effectively the critical timing path for the CPU independent of any system timing paths.

#### Two Stage Pipe Version

![Ghyston2Pipe](Ghyston2Pipe.png)

The alternative two stage pipe organisation is as follows

1. Instruction fetch/Decoding and register reads (two operands)
2. ALU execution or Data memory load/store

The overall arrangement is very similar to the 3 pipe version, except that the instruction fetch and decoding/register reads have all been squashed into a single cycle. This works well when all instructions come from local memory - the overall cycle time is still limited by ALU operations bypassing through the register file. In the case where instructions are fetched from slower RAM, or some complex arrangement of different sources (e.g. TCM, cache, external memory) then it may be better to revert to the 3 pipe version, allocating an entire cycle for the instruction fetch.

The advantage of the two stage pipeline, is reduced instruction latency.

Following every branch taken, all instructions already in the pipe need to be invalidated and the pipeline starts to fill again from the first stage. The two stage pipe is obviously quicker to refill than the three stage pipe.

### Ghyston Instruction Word Format

All instructions are mapped to one of the following instruction formats.

![GhystonInstrFormats](GhystonInstrFormats.png)

### Ghyston Instruction Set

#### ADD - addition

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

------

#### AND - bitwise logical AND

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

------

#### ASL - arithmetic shift left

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

------

#### ASR - arithmetic shift right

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

------

#### BCLR - clear bit

```
BCLR     Rd, Rs1, Rs2
BCLR     Rd, Rs1, imm
```
Copy the value held in Rs1 to Rd, with the bit indexed by the second operand cleared.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

------

#### BSET - set bit

```
BSET     Rd, Rs1, Rs2
BSET     Rd, Rs1, imm
```
Copy the value held in Rs1 to Rd, with the bit indexed by the second operand set.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y |   | Y |

------

#### BTST - test bit

```
BTST     Rs1, Rs2
BTST     Rs1, imm
```

Test the bit of Rs1 indexed by the second operand, setting the Zero bit if clear, and resetting it if set.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | x    |      | Y    |

------

#### CMP - compare

```
CMP Rd, Rs1, Rs2
CMP Rd, Rs1, imm10
```

result <- Rs1 - operand2

Perform a 32bit substraction of the two operands, setting condition codes appropriately but without storing any result.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

The Carry flag is treated as a 'borrow' for this instruction. If Rs1 < Rs2|Imm10 then carry out is reset ; if Rs1 >= Rs2|Imm10 then carry out is set.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |

------

#### DJCC - decrement register and jump if carry clear

_PROVISIONAL INSTRUCTION_

```
DJCC Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result < 0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the outgoing carry is clear, add the second operand to the PC and jump to the new address. 

Following a subtract or compare the carry is treated as 'not borrow', so the carry will be set if the result is greater than or equal to zero and clear if less than zero. This instruction can also be thought of as 'decrement-and-jump-if-less-than-zero'.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJCS - decrement register and jump if zero

_PROVISIONAL INSTRUCTION_

```
DJCS Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result >=0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the outgoing carry is set, add the second operand to the PC and jump to the new address.

Following a subtract or compare the carry is treated as 'not borrow', so the carry will be set if the result is greater than or equal to zero and clear if less than zero. This instruction can also be thought of as 'decrement-and-jump-if-greater-than-or-equal-to-zero'.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJNZ - decrement register and jump if non-zero

_PROVISIONAL INSTRUCTION_

```
DJNZ Rs1, imm10
```
result - Rs-1 ; Rs = result ; PC <- (result !=0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is non-zero, add the second operand to the PC and jump to the new address.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJZ - decrement register and jump if zero

_PROVISIONAL INSTRUCTION_

```
DJZ Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result ==0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is non-zero, add the second operand to the PC and jump to the new address.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### JMP - unconditional jump to new program location

```
JMP Rs1
JMP imm18
```

PC <- operand2

Jump directly to the new program location provided by the single operand.

An 18 bit immediate operand can be used. This is zero-extended to 32bits, allowing a numeric range of 0-262142 (ie 256K words).

Condition codes are not affected by the jump instruction.

------

#### JR - branch relative to register on condition

```
JR <cond> Rs1, Rs2
JR <cond> Rs1, imm10
```

PC <- (cond==True) ? Rs1 + operand2 : PC+1

Evaluate the condition code and if true then branch to a location relative to the first source register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric offset of -512 <= imm10 < 512.

Most often the jump is made relative to the PC (R15). 

Condition codes are not affected by jump instructions.

------

#### JRSR - jump to subroutine relative to register on condition

```
JRSR <cond> Rs1, Rs2
JRSR <cond> Rs1, imm10
```

Rlink <- PC+1 ; PC <- (cond==True) ? Rs1 + operand2 : PC+1

Store the location of the next instruction in the link register (R14), and then evaluate the condition code and if true then branch to a location relative to the first source register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric offset of -512 <= imm10 < 512.

Condition codes are not affected by jump instructions.

------

#### JSR - unconditional jump to subroutine

```
JSR Rs1
JSR imm18
```

Rlink <- PC+1 ; PC <- operand2

Store the location of the next instruction in the link register (R14) and then jump to the new program location provided by the single operand.

An 18 bit immediate operand can be used. This is zero-extended to 32bits, allowing a numeric range of 0-262142 (ie 256K words).

Condition codes are not affected by jump instructions.

------

#### LD - load word from memory

```
LD Rd, Rs1
LD Rd, imm14
```

Rd <- (memory[operand] & 0xFFFF)

Load the destination register with a full word from the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   |   |   |   |

Flags are not changed by load operations

------

#### LSR - logical shift right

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


------

#### MOV - register move

```
MOV Rd, Rs1
```

Rd <- operand

Load the destination register with either a copy of the contents of a source register.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y  |   | Y |

------

#### MOVI - long immediate move

```
MOVI Rd, imm16
```

Rd <- operand & 0xFFFF

Load the destination register with an immediate value.

A 16 bit immediate is used, zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 65536.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | 0    |      | Y    |

------

#### MOVTI - long immediate move top

```
MOVTI Rd, imm16
```

Rd <- (operand & 0xFFFF) <<16 | Rd[15:0]

Load the upper half-word of the destination register with an immediate value, retaining the value already in place in the lower half.

A 16 bit immediate is used, zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 65536.

MOVI and LMOVTI can be used together to load full 32bit immediate values into a register, e.g.

```
MOVI     R4, 0x1234
MOVTI    R4, 0x5678
```

leaves the 32bit value 0x56781234 in register R4

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

------

#### MUL - multiply

_PROVISIONAL INSTRUCTION_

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

------

#### NEG - Negate - 2's complement inversion

_PROVISIONAL INSTRUCTION_

```
NEG Rd, Rs1
```

Rd <- - Rs1

Perform a two's complement inversion of the data in Rs1 and write the result to Rd.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|  Y   | Y    |  Y   | Y    |

------

#### NOT - bitwise logical NOT

_PROVISIONAL INSTRUCTION_

```
NOT Rd, Rs1
```

Rd <- - ~Rs1

Perform a one's complement inversion of the data in Rs1 and write the result to Rd.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    | 0    | Y    |

------

#### OR - bitwise logical OR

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

------

#### ROL - rotate left through carry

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

------

#### ROR - rotate right through carry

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

------

#### STO - store word to memory

```
STO Rd, Rs1
STO Rd, imm14
```

memory[operand] <- Rd

Write the destination register to the memory location pointed to by the source operand.

A 14 bit immediate can be used. This is zero-extended to 32 bits, allowing a numeric range of 0 <= immediate < 16384.

Condition codes are not affected by store operations.

------

#### SUB - subtraction

```
SUB Rd, Rs1, Rs2
SUB Rd, Rs1, imm10
```

Rd <- Rs1 - operand2

Perform a 32bit substraction of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

The Carry flag is treated as a 'borrow' for this instruction. If Rs1 < Rs2|Imm10 then carry out is reset ; if Rs1 >= Rs2|Imm10 then carry out is set.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
| Y | Y | Y | Y |

------

#### XOR - bitwise logical XOR

```
XOR Rd, Rs1, Rs2
XOR Rd, Rs1, imm10
```

Rd <- ~ (Rs1 ^ operand2)

Perform a bitwise logical XOR of the two operands and store the result in the destination register. Bits are resolved according to the following table

| Rs1 |  Operand 2 | Result |
| --- | ---------- | ------ |
|  0   |      0    |   0   |
|  0   |      1    |   1   |
|  1   |      0    |   1   |
|  1   |      1    |   0   |

A 10 bit immediate can be used for one of the operands. This is zero-extended to 32 bits, allowing a range of 0-0x3FF to be specified.

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   | Y | 0 | Y |


------

#### ZLOOP - Zero Overhead Loop

```
zloop imm10
```

All instructions between the zloop instruction and the specified label are repeated endlessly unless either a conditional branch instruction included inside the loop triggers a jump outside of the loop address range, or unless an interrupt is received. In the latter case the interrupt may return back into the loop after servicing, in which case looping will continue.

Example usage in assembler:

```
         zloop    endLoop
         instr_1
         instr_2
         ..
         instr_n
endLoop:
```

The key advantage of the zero-overhead loop is that the processor pipeline does not need to be flushed when branching back from the bottom of the loop to the top. The PC will always wrap-around the loop, so as later instructions in the loop are executing the pipestages will be filling with instructions from the top of the loop. In contrast a conventional loop will be filling the pipeline with instructions after the last branch instruction until that instruction is executed, at which time the pipeline is invalid and needs to refill. 

The zloop saves a number of cycles equal to the processor pipeline depth when compared with a conventional branch instruction implementing the same loop. This can be significant for tight loops. For example, in the Ghyston three-stage pipeline, performance of a 3 instruction loop is effectively doubled; performance of a 7 instruction loop improves by 30%.

Use of the zloop instruction is subject to a few restrictions:

1. only one zloop can be active at any one time - it's not possible to nest zloops
2. a zloop must have at minimum N-1 instructions between the zloop instruction and the end label, where N is depth of the CPU's pipeline
   - the Ghyston two pipe configuration can have just a single instruction in the loop
   - the Ghyston three pipe configuration needs at least two instructions in the loop
3. the last instruction in a zloop must not be a JSR
   - a return from a JSR as the last instruction is effectively a jump out of the loop to the instruction immediately following

Condition Codes

| V | S | C | Z |
| - | - | - | - |
|   |   |   |   |

Condition codes are unaffected by the zloop instruction.

### Provisional Instructions

Several instructions in the list above are marked as provisional. These may eventually be dropped from the instruction set if they
don't provide sufficient benefit for the cost in MHz or FPGA resources for implementing them.

For example, although a barrel shifter is defined, implementing one with a full 0-31 bit shift distance becomes a critical timing path item. Reducing the maximum shift distance to the range 0-15 looks like a better choice.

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

  -d --data      <filename>      specify file name for data segment
                                 - if not supplied data will use the same filename
                                   as the code, but with a .data suffix

  -g --format    <bin|hex>       set the file format for the assembled code and data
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

### Instruction Synonyms

The assembler provides a number of synonyms which can be used to save some typing and make the intentions of the code clearer.

| Synonym        | Equivalent Code    | Notes |
| -------------- | ------------------ | ----- |
| BRA [Rs or Imm]   | JR AL R15,[Rs or Imm] | Branch unconditionally relative to PC |
| BRA CC [Rs or Imm]   | JR CC R15,[Rs or Imm] | Branch conditionally relative to PC |
| RET [Rs]       | JR AL Rs           | Return from subroutine using Rlink (R14) unless another register is specified |
| MOV Rd, imm | MOVI Rd, Imm | load register with 16b immediate value |

### Assembler Directives

The assembler is based on the previous OPC project code, providing macros (including local labels), and other directive as follows

#### Comments

Comments starting with either a semi-colon or a hash symbol can be placed anywhere on a line. All text to the right hand side of the comment symbol is ignored.

The semi-colon is the preferred comment symbol. This makes it easier to combine the assembler with a preprocessor such as filepp or cpp, to handle more sophisticated macro processing and conditional code expansion.

#### Macros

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

#### CODE

```
CODE
```

CODE switches the assembler to use the code segment of memory. The assembler starts in this mode
if the keyword is omitted.

Warnings are produced when data-oriented directives, such as STRING, are assembled into the code segment.

#### DATA

```
DATA [integer expression]
```

DATA switches the assembler to use the data segment of memory. Optionally an integer expression can be provided with this directive to reserve a number of words in the data space, incrementing the data pointer appropriately.

Warnings are produced when code is assembled into the DATA segment.

#### EQU

```
EQU	     	RESULTS, <python expression>
```

EQU can be used to define numeric tokens. The assembler uses the Python parser to evaluate the expression, so any valid python can be used where all other tokens or labels are considered numeric variables.

#### LABEL

```
LABEL:
```

Label definitions appear as the first field on a line, followed by a colon. 

#### BYTE, HALF, WORD

```
WORD  <python expression>, <python expression> ...
BYTE  <python expression>, <python expression> ...
HALF <python expression>, <python expression> ...
```

Data can be generated using the WORD, HALF and BYTE directives. Each of these can be followed by a comma separated series of python expressions defining the numeric values

#### ALIGN, WALIGN

The ALIGN, WALIGN directives are still available, forcing code to be aligned to word boundaries after any use of BYTE or STRING directives.

#### STRINGs

The assembler provides three different ways of generating string data

```
STRING          "string\0"
BSTRING         "string\0"
PBSTRING	"string"
```

STRING distributes the string data as one ASCII character per word, filling words in ascending order with the characters from left to right.

BSTRING (Byte string) distributes the string data as one ASCII character per bytes, filling bytes from low to high, words from low to high with the characters from left to right.

PBSTRING (Pascal byte string) works as BSTRING, but precedes the STRING data with a single byte holding the string length.

### Example Code

The best way to show the assembler syntax is with some code. Below is an assembled listing for the "Hello, World" test program.

```
# -----------------------------------------------------------------------------
# G h y s t o n - 2 4 3 2  * A S S E M B L E R
# -----------------------------------------------------------------------------
#
# ADDRESS : CODE   : SOURCE
#---------:--------:-----------------------------------------------------------

00000000 C            ;filepp: Checking for file: hello.s...found!
00000000 C            ;filepp: Added input file: "hello.s"
00000000 C            ;filepp: Output file:
00000000 C            ;filepp: Parsing hello.s...
00000000 C                    ;; Hello World
00000000 C                    ;;
00000000 C                    ;; Simple test of string handling
00000000 C            ;hello.s:4: Checking for file: options.h...found!
00000000 C            ;hello.s:4: Including file: "options.h"
00000000 C            ;options.h:4: Parsing options.h...
00000000 C            
00000000 C            
00000000 C                    ;; Assembler options files
00000000 C            
00000000 C                    ;; define this to optimize for hardware multiplier but limited to 18x18 operation
00000000 C                    ;; #define MUL18X18 1
00000000 C                    ;; Need to define one and only one of the following defines for the division
00000000 C                    ;; #define NOUNROLL_UDIV
00000000 C                    ;; #define UNROLL_UDIV2 1
00000000 C            ;options.h:10: Defined "UNROLL_UDIV4" to be "1"
00000000 C                    ;; #define UNROLL_UDIV8 1
00000000 C                    ;;  Define this if full 0-31 place shifts are implemented
00000000 C                    ;; #define SHIFT_32
00000000 C                    ;; Define this if native DJNZ is implemented
00000000 C                    ;; #define DJNZ_INSTR 1
00000000 C                    ;; Define this if NEG instr is implemented
00000000 C                    ;; #define NEG_INSTR 1
00000000 C            ;options.h:17: Parsing options.h done. (17 lines processed)
00000000 C            ;hello.s:4: Parsing returned to hello.s at line 4
00000000 C            ;hello.s:5: Checking for file: macros.h...found!
00000000 C            ;hello.s:5: Including file: "macros.h"
00000000 C            ;macros.h:5: Parsing macros.h...
00000000 C            ; MACRO   WRCH( _reg_or_data_ )
00000000 C            ;         mov     r1, _reg_or_data_
00000000 C            ;         jsr     oswrch
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   WRDIG( _reg_or_data_ )
00000000 C            ;         mov     r1, _reg_or_data_
00000000 C            ;         add     r1, r1, 48
00000000 C            ;         jsr     oswrch
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   HALT( )
00000000 C            ;         movi    r0, 0xFFFF
00000000 C            ;         movti   r0, 0x00FF
00000000 C            ;         sto     r0, r0
00000000 C            ; @end:   bra     @end
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   DJNZ ( _reg_, _label_)
00000000 C            ; ;macros.h:20: Ifdef: DJNZ_INSTR not defined
00000000 C            ;         sub     _reg_, _reg_, 1
00000000 C            ;         bra nz  _label_
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   PUSH( _data_)
00000000 C            ;         sub     r12, r12, 1
00000000 C            ;         sto     _data_, r12
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   POP( _data_ )
00000000 C            ;         ld      _data_, r12
00000000 C            ;         add     r12, r12, 1
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   PUSHALL()
00000000 C            ;         PUSH (r14)
00000000 C            ;         PUSH (r11)
00000000 C            ;         PUSH (r10)
00000000 C            ;         PUSH ( r9)
00000000 C            ;         PUSH ( r8)
00000000 C            ;         PUSH ( r7)
00000000 C            ;         PUSH ( r6)
00000000 C            ;         PUSH ( r5)
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   POPALL()
00000000 C            ;         POP ( r5)
00000000 C            ;         POP ( r6)
00000000 C            ;         POP ( r7)
00000000 C            ;         POP ( r8)
00000000 C            ;         POP ( r9)
00000000 C            ;         POP (r10)
00000000 C            ;         POP (r11)
00000000 C            ;         POP (r14)
00000000 C            ; ENDMACRO
00000000 C            
00000000 C            ; MACRO   PRINT_NL ()
00000000 C            ;         WRCH(10)
00000000 C            ;         WRCH(13)
00000000 C            ; ENDMACRO
00000000 C            ;macros.h:63: Parsing macros.h done. (63 lines processed)
00000000 C            ;hello.s:5: Parsing returned to hello.s at line 5
00000000 C            
00000000 C                    ORG     0x0000
00000000 C  63c07f            movi    r12, stack_top
00000001 C            
00000001 C  601000            movi    r1, msg
00000002 C  5c0007            jsr     sprint
00000003 C            
00000003 C            ;        HALT    ()
00000003 C  6f0fff            movi    r0, 0xFFFF
00000004 C  73003f            movti   r0, 0x00FF
00000005 C  300000            sto     r0, r0
00000006 C  44ff00    HALT_0end:   bra     HALT_0end
00000007 C            
00000007 C                    ; --------------------------------------------------------------
00000007 C                    ;
00000007 C                    ; sprint
00000007 C                    ;
00000007 C                    ; Print a string to stdout
00000007 C                    ;
00000007 C                    ; Entry:
00000007 C                    ;       r1 is the address of a zero terminated string to print
00000007 C                    ; Exit:
00000007 C                    ;       r0-r5 trashed
00000007 C                    ; ---------------------------------------------------------------
00000007 C            sprint:
00000007 C            ;        PUSH    (r14, r12)
00000007 C  accc01            sub     r12, r12, 1
00000008 C  300ec0            sto     r14, r12
00000009 C  183010            mov     r3, r1
0000000a C  604004    spl1:   mov     r4, 4
0000000b C  105030            ld      r5, r3
0000000c C  87153f    spl2:   and     r1, r5, 0xFF
0000000d C  440f07            bra  z  spl3
0000000e C  5d0007            jsr     oswrch
0000000f C  bc5508            lsr     r5, r5, 8
00000010 C            ;        DJNZ    (r4, spl2)
00000010 C            ;macros.h:20: Ifdef: DJNZ_INSTR not defined
00000010 C  ac4401            sub     r4, r4, 1
00000011 C  471ffb            bra nz  spl2
00000012 C  a43301            add     r3, r3, 1
00000013 C  47fff7            bra     spl1
00000014 C            ;spl3:   POP     (r14,r12)
00000014 C            spl3:
00000014 C  10e0c0            ld      r14, r12
00000015 C  a4cc01            add     r12, r12, 1
00000016 C  44fe00            ret     r14
00000017 C                    ; --------------------------------------------------------------
00000017 C                    ;
00000017 C                    ; oswrch
00000017 C                    ;
00000017 C                    ; Output a single ascii character to the uart
00000017 C                    ;
00000017 C                    ; Entry:
00000017 C                    ;       r1 is the character to output
00000017 C                    ; Exit:
00000017 C                    ;       r0 used as temporary
00000017 C                    ; ---------------------------------------------------------------
00000017 C            oswrch:
00000017 C            oswrch_loop:
00000017 C  6f0ffe            movi    r0, 0xFFFE
00000018 C  73003f            movti   r0, 0x00FF
00000019 C  300100            sto.w   r1, r0
0000001a C  44fe00            ret     r14
0000001b C            
0000001b C                    # data Section
00000000 D                    DATA
00000000 D                    ORG     0x0
00000000 D            
00000000 D  6c6c6548 57202c6f msg:    BSTRING "Hello, World!\r\0"
00000002 D  646c726f 00000d21
00000004 D                    EQU     stack_top, 0x01FF
00000004 D            ;hello.s:63: Parsing hello.s done. (63 lines processed)

Assembled    27 words of code with 0 errors and 0 warnings.
              4 words of data

Symbol Table:

HALT_0end                        0x00000006 (00000006)
PC                               0x0000001C (00000028)
msg                              0x00000000 (00000000)
oswrch                           0x00000017 (00000023)
oswrch_loop                      0x00000017 (00000023)
spl1                             0x0000000A (00000010)
spl2                             0x0000000C (00000012)
spl3                             0x00000014 (00000020)
sprint                           0x00000007 (00000007)
stack_top                        0x000001FF (00000511)



```

