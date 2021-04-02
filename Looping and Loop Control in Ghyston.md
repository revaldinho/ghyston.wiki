# Looping and Loop Control in Ghyston

Ghyston offers several different kind of looping control instructions

- Conventional loops with conditional branching
- Z80/8051 type combined counter decrement and conditional branching
  - e.g. DJNZ = decrement counter and loop if non-zero
- Zero overhead loops and conditional 'break-out' instructions.

## Contents

- [Looping and Loop Control in Ghyston](#looping-and-loop-control-in-ghyston)
  * [Contents](#contents)
  * [Implementing Simple Loops](#implementing-simple-loops)
  * [Dedicated Looping Instructions](#dedicated-looping-instructions)
  * [Zero Delay Loops](#zero-delay-loops)
  * [ZLOOP limitations](#zloop-limitations)
  * [Loop Unrolling](#loop-unrolling)
  * [Summary](#summary)
  * [Benchmark Examples](#benchmark-examples)
    + [Digits of Pi](#digits-of-pi)

## Implementing Simple Loops

Conside the simple C loop below

```
for ( r1 = 32 ; r1 > 0 ; r1-- ) { 
   LOOP BODY
}
```

In Ghyston this can be implemented as follows

```assembly
      mov     r1, 32
top:  LOOP BODY
      sub     r1, r1, 1
      bra nz  top
```

The loop includes an overhead of two cycles for the counter and branch plus the need to flush the instruction pipeline when branching back from the bottom to the top of the loop. For a 3 pipe-stage Ghyston, this adds up to a total of 4 cycles of looping overhead, which can be significant in tight loops.

## Dedicated Looping Instructions

To make things slightly more efficient, Ghyston offers two instructions which combine the decrement of the counter with the check and branch : DJNZ and DJPL.

DJNZ - decrement counter and branch if non-zero - is borrowed from the Z80. On the older CPU the DJNZ instruction is hard coded to use the B register for the counter. Ghyston can use any of its registers.

DJNZ reduces the loop code to

```assembly
      mov     r1, 32
top:  LOOP BODY
      djnz    r1, top
```

DJPL - decrement counter and branch if plus - is a similar instruction, but rather than finishing when the loop counter reaches zero, this one finishes when the loop counter goes negative. This can be more convenient for loops where the counter is used a part of the body code, for example as a table offset or similar. For the loop here DJPL would need to start with the initial value one lower than DJNZ.

```assembly
      mov    r1, 31
top:  LOOP BODY
      djpl   r1, top
```

Both of these instructions would save a single instruction and one cycle each time around the loop, but the overhead is still 3 cycles.

## Zero Delay Loops

The next option for looping is the zero-overhead loop instruction: zloop.

```assembly
      mov     r1, 32
      zloop   end
top:  LOOP BODY
      sub     r1, r1, 1
      bra z   end
end:			
```

The zero delay loop will cycle endlessly from the bottom of the loop to the top. At the end of the loop the counter is decremented in the usual way, but the conditional branch is only taken when wanting to exit the loop rather than continue it.

This look like more code than the original, with the need to setup the zloop counter outside the loop, and the same number of instructions in the loop. However, the overhead in cycle count for executing the loop is reduced because the pipeline never needs to be flushed.

When the zloop instruction is encountered the CPU logs the address of the next instruction (as if it were a subroutine return address) as the start of the loop. The address of the instruction immediately after the end of the loop is provided as an argument (offset to the PC). Execution continues into the loop with the PC incrementing after each instruction. but when the incremented PC would exit the loop instead it is replaced with the start instruction of the loop. In the three state Ghyston pipeline the processor will be fetching the instruction from the top of the loop as it's executing the 'sub r1, r1,1' code near the bottom.  In this way the processor pipeline never holds any instructions after the end of the loop and all pipe stages are already valid as execution returns to the top of the loop.

So, here the overhead for executing the loop is only the counter decrement and conditional branch (break-out) instruction.

To improve things further the counter decrement and conditional branch can be combined by using one of Ghyston's other instructions: DJMI and DJZ.

DJZ - decrement and jump on zero - is the complement of the DJNZ instruction. The nominated counter is decremented and the conditional branch is executed when the result is zero.

DJMI - decrement and jump on minus - is the complement of the DJPL instruction.. The nominated counter is decremented and the conditional branch is executed when the result is less than zero.

The following code shows how the loop is rewritten with DJMI.

```assembly
      mov     r1, 31
      zloop   end
top:  LOOP BODY
      djmi    r1, end
end:			
```

The overhead for the loop is now just one instruction and one cycle of execution.

## ZLOOP limitations

The zloop command has some important restrictions.

1. Although the zloop instruction can be used many times in a program, only one can be active at any one time. It's not possible to nest or overlap loops, because the processor has only one loop start and loop end register.
2. When the zloop instruction itself is executed the pipeline is already filling with the first instructon(s) in the loop. For these to be valid none must have been fetched from beyond the end of the loop. The minimum number of instructions in a zero delay loop must be at least equal to N-1, where N is the number of processor pipe-stages
3. The final instruction in a zero-delay loop cannot be a jsr - jump to subroutine - instruction. When the processor jumps to a subroutine it will return to the instruction immediately following the jump. If a jsr is used as the last instruction in the loop, then the return will arrive in the first instruction after the loop. Since this instruction is reached by bypassing the PC increment and check operation used by the zero-delay loop, the result is to exit the loop as if a break-out jump had been issues. 

All of these need to be borne in mind when programming but none is a serious limitation. For best results the zloop should be used in the tightest inner loops. 

## Loop Unrolling

In all implementations of the loop, the overhead can be reduced by unrolling, saving cycles of execution at the expense of code size.  Even the simplest loop can reduce its execution overhead in this way, for example unrolling the first example 4 times as follows

```assembly
      mov    r1, 8      ; reduce the loop counter to 1/4 the original
top:  LOOP BODY		     ; repeat the loop body code 4 times
      LOOP BODY
      LOOP BODY
      LOOP BODY
      sub    r1, r1, 1
      bra nz top
```

The end result here is to spread the 4 cycle looping overhead over 4 iterations of the loop - ie reducing the overhead to just a single cycle per iteration which is the same as the zloop/djcc combination above. The difference is that loop unrolling bulks up the code which may cause issues if tightly coupled memory or cache is in short supply. It's also possible to unroll the zloop version too of course: unrolling once doubles the code size but reduces the overhead to a 1/2 cycle per iteration.

## Summary

The snapshot below shows how these different looping structures compare when considering the 3 pipe stage version of Ghyston running a tight 5 instruction loop.

![LoopStats](LoopStats.png)

The ZLOOP with DJMI breakout is always the fastest here for any like-for-like loop unrolling																
ZLOOP with DJMI also gives the choice of matching the speed of any other method, but using significantly fewer instructions (ie less loop unrolling) which can be a boon when TCM or cache is in short supply		

## Benchmark Examples

### Digits of Pi

One of the tests in Ghyston's regression suite is a program to calculate digits of Pi using a [spigot algorithm](http://web.archive.org/web/20110716080608/http://www.mathpropress.com/stan/bibliography/spigot.pdf).

The code has been ported and optimized for Ghyston's instruction set and pipeline from a previous version written for the [OPC7 CPU](https://revaldinho.github.io/opc/opc7spec.html). 

Program execution is dominated by 32 bit integer division and multiplication. Using different assembly time options, the following table was computed.

![PiLoopStats](PiLoopStats1.png)

<u>Table 1: Pi Spigot Benchmark Timing, using 3 stage Ghyston Pipeline and software multiplication routine</u>

Row 1 shows the baseline performance for the Pi-spigot-rev program, using conventional looping and software routines for the multiply and integer division operations. 

The next three rows show the impact of adding ZLOOP and DJxx instructions into the ISA. Adding DJNZ improves throughput by 8%; adding ZLOOP alone improves it by 14%; combining the two gives an uplift of 25%.

![PiLoopStats](PiLoopStats2.png)

<u>Table 2: Pi Spigot Benchmark Timing, using 3 stage Ghyston Pipeline and hardware multiplication</u>

Although this benchmark is dominated by integer division operations, it also benefits from implementing the single cycle multiply instruction in hardware as far as the cycle count is concerned. (Including the hardware multiply instruction may restrict the maximum operating frequency, but that's topic for another time.) 

The hardware multiply alone improves the benchmark cycle count by about 15%. Rebasing the performance  measurements on this new value, Table 2 shows that the uplift for the dedicated looping instructions is even more marked in this configuration. The divider loop is used more often than the (software) multiplier loop and the looping instructions provide better acceleration for it.

![PiLoopStats](PiLoopStats3.png)

<u>Table 3: Pi Spigot Benchmark Timing, using 3 stage Ghyston Pipeline, hardware multiplication and loop unrolling</u>

Staying with the multiplication in hardware, Table 3 shows how loop unrolling both improves performance and increases the code size. In this benchmark only the inner loop of the integer division routine is unrolled. The table shows results for 0, no unrolling, and unrolling to process either 2 or 4 bits in each run through the loop. The 100% performance measure is the same as in table 2 - running the benchmark with no unrolling and no dedicated looping instructions but keeping the single cycle multiplication in hardware.

Simply unrolling the loop twice and staying with the conventional counting and branch instructions immediately betters the result seen in the previous table of using the zloop instruction alone. Unrolling to process 4 bits per loop improves the performance beyond the best result in Table 2. At this point however the code size has increased from 117 instructions to 139.

Adding the zloop and djnz instruction into the test still improves performance over the unrolling alone, but the returns are diminishing: the more the loop is unrolled, the fewer cycles can be saved branching from bottom to top. Unrolling the loop 8 or even 16 times would both improve overall performance and reduce the benefit from zloop and djnz almost to nil. 

The benchmark at least shows how these dedicated looping instructions can help to balance code size and performance: using just the looping instructions and no unrolling is close to matching the performance of the 4 times unrolled loops while retaining the smallest code size.



