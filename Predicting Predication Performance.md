

# Predicting Predication Performance

### Contents

+ [Contents](#contents)
+ [Background](#background)
+ [Division Routine Code](#division-routine-code)
+ [Multiplication routine](#multiplication-routine)
+ [The Pi Spigot Benchmark](#the-pi-spigot-benchmark)
  - [Static Code Analysis](#static-code-analysis)
  - [Dynamic Code Analysis](#dynamic-code-analysis)
+ [Cost of Implementation](#cost-of-implementation)
+ [Conclusion](#conclusion)
+ [Next Steps](#next-steps)
+ [Further Changes](#further-changes)

### Background

One area where the OPC machines can be more efficient than Ghyston is in their use of predicated execution of instructions.

Nearly all of the OPC instructions can specify a condition code field, so that the instruction is only executed if that condition is true. e.g.

```
nc.add r1, r2  ; Add r1 to r2 only if the carry flag from the previous operation is clear
```

In the OPC machines, prediction was used partly just to make branch and jump instructions work in the same way as the logic instructions, where a branch is just an addition or subtraction with the PC as the destination register. Instruction set regularity was important to keep the source code short, to meet the one page of code constraint. Predication was also able to improve the efficiency of the state machine sequenced processor's execution of instructions. In OPC6 for example, the usual instruction sequence is 3 cycles long: FETCH-EAD-EXEC. When using predication, the condition code can be evaluated in the FETCH stage, so that any failed instructions can be rejected immediately and a new FETCH done without having to go through the rest of the state machine to process the instruction.

In Ghyston's core instruction set there are no predicated operations and skipping past instructions is done in the traditional way using conditional branch operations. The downside of this approach in a pipelined processor is that any pipe stages behind a taken branch instruction need to be invalidated, and a fresh instruction fetched at the start of the pipeline. Effectively the pipeline needs to be flushed and refilled from the start. The depth of the pipeline determines how long it takes for the new instructions to reach the execution stage: the instruction latency. Ghyston has two configuration options for the pipeline depth providing a latency of either 2 or 3 cycles.

Adding predicated instructions to a pipelined machine can avoid the need for some short branches, which avoids the need to flush and refill the pipeline and save execution cycles. Reading through the benchmark code, there are some clear examples where Ghyston could be made more efficient by adopting just a handful of predicated instructions.

For the purposes of this experiment we'll consider adding just two instructions to the machine (below) and how they would affect the spigot program for calculating digits of Pi.

```
ADDIF COND Ra, Rb|Imm10
SUBIF COND Ra, Rb|Imm10
```

To fit with the existing instructions the ADDIF and SUBIF instructions become two operand instructions with the original Rdest register field being turned over to the conditional field (as it is for the existing branching operations). The first of the source operand fields then does double duty specifying a register to be used as both source and destination.

Operation is straightforward. The addition or subtraction is always executed, but the result and flags are only updated if the condition is satisfied on starting the instruction. If not, then the destination register and flags are left undisturbed, as if the instruction had been skipped. Executing the instruction takes only one cycle when the pipeline is full, and leaves no bubbles (invalid instructions) in its wake.

Using these instructions we can look at the Pi spigot benchmark. This program's execution time is dominated by integer multiplication and division operations. Improving the execution efficiency of just these two routines could have a signficant effect on the time taken to run the whole benchmark, and particularly for the deeper 3 pipe-stage machine. 

### Division Routine Code

In the unsigned integer division routine there is a block of 4 instructions which check if subtracting the divisor from the dividend is greater than or equal to zero. If it is, then the result of the subtraction is kept and the value of the quotient is increased. This block of instructions is executed 32 times on each call to the division routine.

```
     cmp r2, r3
     bra mi next
     sub r2, r2, r3
     add r1, r1, r3
next:
```

If we implement the subif and addif instructions, then the code block can be reduced to three instructions as follows.

```
     cmp r2, r3
     subif pl r2, r3
     addif pl r1, r3
```

In the new implementation, there are no branches and so no invalid pipeline stages. The code always takes 3 cycles to execute no matter the result of the initial comparison. The table below compares this with the time taken for branch taken, or not taken in the original code for both two and three pipe stage Ghyston configurations.

![DivisionCodeCost](DivisionCodeCost.png)

### Multiplication routine

In the multiplication routine there is another branch which could be replaced by predicated code in the inner loop. Unlike the division algorithm, the inner loop of the multiplication doesn't iterate a fixed number of times for every call - the code bails out once the shifted multiplier has reached zero. This is the original code (below) acting on the carry output of a shift operation and deciding whether or not to add the value of the multiplier into the product register.

```
     bra nc next
     add   r1, r1, r2 
next:
```

In this case we can replace the two instructions with just a single predicated addition:

```
     addif cs r1, r2
```

The new code executes in a single cycle in both 2 and 3 pipe stage configurations, no matter the value of the carry. The table below compares this with the cost of the original code.

![MultCodeCost](MultCodeCost.png)

### The Pi Spigot Benchmark

Looking at the existing simulation traces we can see exactly how many times these code blocks were executed and determine in each case whether the branch instruction was taken or not. The table below summarises this data and, by replacing the original code block statistics with the cycles using the predicated instructionsabove, we can see what the new cycle counts would be if ADDIF and SUBIF were implemented.

![MulDivCycles](MulDivCycles.png)

The table shows some interesting trends regarding predication.

Firstly cycles counts have gone down - the code performance is better. This is especially true for the multiplier case where the small code block improved by 50-60% depending on the pipe depth. 

Secondly, executed instruction counts have gone down for the multiplication routine but up for the division routine. In the multiplier two instructions were replaced with one. In the divider routine 4 instructions were replaced with three. However, when the original branch instruction was being used only two of those 4 instructions were actually executed when a branch was taken, and the larger cycle count was partly made up of bubbles in the pipeline following the branch. Using predication all 3 of the new instructions are executed each time through the loop.

Finally, the combination of the two factors above means that the cycles-per-instruction statistic appears to have improved. With all branches eliminated in these two very small code segments, the CPI is exactly 1.0. Actually, this is a little misleading because it includes execution of the instruction even when the result is discarded. Perhaps it would be more accurate to record the CPI in this case as 2.3 for the multiplication case and 2.4 for the division case, bearing in mind the ratio of branches taken (result discarded) and branches not taken (result retained). Even so , there is a clear reduction in cycles taken if not instructions executed no matter the CPI count for this small section.

These are all impressive speedups for both small code segments taken in isolation. More important though is how the improvements affect the multiply and divide operations as a whole, and more important again is how this improves the cycle count for the complete benchmark.

Again, we can calculate the result here by combining the data above with the original cycle counts and this is shown in the table below.

![PiPredication](PiPredication.png)

Overall, this is a good improvement particularly for the three pipe stage case. CPI numbers have gone down, cycles have gone down and we have even save a couple of instructions from program code size. Just making these keyhole optimization changes in the multiply and divide routines yields nearly 8% improved cycle counts for for the 3 pipe stage case and 2.5% for the 2 pipe stage configuration. 

In fact the OPC6 code tells us that predicated instructions aren't widely used, because in the OPC implementation and the proposed Ghyston operating mode the conditional execution is based on the standard flags. These could be updated as soon as a new instruction is executed, subject to that instruction's flag behaviour, so it's not possible to execute an instruction to, say, set the carry and then carry out a stream of instructions based on that carry value. It's more likely that the predication is used when traditionally just a single or pair of instructions might be skipped. 

Just for reference then, the code blocks below shows statistics pulled from running an OPC6 equivalent pi-spigot program, also calculating just 16 digits of Pi.

#### Static Code Analysis

```
Static Instruction Usage from ./pi-spigot-rev.lst

All Instructions

           mov         44 : ************************************************************
           jsr         16 : ************************
           add         13 : *******************
           cmp         11 : *****************
   mov[dst=pc]          8 : ************
           adc          8 : ************
           dec          6 : *********
   add[dst=pc]          5 : ********
           sto          4 : ******
   inc[dst=pc]          4 : ******
           sub          4 : ******
   dec[dst=pc]          3 : *****
            ld          3 : *****
           inc          3 : *****
          ffff          2 : ***
           lsr          2 : ***
          ffad          1 : **
          halt          1 : **
            in          1 : **
           asr          1 : **
           and          1 : **
           out          1 : **
          word          1 : **

Instructions using predication

   inc[dst=pc]          4 : ******
           sub          4 : ******
           adc          4 : ******
   dec[dst=pc]          3 : *****
           jsr          3 : *****
   add[dst=pc]          2 : ***
           add          2 : ***
   mov[dst=pc]          1 : **

Predicate usage

            nz         11 : ***********************************************
             c         10 : ******************************************
             z          2 : ************


Instruction Summary by Type

All instructions          :        143
- Single word             :         85 (59.4%)
- Two word                :         58 (40.6%)
Predicated instructions   :         23 (16.1%)
Jumps                     :         13
Short Branches            :          7
```

This data shows that predication was used for just 23 of the 143 instructions in the total program. Most of the predicated instructions were actually used to implement jumps and branches. (Remember that on OPC6 a branch is essentially and addition operation using PC as a source and the destination register.) Only 3 predicated instructions were used where a register other than the PC was the destination, and only the NZ, C and Z conditions were ever used as pre-conditions.  

#### Dynamic Code Analysis

Dynamic code analysis of the simulation trace shows how often these instructions were actually executed at runtime.

```

Dynamic Instruction Usage from ./pi-spigot-rev.trace.gz

All Instructions

           adc      27648 : ***********************************************************
           add      23034 : ***************************************************
           cmp      13892 : **********************************
           sub      13824 : *********************************
           mov       9494 : **********************
   add[dst=pc]       3488 : *********
           inc       3459 : *********
           lsr       2893 : *******
           dec       2617 : *******
   mov[dst=pc]       2557 : ******
   dec[dst=pc]       2137 : *****
           jsr       1731 : *****
           sto        906 : ***
   inc[dst=pc]        890 : ***
            ld        851 : **
            in         22 : *
           asr         22 : *
           and         22 : *
           out         22 : *
          halt          1 : *

Instructions using predication

           sub      13824 : *********************************
           adc      13824 : *********************************
   add[dst=pc]       3485 : *********
           add       2893 : *******
   dec[dst=pc]       2137 : *****
   inc[dst=pc]        890 : ***
           jsr         13 : *
   mov[dst=pc]          3 : *

Predicate usage

             c      30541 : **********************************************************
            nz       5667 : ************
             z        861 : **


Instruction Summary by Type

All instructions          :     109510
- Single word             :     102305 (93.4%)
- Two word                :       7205 (6.6%)
Predicated instructions   :      37069 (33.8%)
Jumps                     :       6045
Short Branches            :       3027
```

Although only 23 predicated instructions were used, they make up 33.8% of the total executed instruction count. Furthermore although just 3 of those instructions were non-branch/jump operations -  these instructions were the ones in the inner loop of the multiply and divide operations discussed here - they make up 28K of the 37K predicated instructions, and over 25% of the total instruction count. 

Based on these statistics, it's unlikely that there are many more opportunities to use these simple predicated instructions in the Pi program for Ghyston. Once ADDIF and SUBIF are implemented and used in the integer arithmetic routines then that all of the benefit would be achieved. 

### Cost of Implementation

For the Pi example, the performance improvement of adding ADDIF and SUBIF was easy to calculate. Predicting the cost of the instructions is a little more difficult. We're less concerned with the physical cost of additional FPGA LUTs, which will be few anyway, and more with any negative impact on the maximum operating frequency of the machine.

There is a bank of instructions free in the encoding table currently, so slotting these new op codes in is easy enough. The new instructions will incur a little more logic in the decoding phase, unpacking the instruction word into the correct pipeline fields to accommodate the slightly different use these instructions make of the usual source and destination register fields. In the three pipe configuration this logic shouldn't impact the maximum frequency at all - there is plenty of timing slack in this stage compared with the execution/bypass/memory critical path. In the two pipe machine this will add more logic into the merged instruction fetch/decoding step which has less timing slack, and also might interfere with the register bypass logic in the main critical path. We should expect a slight loss of MHz here.

At the back end of the machine (instruction execution) there shouldn't be any significant impact on timing for predicated instructions. All ALU operations will be carried out as usual and in parallel a decision is taken whether or not to write the result back to the register file based on the conditional expression and the value of the condition code register written in the previous cycle. This puts a little additional logic on the write-enable for the register file, but this signal should still be stable before the ALU result is ready to write.

### Conclusion

Some limited predication looks promising for Ghyston based on the predictions here.

In both 2- and 3- pipe depth configurations there are cycle savings to be made in program execution. 

The cost in terms of additional FPGA LUTs should be small and hasn't been examined in detail.  

Overall we should expect no real change in operating frequency for the 3 pipe machine, and that makes these predicated instructions very attractive  because the deeper pipe benefits most from squashing any bubbles after branch instructions. 

In the 2 pipe machines there may be a small loss of MHz, and that's more critical since the slowdown for short branches in this configuration is just a single cycle: a 2.5% slowdown would swallow up the entire cycles benefit in the benchmark examined here. However, there may be other places in the code for this, and other benchmarks, where some use of predication would improve cycle efficiency and provide a little more leeway for synthesis.

It's definitely worth investigating predication in some more detail over the full benchmark suite.

### Next Steps

- add just ADDIF and SUBIF (and MOVIF ?) to the instruction set 
- update the full benchmark suite to use these
- resynthesize and evaluate
  - new MHZ with the added instructions for both pipe configurations
  - new cycle counts

### Further Changes

Looking at the instruction encodings, it would be possible to make all Format E operations (any opcodes with bit 31 set) become predicated, three operand instructions. The encoding change would effectively lose one bit from the immediate field, reducing the maximum size of short immediates from 10 bits to 9 bits. That doesn't seem like a major loss. It's not clear that predication is useful for all these instructions, but it's important to retain some uniformity in instruction decoding to keep the decoding hardware regular and efficient, so making all or none of them predicated is the practical choice. 

The data from the OPC6 code suggests it's not worth making this change (see above). Whether the current Ghyston benchmarks might make use of more predication will become more obvious as the code is updated to add just ADDIF and SUBIF above.













