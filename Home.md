Welcome to the ghyston & goram wiki!

This is a playground for CPU experiments. The aim is to build a multi-core system for software based retro-computing projects, with the system realised on easily available FPGA development boards.

### Status

Currently the repository holds the Verilog code for the Ghyston CPU plus an assembler and a few small test programs, including one to calculate large numbers of digits of Pi.  

The CPU is synthesizeable and there is a small system available for it including tightly coupled data and instruction memories and a simple GPIO system.

The CPU is still in development and instruction set may change.

The Goram CPU is not yet included here.

### System Plan

![system_plan](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/system_plan.png)

The diagram above shows an outline plan for the Ghyston/Goram CPU system.

The main features are

- Dual CPU cores
  - FIFO/interrupt based inter-processor communication
  - Tightly coupled instruction and data memory per core
- A common bus system connecting CPUs to
  - a GPIO unit 
  - a UART
  - a video shifter block
    - Coupled to a dual port RAM shared with one of the cores with the ability to drive a 640x240px VGA compatible output
  - a memory management unit
    - built-in cache RAM for instruction and data
    - handling of slow external memory

### The Ghyston CPU

Ghyston is a fully pipelined, Harvard Architecture CPU with a 24bit instruction word and a 32bit data word.

This is still experimental and there are many `defines in the Verilog code to enable different features and instructions.

### Ghyston Architecture

Ghyston is a 3 operand machine - most instructions can specify a destination register and either two source registers or a single source register and an immediate operand.

```
e.g 	add	r1, r2, r3
	    sub	r4, r5, 0x123
```

Ghyston provides a general purpose register file of 16 32bit entries. Several of these have special purposes

- R15 is an alias for the Program Counter (PC)
- R14 is used as a link register for subroutine calls
- R13 is an alias for the Processor Status Register (PSR)

Ghyston is a load/store machine.

The CPU can be built either with a 3 stage or a 2 stage pipeline.

#### Three Stage Pipe Version

![Ghyston3Pipe](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/Ghyston3Pipe.png)

The pipe organisation is a follows

1. Instruction fetch
2. Decoding and register reads (two operands)
3. ALU execution or Data memory load/store

Stage 3 may complete one result into the register file.

Ghyston is fully pipelined and able to complete one instruction every cycle.

Any results completed in stage 3 need to be bypassed through to the following instruction in stage 2, to avoid the need to stall the pipeline for any pair of instructions where the result of the first is used as an operand in the second. This is effectively the critical timing path for the CPU independent of any system timing paths.

#### Two Stage Pipe Version

![Ghyston2Pipe](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/Ghyston2Pipe.png)

The alternative two stage pipe organisation is a follows

1. Instruction fetch/Decoding and register reads (two operands)
2. ALU execution or Data memory load/store

The overall arrangement is very similar to the 3 pipe version, except that the instruction fetch and decoding/register reads has all been squashed into a single cycle. This works well when all instructions come from local memory - the overall cycle time is still limited by ALU operations bypassing through the register file to subsequent instructions. In the case where instructions are fetched from slower RAM, so some complex arrangement of difference source (e.g. TCM, cache, external memory) then it may be better to revert to the 3 pipe version, allocating an entire cycle for the instruction fetch.

The advantage of the two stage pipeline, is reduced instruction latency. Following every branch instruction, all following instruction in the pipe need to be invalidated and the pipeline starts to fill again from the first stage. The two stage pipe is quicker to refill compared with the three stage pipe.

#### Ghyston Instruction Set

![GhystonInstrSet](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/GhystonInstrSet.png)

Instructions with red background have not yet been implemented.

The following instructions have optional `defines in the code

- DJNZ - evaluating cycle efficiency/code reduction vs MHz
- MUL
  - when implemented as an 18x18 multiplier in Spartan 6, max speed is limited to ~100MHz
  - when implemented as a 32x32 in Spartan 6, max speed is limited to ~75MHz
- Shift Operations
  - a full barrel shifter is provided but still evaluating whether limiting shift distance to 0-15bits is better than a full 0-31bit shifter. In the Spartan 6 CPU, the larger distance becomes the CPU critical path.	

#### Ghyston Instruction Word Format

All instructions in the table above are mapped to one of the following instruction formats.

![GhystonInstrFormats](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/GhystonInstrFormats.png)

#### Memory Handling

##### Instruction Memory					

All instruction memory addressing is WORD oriented.				

Long Call/Jump instructions can address up to 256K words with an immediate operand.	

A larger address space is addressable when using register based EAD calculations.				
					

##### Data Memory					

Data memory addresses operate as follows		

- Word-wide loads and stores treat addresses as Word Addresses
- Half-wide loads and stores treat addresses as half-word addresses			
- Byte wide loads and stores treat addresses as byte addresses		

This addressing scheme is shown in the diagram below

![DataAddressing](/Volumes/home/richarde/Documents/Development/git/ghyston.wiki/DataAddressing.png)

Bytes are in little endian order - the least signficant byte is held in the lowest bits of a word wide memory	

Internal logic ensures that sub-words are shifted to the correct data output bits when writing to RAM.

Sub words reads always write data to the lowest significant byte(s) of a register, and zero extend higher bytes.			

All sub-word accesses must be aligned on subword boundaries. Misaligned accesses will wrap-around within the word size			

Load/Store instructions can only address up to 16K units of memory using an immediate operand but a larger address space is addressable when using registers.				

For best performance a 32bit wide memory should be directly connected to the CPU, but if restricting programs to only half or byte wide load/store operations, then a narrower memory can be used instead. In the planned system a memory controller will present a 32bit wide interface to the CPU and will deal with any slow or narrow memory accesses by stalling the CPU while assembling the required data words.	

#### Assembler 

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

The assembler provides three difference ways of generating string data

```
STRING     "string"
BSTRING    "string"
PBSTRING	 "string"
```

STRING distributes the string data as one ASCII character per word, filling words in ascending order with the characters from left to right.

BSTRING (Byte string) distributes the string data as one ASCII character per bytes, filling bytes from low to high, words from low to high with the characters from left to right.

PBSTRING (Pascal byte string) works as BSTRING, but precedes the STRING data with a single byte holding the string length.

*NB The current version of the assembler only creates data for the instruction memory - these directives are not useful in this situation, but will be more useful once the assembler is updated to generate separate code and data segments.*