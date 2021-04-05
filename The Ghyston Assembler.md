# The Ghyston Assembler 

## Contents

+ [Running the Assembler](Running-the-Assembler)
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

## Running the Assembler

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

## Instruction Synonyms

The assembler provides a number of synonyms which can be used to save some typing and make the intentions of the code clearer.

| Synonym            | Equivalent Code       | Notes                                                        |
| ------------------ | --------------------- | ------------------------------------------------------------ |
| BRA [Rs or  Imm]   | JR AL R15,[Rs or Imm] | branch unconditionally relative to PC                        |
| BRA CC [Rs or Imm] | JR CC R15,[Rs or Imm] | branch conditionally relative to PC                          |
| RET [Rs]           | JR AL Rs              | return from subroutine using Rlink (R14) unless another register is specified |
| MOV Rd, imm        | MOVI Rd, Imm          | load register Rd with 16b immediate value                    |
| MOV Rd, Rs         | OR Rd, Rs, 0          | copy register Rs into register Rd                            |
| NOT Rd, Rs         | XOR Rd, Rs, -1        | bitwise invertion of register Rs into register Rd            |


## Assembler Directives

The assembler is based on the previous OPC project code, providing macros (including local labels), and other directive as follows

### Comments

Comments starting with either a semi-colon or a hash symbol can be placed anywhere on a line. All text to the right hand side of the comment symbol is ignored.

The semi-colon is the preferred comment symbol. This makes it easier to combine the assembler with a preprocessor such as filepp or cpp, to handle more sophisticated macro processing and conditional code expansion.

### Macros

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

### CODE

```
CODE
```

CODE switches the assembler to use the code segment of memory. The assembler starts in this mode
if the keyword is omitted.

Warnings are produced when data-oriented directives, such as STRING, are assembled into the code segment.

### DATA

```
DATA [integer expression]
```

DATA switches the assembler to use the data segment of memory. Optionally an integer expression can be provided with this directive to reserve a number of words in the data space, incrementing the data pointer appropriately.

Warnings are produced when code is assembled into the DATA segment.

### EQU

```
EQU	     	RESULTS, <python expression>
```

EQU can be used to define numeric tokens. The assembler uses the Python parser to evaluate the expression, so any valid python can be used where all other tokens or labels are considered numeric variables.

### LABEL

```
LABEL:
```

Label definitions appear as the first field on a line, followed by a colon. 

### BYTE, HALF, WORD

```
WORD  <python expression>, <python expression> ...
BYTE  <python expression>, <python expression> ...
HALF <python expression>, <python expression> ...
```

Data can be generated using the WORD, HALF and BYTE directives. Each of these can be followed by a comma separated series of python expressions defining the numeric values

### ALIGN, WALIGN

The ALIGN, WALIGN directives are still available, forcing code to be aligned to word boundaries after any use of BYTE or STRING directives.

### STRINGs

The assembler provides three different ways of generating string data

```
STRING      "string\0"
BSTRING     "string\0"
PBSTRING    "string"
```

STRING distributes the string data as one ASCII character per word, filling words in ascending order with the characters from left to right.

BSTRING (Byte string) distributes the string data as one ASCII character per bytes, filling bytes from low to high, words from low to high with the characters from left to right.

PBSTRING (Pascal byte string) works as BSTRING, but precedes the STRING data with a single byte holding the string length.

Any escaped character codes are written in Octal rather than decimal or hex here. ie "\012\015" would produce the characters numbered 10 and 13 in decimal for a LF/CR pair. 

## Example Code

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
00000000 C                    ;; Assembler options files
00000000 C            
00000000 C                    ;; define this to optimize for hardware multiplier but limited to 18x18 operation
00000000 C            ;options.h:4: Defined "MUL18X18" to be "1"
00000000 C                    ;; Need to define one and only one of the following defines for the division
00000000 C            ;options.h:6: Defined "NOUNROLL_UDIV" to be ""
00000000 C                    ;; #define UNROLL_UDIV2 1
00000000 C                    ;; #define UNROLL_UDIV4 1
00000000 C                    ;; #define UNROLL_UDIV8 1
00000000 C                    ;;  Define this if full 0-31 place shifts are implemented
00000000 C                    ;; #define SHIFT_32
00000000 C                    ;; Define this if native DJNZ is implemented
00000000 C            ;options.h:13: Defined "DJNZ_INSTR" to be "1"
00000000 C                    ;; Define this if NEG instr is implemented
00000000 C            ;options.h:15: Defined "NEG_INSTR" to be "1"
00000000 C            ;options.h:16: Defined "ZLOOP_INSTR" to be "1"
00000000 C            ;options.h:16: Parsing options.h done. (16 lines processed)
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
00000000 C            ; ;macros.h:20: Ifdef: DJNZ_INSTR defined
00000000 C            ;         djnz    _reg_, _reg_, _label_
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
00000000 C  43c07f            movi    r12, stack_top
00000001 C            
00000001 C  401009            movi    r1, msg
00000002 C  1f0009            jsr     sprint
00000003 C            
00000003 C            ;        HALT    ()
00000003 C  4f0fff            movi    r0, 0xFFFF
00000004 C  53003f            movti   r0, 0x00FF
00000005 C  380000            sto     r0, r0
00000006 C  24ff00    HALT_0end:   bra     HALT_0end
00000007 C            
00000007 C            ;hello.s:15: Checking for file: include/stdio.s...found!
00000007 C            ;hello.s:15: Including file: "include/stdio.s"
00000007 C            ;include/stdio.s:15: Parsing include/stdio.s...
00000007 C                    ;; ------------------------------------------------------------
00000007 C                    ;; String and digit printing routines
00000007 C                    ;;
00000007 C                    ;; NB requires 10 words of data space which will be declared at the current DATA ORG point
00000007 C                    ;; where the file in included in the main source.
00000007 C                    ;; ------------------------------------------------------------
00000007 C                    ;; ------------------------------------------------------------
00000007 C                    ;; printdec32
00000007 C                    ;;
00000007 C                    ;; Print unsigned decimal integer from a 32b number to console
00000007 C                    ;; suppressing leading zeroes
00000007 C                    ;;
00000007 C                    ;; Entry:
00000007 C                    ;;       r1  holds 32 b number to print
00000007 C                    ;; Exit:
00000007 C                    ;;       r5-r14 preserved
00000007 C                    ;;       r1-r4 used for workspace
00000007 C                    ;; ------------------------------------------------------------
00000007 C                    ;; Register usage
00000007 C                    ;; r9    = Decimal table pointer for repeated subtraction
00000007 C                    ;; r8    = Q (quotient)
00000007 C                    ;; r7    = Leading zero flag (nonzero once a digit is printed)
00000007 C                    ;; r5,r6 = Divisor for each round of subtraction
00000007 C                    ;; r3,r4 = Remainder (eventually bits only in r3)
00000007 C                    ;; ------------------------------------------------------------
00000007 C            
00000007 C            printdec32:
00000007 C            ;        PUSHALL    ()           # Save all registers above r4 to stack
00000007 C            ;        PUSH (r14)
00000007 C  eccc01            sub     r12, r12, 1
00000008 C  38e0c0            sto     r14, r12
00000009 C            ;        PUSH (r11)
00000009 C  eccc01            sub     r12, r12, 1
0000000a C  38b0c0            sto     r11, r12
0000000b C            ;        PUSH (r10)
0000000b C  eccc01            sub     r12, r12, 1
0000000c C  38a0c0            sto     r10, r12
0000000d C            ;        PUSH ( r9)
0000000d C  eccc01            sub     r12, r12, 1
0000000e C  3890c0            sto     r9, r12
0000000f C            ;        PUSH ( r8)
0000000f C  eccc01            sub     r12, r12, 1
00000010 C  3880c0            sto     r8, r12
00000011 C            ;        PUSH ( r7)
00000011 C  eccc01            sub     r12, r12, 1
00000012 C  3870c0            sto     r7, r12
00000013 C            ;        PUSH ( r6)
00000013 C  eccc01            sub     r12, r12, 1
00000014 C  3860c0            sto     r6, r12
00000015 C            ;        PUSH ( r5)
00000015 C  eccc01            sub     r12, r12, 1
00000016 C  3850c0            sto     r5, r12
00000017 C  407000            mov     r7,0            # leading zero flag
00000018 C  409009            mov     r9,9            # r9 points to end of 9 entry table (numbered 1-9 to allow use of DJNZ)
00000019 C  8c3100            mov     r3,r1           # move number into r3 to sav juggling over oswrch call
0000001a C            pd32_l1:
0000001a C  e709ff            add     r0, r9, pd32_table-1
0000001b C  305000            ld      r5,r0           # get 32b divisor from table low word first
0000001c C  408000            mov     r8, 0           # set Q = 0
0000001d C            
0000001d C            ;include/stdio.s:37: Ifdef: ZLOOP_INSTR defined
0000001d C  100005            zloop pd32_l2
0000001e C            pd32_l1a:
0000001e C  f00350            cmp     r3,r5           # Is number >= decimal divisor
0000001f C  243f03            bra  nc pd32_l2         # If no then skip ahead and decide whether to print the digit
00000020 C  e83350            sub     r3,r3, r5       # If yes, then do the subtraction
00000021 C  e48801            add     r8,r8,1         # Increment the quotient
00000022 C            ;include/stdio.s:45: Ifndef: ZLOOP_INSTR defined
00000022 C            pd32_l2:
00000022 C  e71800            add     r1,r8,48        # put ASCII val of quotient in r1
00000023 C  e07780            add     r7,r7,r8        # Add digit into leading zero flag
00000024 C  2e1f0d            bsr     nz oswrch       # Print only if the leading zero flag is non-zero
00000025 C            
00000025 C            pd32_l3:
00000025 C            ;        DJNZ    (r9, pd32_l1)   # Point at the next divisor in the table and loop again if not zero
00000025 C            ;macros.h:20: Ifdef: DJNZ_INSTR defined
00000025 C  0b99f5            djnz    r9, r9, pd32_l1
00000026 C  e71300            add     r1,r3,48        # otherwise convert remainder low word to ASCII
00000027 C  1d0011            jsr     oswrch          # and print it
00000028 C            ;        POPALL  ()              # Restore all high registers and return
00000028 C            ;        POP ( r5)
00000028 C  3050c0            ld      r5, r12
00000029 C  e4cc01            add     r12, r12, 1
0000002a C            ;        POP ( r6)
0000002a C  3060c0            ld      r6, r12
0000002b C  e4cc01            add     r12, r12, 1
0000002c C            ;        POP ( r7)
0000002c C  3070c0            ld      r7, r12
0000002d C  e4cc01            add     r12, r12, 1
0000002e C            ;        POP ( r8)
0000002e C  3080c0            ld      r8, r12
0000002f C  e4cc01            add     r12, r12, 1
00000030 C            ;        POP ( r9)
00000030 C  3090c0            ld      r9, r12
00000031 C  e4cc01            add     r12, r12, 1
00000032 C            ;        POP (r10)
00000032 C  30a0c0            ld      r10, r12
00000033 C  e4cc01            add     r12, r12, 1
00000034 C            ;        POP (r11)
00000034 C  30b0c0            ld      r11, r12
00000035 C  e4cc01            add     r12, r12, 1
00000036 C            ;        POP (r14)
00000036 C  30e0c0            ld      r14, r12
00000037 C  e4cc01            add     r12, r12, 1
00000038 C  24fe00            ret
00000039 C            
00000039 C                    ; --------------------------------------------------------------
00000039 C                    ;
00000039 C                    ; sprint
00000039 C                    ;
00000039 C                    ; Print a string to stdout
00000039 C                    ;
00000039 C                    ; Entry:
00000039 C                    ;       r1 is the address of a zero terminated string to print
00000039 C                    ; Exit:
00000039 C                    ;       r0-r3 trashed
00000039 C                    ; ---------------------------------------------------------------
00000039 C            sprint:
00000039 C            ;        PUSH    (r14, r12)
00000039 C  eccc01            sub     r12, r12, 1
0000003a C  38e0c0            sto     r14, r12
0000003b C            ;        PUSH    (r5, r12)
0000003b C  eccc01            sub     r12, r12, 1
0000003c C  3850c0            sto     r5, r12
0000003d C            ;        PUSH    (r4, r12)
0000003d C  eccc01            sub     r12, r12, 1
0000003e C  3840c0            sto     r4, r12
0000003f C  8c3100            mov     r3, r1
00000040 C            ;include/stdio.s:76: Ifdef: ZLOOP_INSTR defined
00000040 C  10000a            zloop   spl3
00000041 C  404004    spl1:   mov     r4, 4
00000042 C  305030            ld      r5, r3
00000043 C  87153f    spl2:   and     r1, r5, 0xFF
00000044 C  240f06            bra  z  spl3
00000045 C  1d0011            jsr     oswrch
00000046 C  ac5508            lsr     r5, r5, 8
00000047 C            ;        DJNZ    (r4, spl2)
00000047 C            ;macros.h:20: Ifdef: DJNZ_INSTR defined
00000047 C  0b44fc            djnz    r4, r4, spl2
00000048 C  e43301            add     r3, r3, 1
00000049 C            ;include/stdio.s:87: Ifndef: LOOP_INSTR not defined
00000049 C  27fff8            bra     spl1
0000004a C            ;spl3:   POP     (r4, r12)
0000004a C            spl3:
0000004a C  3040c0            ld      r4, r12
0000004b C  e4cc01            add     r12, r12, 1
0000004c C            ;        POP     (r5, r12)
0000004c C  3050c0            ld      r5, r12
0000004d C  e4cc01            add     r12, r12, 1
0000004e C            ;        POP     (r14,r12)
0000004e C  30e0c0            ld      r14, r12
0000004f C  e4cc01            add     r12, r12, 1
00000050 C  24fe00            ret     r14
00000051 C                    ; --------------------------------------------------------------
00000051 C                    ;
00000051 C                    ; oswrch
00000051 C                    ;
00000051 C                    ; Output a single ascii character to the uart
00000051 C                    ;
00000051 C                    ; Entry:
00000051 C                    ;       r1 is the character to output
00000051 C                    ; Exit:
00000051 C                    ;       r0 used as temporary
00000051 C                    ; ---------------------------------------------------------------
00000051 C            oswrch:
00000051 C            oswrch_loop:
00000051 C  4f0ffe            movi    r0, 0xFFFE
00000052 C  53003f            movti   r0, 0x00FF
00000053 C  381000            stw     r1, r0
00000054 C  24fe00            ret     r14
00000055 C            
00000055 C                    ;;  DATA Area will be declared at current DATA pointer
00000000 D                    DATA
00000000 D            pd32_table:
00000000 D  0000000a          WORD    10
00000001 D  00000064          WORD    100
00000002 D  000003e8          WORD    1000
00000003 D  00002710          WORD    10000
00000004 D  000186a0          WORD    100000
00000005 D  000f4240          WORD    1000000
00000006 D  00989680          WORD    10000000
00000007 D  05f5e100          WORD    100000000
00000008 D  3b9aca00          WORD    1000000000
00000009 D            
00000009 D                    ;; Revert to CODE on leaving the include file
00000055 C                    CODE
00000055 C            ;include/stdio.s:126: Parsing include/stdio.s done. (126 lines processed)
00000055 C            ;hello.s:15: Parsing returned to hello.s at line 15
00000055 C            
00000055 C                    # data Section
00000009 D                    DATA
00000009 D  6c6c6548 57202c6f msg:    BSTRING "Hello, World!\r\0"
0000000b D  646c726f 00000d21
0000000d D            
0000000d D                    EQU     stack_top, 0x01FF
0000000d D            ;hello.s:21: Parsing hello.s done. (21 lines processed)

Assembled    85 words of code with 0 errors and 0 warnings.
             13 words of data

Symbol Table:

HALT_0end                        0x00000006 (00000006)
PC                               0x00000056 (00000086)
msg                              0x00000009 (00000009)
oswrch                           0x00000051 (00000081)
oswrch_loop                      0x00000051 (00000081)
pd32_l1                          0x0000001A (00000026)
pd32_l1a                         0x0000001E (00000030)
pd32_l2                          0x00000022 (00000034)
pd32_l3                          0x00000025 (00000037)
pd32_table                       0x00000000 (00000000)
printdec32                       0x00000007 (00000007)
spl1                             0x00000041 (00000065)
spl2                             0x00000043 (00000067)
spl3                             0x0000004A (00000074)
sprint                           0x00000039 (00000057)
stack_top                        0x000001FF (00000511)
```

