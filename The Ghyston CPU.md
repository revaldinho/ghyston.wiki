# The Ghyston CPU

## Contents

+ [Ghyston Architecture](#ghyston-architecture)
  - [Condition Codes](#condition-codes)
  - [Pipe-Line Options](#pipe-line-options)
    - [Three Stage Pipe Version](#three-stage-pipe-version)
    - [Two Stage Pipe Version](#two-stage-pipe-version)
+ [Instruction Word Format](#instruction-word-format)
+ [Instruction Set Summary](#instruction-set-summary)
+ [Instruction Descriptions](#instruction-descriptions)
  - [ADD - addition](#add---addition)
  - [AND - bitwise logical AND](#and---bitwise-logical-and)
  - [ASL - arithmetic shift left](#asl---arithmetic-shift-left)
  - [ASR - arithmetic shift right](#asr---arithmetic-shift-right)
  - [BCLR - clear bit](#bclr---clear-bit)
  - [BSET - set bit](#bset---set-bit)
  - [BTST - test bit](#btst---test-bit)
  - [CMP - compare](#cmp---compare)
  - [DJMI - decrement register and jump if minus](#djmi---decrement-register-and-jump-if-minus)
  - [DJPL - decrement register and jump if plus](#djpl---decrement-register-and-jump-if-plus)
  - [DJNZ - decrement register and jump if non-zero](#djnz---decrement-register-and-jump-if-non-zero)
  - [DJZ - decrement register and jump if zero](#djz---decrement-register-and-jump-if-zero)
  - [JMP - unconditional jump to new program location](#jmp---unconditional-jump-to-new-program-location)
  - [JR - branch relative to register on condition](#jr---branch-relative-to-register-on-condition)
  - [JRSR - jump to subroutine relative to register on condition](#jrsr---jump-to-subroutine-relative-to-register-on-condition)
  - [JSR - unconditional jump to subroutine](#jsr---unconditional-jump-to-subroutine)
  - [LD - load word from memory](#ld---load-word-from-memory)
  - [LSR - logical shift right](#lsr---logical-shift-right)
  - [MOVI - long immediate move](#movi---long-immediate-move)
  - [MOVTI - long immediate move top](#movti---long-immediate-move-top)
  - [MUL - multiply](#mul---multiply)
  - [NEG - Negate - 2's complement inversion](#neg---negate---2-s-complement-inversion)
  - [NOT - bitwise logical NOT](#not---bitwise-logical-not)
  - [OR - bitwise logical OR](#or---bitwise-logical-or)
  - [ROL - rotate left through carry](#rol---rotate-left-through-carry)
  - [ROR - rotate right through carry](#ror---rotate-right-through-carry)
  - [STO - store word to memory](#sto---store-word-to-memory)
  - [SUB - subtraction](#sub---subtraction)
  - [XOR - bitwise logical XOR](#xor---bitwise-logical-xor)
  - [ZLOOP - Zero Overhead Loop](#zloop---zero-overhead-loop)

## Ghyston Architecture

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

| Bit number | Name | Read/Write | Function             |
| ---------- | ---- | ---------- | -------------------- |
| 15         | HWI3 | RO         | Hardware interrupt 3 |
| 14         | HWI2 | RO         | Hardware interrupt 2 |
| 13         | HWI1 | RO         | Hardware interrupt 1 |
| 12         | HWI0 | RO         | Hardware interrupt 0 |
| 11         | SWI3 | RW         | Software Interrupt 3 |
| 10         | SWI2 | RW         | Software Interrupt 2 |
| 9          | SWI1 | RW         | Software Interrupt 1 |
| 8          | SWI0 | RW         | Software Interrupt 0 |
| 7          | -    | -          | unused               |
| 6          | -    | -          | unused               |
| 5          | -    | -          | unused               |
| 4          | EI   | RW         | Interrupt Enable     |
| 3          | V    | RW         | Overflow             |
| 2          | S    | RW         | Sign                 |
| 1          | C    | RW         | Carry                |
| 0          | Z    | RW         | Zero                 |

### Condition Codes

Ghyston offers conditional branch and jump unstructions where conditions can be set according to the following table.

| Mnemonic | Equation     | Description                                            |
| -------- | ------------ | ------------------------------------------------------ |
| EQ       | Z=1          | Equal                                                  |
| NE       | Z=0          | Not equal                                              |
| CS       | C=1          | Unsigned higher or same (or carry set).                |
| CC       | C=0          | Unsigned lower (or carry clear).                       |
| MI       | S=1          | Negative. The mnemonic stands for "minus".             |
| PL       | S=0          | Positive or zero. The mnemonic stands for "plus".      |
| VS       | V=1          | Signed overflow. The mnemonic stands for "V set".      |
| VC       | V=0          | No signed overflow. The mnemonic stands for "V clear". |
| HI       | C=1 AND Z=0  | Unsigned higher.                                       |
| LS       | C=0 OR  Z=1  | Unsigned lower or same.                                |
| GE       | S=V          | Signed greater than or equal.                          |
| LT       | S!=V         | Signed less than.                                      |
| GT       | Z=0 AND S==V | Signed greater than.                                   |
| LE       | Z=1 OR S!=V  | Signed less than or equal.                             |
| AL       | 1            | Always - unconditional                                 |


### Pipe-Line Options

The CPU can be built either with a 3 stage or a 2 stage pipeline.

#### Three Stage Pipe Version

![Ghyston3Pipe](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/Ghyston3Pipe.png)

The pipe organisation is as follows

1. Instruction fetch
2. Decoding and register reads (two operands)
3. ALU execution or Data memory load/store

Stage 3 may complete one result into the register file every cycle.

Any results completed in stage 3 need to be bypassed through to the following instruction in stage 2, to avoid the need to stall the pipeline for any pair of instructions where the result of the first is used as an operand in the second. This is effectively the critical timing path for the CPU independent of any system timing paths.

#### Two Stage Pipe Version

![Ghyston2Pipe](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/Ghyston2Pipe.png)

The alternative two stage pipe organisation is as follows

1. Instruction fetch/Decoding and register reads (two operands)
2. ALU execution or Data memory load/store

The overall arrangement is very similar to the 3 pipe version, except that the instruction fetch and decoding/register reads have all been squashed into a single cycle. This works well when all instructions come from local memory - the overall cycle time is still limited by ALU operations bypassing through the register file. In the case where instructions are fetched from slower RAM, or some complex arrangement of different sources (e.g. TCM, cache, external memory) then it may be better to revert to the 3 pipe version, allocating an entire cycle for the instruction fetch.

The advantage of the two stage pipeline, is reduced instruction latency.

Following every branch taken, all instructions already in the pipe need to be invalidated and the pipeline starts to fill again from the first stage. The two stage pipe is obviously quicker to refill than the three stage pipe.

### Instruction Word Format

All instructions are mapped to one of the following instruction formats.

![GhystonInstrFormats](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/GhystonInstrFormats.png)

### Instruction Set Summary

The following table summaries the processor instruction set

![GhystonInstructionSet](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/GhystonInstrSet.png)

### Instruction Descriptions

#### ABS - absolute value

```
ABS Rd
```

Rd <- absolute value (Rd)

Compute the absolute value of the given register. The operation is performed by doing a reverse subtraction of Rd from zero and writing back the result to Rd only if the result is positive.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### ADD - addition

```
ADD Rd, Rs1, Rs2
ADD Rd, Rs1, imm10
```

Rd <- Rs1 + operand2

Perform a 32bit addition of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### AND - bitwise logical AND

```
AND Rd, Rs1, Rs2
AND Rd, Rs1, imm10
```

Rd <- Rs1 & operand2

Perform a bitwise logical AND of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    | Y    | Y    |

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    | Y    | Y    |

------

#### BCLR - clear bit

```
BCLR     Rd, Rs1, Rs2
BCLR     Rd, Rs1, imm
```

Copy the value held in Rs1 to Rd, with the bit indexed by the second operand cleared.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

------

#### BSET - set bit

```
BSET     Rd, Rs1, Rs2
BSET     Rd, Rs1, imm
```

Copy the value held in Rs1 to Rd, with the bit indexed by the second operand set.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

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

The Carry flag is treated as a 'not borrow' for this instruction. If Rs1 < Rs2|Imm10 then carry out is reset ; if Rs1 >= Rs2|Imm10 then carry out is set.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### DJMI - decrement register and jump if minus

```
DJMI Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result < 0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is negative, add the second operand to the PC and jump to the new address. 

This instruction can also be thought of as 'decrement-and-jump-if-less-than-zero'.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJPL - decrement register and jump if plus

```
DJPL Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result >=0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is positive (including zero), add the second operand to the PC and jump to the new address.

This instruction can also be thought of as 'decrement-and-jump-if-greater-than-or-equal-to-zero'.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJNZ - decrement register and jump if non-zero

```
DJNZ Rs1, imm10
```

result - Rs-1 ; Rs = result ; PC <- (result !=0 ) ?  PC + operand2 : PC+1

Decrement the register Rs1 and, if the result is non-zero, add the second operand to the PC and jump to the new address.

A 10 bit immediate is used for the second operand. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

None of the flags are affected by this instruction.

------

#### DJZ - decrement register and jump if zero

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      |      |      |      |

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | 0    | Y    | Y    |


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

```
MUL Rd, Rs1, Rs2
MUL Rd, Rs1, imm10
```

Rd <- Rs1 * operand2

Perform an unsigned 18x18 multiplication of the two operands, truncating the result to 32bits.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### NEG - Negate - 2's complement inversion

```
NEG Rd, Rs1
```

Rd <- - Rs1

Perform a two's complement inversion of the data in Rs1 and write the result to Rd.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### NOT - bitwise logical NOT

```
NOT Rd, Rs1
```

Rd <- - ~Rs1

Perform a one's complement inversion of the data in Rs1 and write the result to Rd.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

------

#### OR - bitwise logical OR

```
OR Rd, Rs1, Rs2
OR Rd, Rs1, imm10
```

Rd <- Rs1 | operand2

Perform a bitwise logical OR of the two operands and store the result in the destination register.

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    | Y    | Y    |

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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    | Y    | Y    |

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

The Carry flag is treated as a 'not borrow' for this instruction. If Rs1 < Rs2|Imm10 then carry out is reset ; if Rs1 >= Rs2|Imm10 then carry out is set.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
| Y    | Y    | Y    | Y    |

------

#### XOR - bitwise logical XOR

```
XOR Rd, Rs1, Rs2
XOR Rd, Rs1, imm10
```

Rd <- ~ (Rs1 ^ operand2)

Perform a bitwise logical XOR of the two operands and store the result in the destination register. Bits are resolved according to the following table

| Rs1  | Operand 2 | Result |
| ---- | --------- | ------ |
| 0    | 0         | 0      |
| 0    | 1         | 1      |
| 1    | 0         | 1      |
| 1    | 1         | 0      |

A 10 bit immediate can be used for one of the operands. This is sign-extended to 32 bits, allowing a numeric range of -512 <= immediate < 512.

Condition Codes

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      | Y    |      | Y    |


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

| V    | S    | C    | Z    |
| ---- | ---- | ---- | ---- |
|      |      |      |      |

Condition codes are unaffected by the zloop instruction.