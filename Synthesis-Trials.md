# Synthesis Trials

This document describes some synthesis trials using different configurations of the CPU to include or exclude some instructions which might not make the final cut. 

Instructions under consideration are

- DJNZ/Z/MI/PL - loop counter decrement and conditional branches
- ZLOOP - zero-overhead loop control
- MUL - a single cycle 18x18 hardware multiply instruction
- NEG - single cycle 2's complement 
- ABS - absolute value 
- Full 32 place shifting for the barrel shifter
  - Without this option the barrel shifter is limited to 0-15 places rather than 0-31 per instruction
- Predicated Instructions: ADDIF and SUBIF

In all cases, these instructions or variations are not essential to the CPU and can be replaced with combinations of simpler instructions. The synthesis trial is to help determine the cost of adding the instructions, both in MHz and FPGA slices.  Combining this data with benchmarking data will be used to evaluate the overall cost/benefit ratio.

NB not all combinations of all features have been run through the process, but the data provided here gives some idea of which instructions are adding complexity and limiting speed. 

### Contents

+ [Contents](#contents)
+ [Synthesis and Place and Route](#synthesis-and-place-and-route)
  - [Notes](#notes)
+ [Benchmarking](#benchmarking)
+ [Comparing Two and Three Stage Pipe Performance](#comparing-two-and-three-stage-pipe-performance)
+ [Instruction Evaluations](#instruction-evaluations)
  - [ZLOOP](#zloop)
  - [DJNZ/Z/MI/PL](#djnz-z-mi-pl)
  - [MUL - Hardware Multiplication](#mul---hardware-multiplication)
  - [NEG - 2s complement](#neg---2s-complement)
  - [ABS - Absolute Value](#abs---absolute-value)
  - [Full Range Barrel Shifting](#full-range-barrel-shifting)
  - [Predicated Instructions](#predicated-instructions)
+ [Conclusion and Further Work](#conclusion-and-further-work)

### Synthesis and Place and Route

In all cases, the Ghyston CPU was synthesised in a small system comprising CPU, 8Kx32 of instruction ROM, 8Kx32 of data RAM and a small GPIO unit. All stats are for the system as a whole, although the CPU dominates the critical timing paths and LUT usage. 

Synthesis was performed for a Xilinx Spartan XC6SLX9-3ns FPGA with timing constraints set to use a 9.25ns clock period. 

Synthesis and PAR was run using 12 different strategies under SmartXplorer and the summary data for each configuration is taken from the 'best' run as far as performance is concerned. Other runs were able to use fewer FPGA resources, or less power but in this analysis we are only concerned with achieving maximum performance.

All runs completed PAR successfully and all timings are taken from the post-route static timing analysis reports.

![SynthStats](SynthStats.png)

<u>Table 1: Early Synthesis Data for the Ghyston CPU in a small subsystem.</u>

#### Notes

Synthesis with the SmartXlporer isn't an exact science. In some cases combinations of features turn out to have better performance or lower utilization or both compared with implementing that feature on its own. For the analysis here the best performance numbers for a feature are taken to be the highest frequency achieved with that feature either alone or with any combination of other features.

### Benchmarking

The other side of the performance evaluation is instruction benchmarking - which instructions improve cycle efficiency of the handful of benchmark tests available to date. The benchmarks available so far are

1. ack - a simple function implemented recursively
2. anseq - ported from the BCPL test suite and making heavy use of a software square root function
3. bigsieve - sieve of Erastosthemes implementation, packing the markers 32 to a word and so making good use of the various bit setting/clearing and testing functions, ported from the OPC7 version
4. e-spigot-rev - a spigot algorithm computing digits of E, ported from the OPC7 version, and dominated by integer division operations
5. fact - a simple recursive factorial program
6. fib - a fibonacci sequence generator
7. nqueens - the NQUEENS problem, ported from BASIC to OPC7 assembler and then to Ghyston
8. pi-spigot-rev - a spigot algorithm computing digits of Pi, ported from the OPC7 version, dominated by integer division and to a lesser extent integer multiplication

### Comparing Two and Three Stage Pipe Performance

Before looking at the instruction performance, the benchmarks were run with none of the optional instructions to compare the two and three pipe stage Ghyston configurations.

![TwoAndThreeStagePipe](TwoAndThreeStagePipe.png)

Refer to the main architecture documentation for the description of the two and three stage pipelines, but in essence the three stage pipeline will allow a more complex instruction fetch unit. For the small system considered here, the instruction fetch is done directly from a small tightly coupled memory (TCM) ROM. Both two and three pipe stage implementations achieve more or less the same MHz rating. In a more complex system where instructions might be fetched from TCM or cache or even directly from a slow memory interface, the three stage pipeline may perform better.

The main benefit of the two stage pipeline is decreased instruction latency following taken branch instructions: only one dead cycle is inserted into the pipeline rather than two for the three pipe stage version. For the handful of benchmarks here that appears to translate to a 15% cycle efficiency improvement.

All optional instructions in the evaluations below are compared for both pipeline configurations, and some perform significantly better in the three stage case  - ie some of these instructions will close the gap between two and three pipe stage implementations, for example by making looping more efficient.

### Instruction Evaluations

#### ZLOOP

![ZLoopEval](ZLoopEval.png)

ZLOOP appears to be a very effective addition to the instruction set. The instruction has a big impact on execution time for a number of benchmarks and particularly those using the software multiply, divide and square root routines all of which get a major boost. 

For the three pipe stage case, there is no loss in MHz and an significant overall improvement in performance across the entire benchmark suite. For the Two pipe stage case however, cycle improvement gains are smaller (because the penalty for branching is less) and there is some loss of MHz which means that the overall performance is slightly down on the basic machine.

The cost of adding ZLOOP is in the additional 32b loop start and end address registers and some comparison and PC muxing logic.

#### DJNZ/Z/MI/PL

![DJXXEval](DJXXEval.png)

These instructions have all been considered together for this evaluation, although we might choose to incude either the pair DJZ/DJNZ or DJMI/DJPL rather than both. (Implementing only the DJMI for example improved the maximum frequency to 106.9MHz in the 2 pipe case.)

Including the DJ instructions has more of a hit on MHZ than the ZLOOP instruction, so these are definitely not free. However, they are more generally useful (and usable) than the zero-overhead loop instruction - there are no restrictions on nesting for example - and they make for a small code saving in tight loops.

In the evaluation of cycle efficiency (described in the [Loops and Looping Control](https://github.com/revaldinho/ghyston/wiki/Looping-and-Loop-Control-in-Ghyston) document) the DJXX instructions offered impressive performance gains in the Pi spigot on the 3 state pipeline. After running all the benchmarks now and in both pipe configurations, there is a clear benefit in having the instructions for specific benchmarks, but overall there is actually a slight loss in performance for both two and three stage pipe version.

The DJXX instructions work well together with the ZLOOP, so if we consider the two as a single package and look at the results again we get this table instead.

![ZLoopDJEval](ZLoopDJEval.png)

Again, the cycle efficiency improvements are impressive - 16-21% for specific benchmarks in both pipe configurations. However, the overall MHz number has tumbled a little further again in the 2 pipe-stage case, and MHz speeds are not as good as they were for ZLOOP alone. The case for including DJXX is not compelling, unless the RTL can be tweaked to improve timing and that is certainly a possibility. Perhaps sticking with just one of the DJNZ/Z and DJMI/PL pair will make that easier.

#### MUL - Hardware Multiplication

![MulEval](MulEval.png)

The Spartan FPGA provides dedicated DSP slices, the DSP48, which implements an 18x18 integer multiplication in a single clock cycle.  If not used these slices are wasted, since they can't be used for generic logic. Targetting this for a single cycle multiply instruction then is good use of the resource. However, including the MUL instruction causes a major hit in the maximum frequency achievable. Top speed is reduced from 114MHz to under 90Mhz for both pipe configurations.

We should expect the pi-spigot program is get a boost from this instruction as it is heavily dependent on multiplication operations (although not quite to the same extent as it is on integer division operations). Again, as with the DJXX instructions there was a broad hint to this effect in the [looping evaluation](https://github.com/revaldinho/ghyston/wiki/Looping-and-Loop-Control-in-Ghyston). There is a big speed up in the Pi benchmark, and more so for the 2 pipe-stage configuration. However, this improvement of 13% at best doesn't offset the loss of MHz for the pi-spigot. Worse still, the programs which aren't heavily reliant on multiplications at all only see the loss of MHz with no mitigation.

#### NEG - 2s complement

![NegEval](NegEval.png)

NEG is far from an essential instruction. In the benchmarks here it actually only gets used in the nqueens test where it can save an instruction in a small section of code computing the absolute value of a number. It's not a universally popular instruction - here's a quick unscientific poll of other CPUS:

![NotNeg](NotNeg.png)

ARM has the both normal and reverse subtract operations which makes NEG 'free'. The Ferranti F100-L has the same reverse subtract operation too.

In the analysis for Ghyston then, NEG doesn't cost much in the way of MHz for the three pipe stage configuration, provides a 1.6% speed up in the best case and no loss of performance overall. For the two stage pipeline, there's more of a MHz loss and that outweighs any benefit in the best case and costs over 4% of performance over the whole benchmark suite. 

#### ABS - Absolute Value

Related to the NEG operation is ABS - this instruction computes the 2's complement of a given register and, if the result is positive writes the new value back to the register file. 

In the benchmark tests here, the only time NEG was used was in a small section of code computing an absolute value for a number. Statistics for the NEG instruction weren't compelling, see above, so perhaps simply implementing the absolute function as an instruction would be better.

This is the original code.

```
     sub   r1,r1, r2    # T= A(X)-A(Y)
     bra pl next
     movi  r0, 0
     sub   r1, r0, r1
next:
```

This is the code with the NEG instruction implemented.

          sub   r1,r1, r2    # T= A(X)-A(Y)
          bra pl next
          neg   r1, r1
    next:
FInally this is the code with the single ABS instruction.

         sub   r1,r1, r2    # T= A(X)-A(Y)
         abs   r1, r1
The table below gives the cycle counts for the different sequences for positive and negative numbers and for the different pipe line depths

![AbsComparison](AbsComparison.png)

 Implementing the NEG instruction actually only saved one instruction and one clock cycle when the a negative number was presented to the code. Even so, in the nqueens tests this improved cycle efficiency by up to 2%. Using a single ABS instruction reduces the code to just 2 instructions and two cycles in all cases, so we should expect to see much better cycle efficiency for this particular test. However the new instruction introduces some additional logic on the register file write enable logic, using the value of the newly computed sign bit to determine whether or not to block the register write. This, and the related bypass path through the register file, is usually the critical timing path for the CPU, so to go with the improved cycles efficiency we might also see some MHz loss in operating frequency.

The next table shows the overall effect of these conflicting behaviours in practice.

![AbsEval](AbsEval.png)

The improvement in cycle efficiency for the nqueens test is clear at 6-7%, depending on the pipe-depth of the machine. However, the loss in MHz is clear too and more than outweighs the improved cycle counts for the nqueens benchmark. For the other benchmarks which don't use the instruction at all, there is no mitigation and the overall effect of the instruction is dominated by the loss in MHz.

#### Full Range Barrel Shifting

Finally, synthesis was done for a full 32 place barrel shifter and one restricted to just 16 places.

| Shift Range             | 2 Pipe Stage | 3 Pipe Stage |
| ----------------------- | ------------ | ------------ |
| 0 .. 15 bits            | 111.9MHz     | 112.1MHz     |
| 1 .. 31 bits            | 102.7MHz     | 105.7MHz     |
| Performance Improvement | -8.23%       | -5.21%       |

Loss in maximum frequency is significant here, particularly for the 2 pipe stage case. It's unlikely that any of the benchmarks in this particular basket would offset the MHz drop with improved cycle efficiency.

![Shift32Eval](Shift32Eval.png)

Indeed, running over the whole benchmark suite there are some cycle improvements, particularly in tests using the integer division routine, but they are not enough to offset the loss in MHz in either pipe stage configuration.

Limiting shifts to 16 places isn't a major restriction - it's easy to use two instructions to get a 32 place shift - although it is inconvenient from a programming point of view, particularly for byte handling using the word-wide load/store operations. 

#### Predicated Instructions

Predicated instruction ADDIF and SUBIF were considered to speed up some of the integer maths benchmarks - see the separate document [Predicting Predication Performance](https://github.com/revaldinho/ghyston/wiki/Predicting-Predication-Performance)

![PredEval](PredEval.png)

Performance predictions were accurate for the pi-spigot program. Other programs using integer multiplication, division and square root functions benefitted too and in fact the factorial program was the largest beneficiary when using the two pipe machine.

Cost predictions were also good for the three stage machine - there was no appreciable loss in MHz from implementing these instructions. The two stage machine did lose about 7% of operating speed. This more than outweighed the benefit for the best case benchmarks as well as for the whole 

### Conclusion and Further Work

Based on the data here, the only instruction which is an obvious improvement on the basic machine is ZLOOP.  This provides significantly improved cycle efficiency on specific benchmarks and a comfortable overall improved cycle efficiency across the entire set. It's particularly good for the three pipe configuration, but still a good addition for the lower latency two pipe case.

The DJXX instructions also provide a significant boost to specific benchmarks, but disappointingly do not have the same easy justification across the whole benchmark set as does the ZLOOP instruction. Employing DJNZ/Z/MI/PL and ZLOOP together appears attractive, and does produce almost additive cycle efficiency improvements, but the loss of MHz for this combination means that overall performance is still less than when using ZLOOP alone. 

- Perhaps there is some recoding of the RTL which could be done to reduce MHz drop for DJXX ?

The case for inclusion of the multiplier is very clear cut - it's out. Although it improves cycle counts in a few of the benchmarks, the hit in maximum operating speed is so much that it always ends up reducing overall performance. For benchmarks which don't use multiply operations at all there are no mitigating factors. 

- Investigate a generic hardware accelerator interface for a multiplier unit

The negate instruction isn't popular in other CPUs, and provide only a marginal gain here in the three-pipe stage case, and a slightly negative one in the two pipe stage configuration. Even so, if the DJXX instructions were being implemented, then NEG at least synthesizes faster than those instructions in which case DJXX would be the limiting factor in processor MHz and NEG could be considered free. It's not a compelling case for inclusion. 

- would a reverse subtraction be more generally useful (and no slower)?

Implementing ABS was evaluated too, aiming to improve cycle and code efficiency further for the one benchmark where NEG was used to accelerate an absolute value computation. This instruction provided a significant boost for the one case in reducing cycle count by up to 7%, but also caused a loss of MHz which more than outweighed the saving. Like the MUL instruction, ABS can't justify its inclusion on any single benchmark here and over the whole set degrades performance significantly and particularly for the 2 pipe stage case.

Considering the full barrel shifter, it seems that limiting the shift distance to the range 0-15 appears to be the best plan - it saves some small amount of hardware and doesn't impact maximum operating speed significantly. A full 32 place shifter would be more convenient, but the 5-8% loss of MHz just seems too high a price to pay. None of the benchmarks here would come close to recovering that kind of dent in the operating frequency.

Finally on predication, there are two conclusions to draw. The two pipe machine doesn't benefit at all from the proposed ADDIF, SUBIF instructions because the loss in MHz by adding logic onto the critical timing path outweighs any improvement in cycle efficiency. The three pipe machine on the other had loses almost no MHz, since the new logic does not appear in any critical path, and gains the most by eliminating dead cycles in the deeper pipeline. 

One last note: the original design goal for Ghyston was to hit a 100MHz operating frequency, building for the Spartan 6 XC6SLX9 -3ns FPGA. This goal has been exceeded with the 112MHz result for the core instruction set, and having beaten the target it would be good to keep that improved level of performance. However, relaxing back to the 100MHz goal, only the MUL instruction would fail to hit the required performance. From that point of view any or all of the other instructions could still be included. A final decision may been to be postponed until more of the non-CPU system logic and busses are implemented.