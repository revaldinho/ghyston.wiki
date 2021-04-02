# Synthesis Trials

This document describes some synthesis trials using different configurations of the CPU to include or exclude some instructions which might not make the final cut. 

Instructions under consideration include

- DJNZ/Z/MI/PL - loop counter decrement and conditional branches
- ZLOOP - zero-overhead loop control
- MUL - a single cycle 18x18 hardware multiply instruction
- NEG - single cycle 2's complement 
- Full 32 place shifting for the barrel shifter
  - Without this option the barrel shifter is limited to 0-15 places rather than 0-31 per instruction

In all cases, these instructions or variations are not essential to the CPU and can be replaced with combinations of simpler instructions. The synthesis trial is to help determine the cost of adding the instructions, both in MHz and FPGA slices.  Combining this data with benchmarking data will be used to evaluate the overall cost/benefit ratio.

NB not all combinations of all features have been run through the process, but the data provided here gives some idea of which instructions are adding complexity and limiting speed. 

### Contents

+ [Synthesis and Place and Route](#synthesis-and-place-and-route)
  - [Notes](#notes)
+ [Benchmarking](#benchmarking)
+ [Comparing Two and Three Stage Pipe Performance](#comparing-two-and-three-stage-pipe-performance)
+ [Instruction Evaluations](#instruction-evaluations)
  - [[ZLOOP](https://github.com/revaldinho/ghyston/wiki#zloop---zero-overhead-loop)](#-zloop--https---githubcom-revaldinho-ghyston-wiki-zloop---zero-overhead-loop-)
  - [[DJNZ](https://github.com/revaldinho/ghyston/wiki#djnz---decrement-register-and-jump-if-non-zero)/[Z](https://github.com/revaldinho/ghyston/wiki#djz---decrement-register-and-jump-if-zero)/[MI](https://github.com/revaldinho/ghyston/wiki#djmi---decrement-register-and-jump-if-minus)/[PL](https://github.com/revaldinho/ghyston/wiki#djpl---decrement-register-and-jump-if-plus)](#-djnz--https---githubcom-revaldinho-ghyston-wiki-djnz---decrement-register-and-jump-if-non-zero---z--https---githubcom-revaldinho-ghyston-wiki-djz---decrement-register-and-jump-if-zero---mi--https---githubcom-revaldinho-ghyston-wiki-djmi---decrement-register-and-jump-if-minus---pl--https---githubcom-revaldinho-ghyston-wiki-djpl---decrement-register-and-jump-if-plus-)
  - [[MUL - Hardware Multiplication](https://github.com/revaldinho/ghyston/wiki#mul---multiply)](#-mul---hardware-multiplication--https---githubcom-revaldinho-ghyston-wiki-mul---multiply-)
  - [[NEG - 2's complement instruction](https://github.com/revaldinho/ghyston/wiki#neg---negate---2s-complement-inversion)](#-neg---2-s-complement-instruction--https---githubcom-revaldinho-ghyston-wiki-neg---negate---2s-complement-inversion-)
  - [Full Range Barrel Shifting](#full-range-barrel-shifting)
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

#### [ZLOOP](https://github.com/revaldinho/ghyston/wiki#zloop---zero-overhead-loop)

![ZLoopEval](ZLoopEval.png)

ZLOOP appears to be a very effective addition to the instruction set. There is some loss of MHz in the two state pipeline case, but even this is more than offset by the overall improvement in cycle efficiency. The instruction has a big impact on execution time for a number of benchmarks and particularly those using the software multiply, divide and square root routines all of which get a major boost. 

The cost of adding ZLOOP is in the additional 32b loop start and end address registers and some comparison and PC muxing logic.

#### [DJNZ](https://github.com/revaldinho/ghyston/wiki#djnz---decrement-register-and-jump-if-non-zero)/[Z](https://github.com/revaldinho/ghyston/wiki#djz---decrement-register-and-jump-if-zero)/[MI](https://github.com/revaldinho/ghyston/wiki#djmi---decrement-register-and-jump-if-minus)/[PL](https://github.com/revaldinho/ghyston/wiki#djpl---decrement-register-and-jump-if-plus)

![DJXXEval](DJXXEval.png)

These instructions have all been considered together for this evaluation, although we might choose to incude either the pair DJZ/DJNZ or DJMI/DJPL rather than both. (Implementing only the DJMI for example improved the maximum frequency to 106.9MHz in the 2 pipe case.)

Including the DJ instructions has more of a hit on MHZ than the ZLOOP instruction, so these are definitely not free. However, they are more generally useful (and usable) than the zero-overhead loop instruction - there are no restrictions on nesting for example - and they make for a small code saving in tight loops.

In both pipe configurations there is a clear benefit in having the instructions for specific benchmarks, but overall there is actually a slight loss in performance for the two stage pipe version.

The DJXX instructions work well together with the ZLOOP, so if we consider the two as a single package and look at the results again we get this table instead.

![ZLoopDJEval](ZLoopDJEval.png)

The overall MHz number has tumbled a little further in the 2 pipe-stage case, and although the numbers are positive for all cases now they are not as good as they were for ZLOOP alone.

#### [MUL - Hardware Multiplication](https://github.com/revaldinho/ghyston/wiki#mul---multiply)

![MulEval](MulEval.png)

The Spartan FPGA provides dedicated DSP slices, the DSP48, which implements an 18x18 integer multiplication in a single clock cycle.  If not used these slices are wasted, since they can't be used for generic logic. Targetting this for a single cycle multiply instruction then is good use of the resource. However, including the MUL instruction causes a major hit in the maximum frequency achievable. Top speed is reduced from 112MHz to under 90Mhz for both pipe configurations.

We should expect the pi-spigot program is get a boost from this instruction as it is heavily dependent on multiplication operations (although not quite to the same extent as it is on integer division operations). There is a big speed up in that benchmark, and more so for the 2 pipe-stage configuration. However, this improvement of 13% at best doesn't offset the loss of MHz for the pi-spigot. Worse still, the programs which aren't heavily reliant on multiplications at all only see the loss of MHz with no mitigation.

This instruction limits the CPU speed too much so should be removed from the core instruction set. An alternative co-processor could be provided instead for applications which need to use multiplication operations heavily.

#### [NEG - 2's complement instruction](https://github.com/revaldinho/ghyston/wiki#neg---negate---2s-complement-inversion)

![NegEval](NegEval.png)

NEG is far from an essential instruction. In the benchmarks here it actually only gets used in the nqueens test where it can be used to save an instruction in a small section of code which computes the absolute value of a number. It's not a universally popular instruction - here's a quick unscientific poll of other CPUS:

![NotNeg](NotNeg.png)

ARM has the both normal and reverse subtract operations which makes NEG 'free'. The Ferranti F100-L has the same reverse subtract operation too.

In the analysis for Ghyston then, NEG doesn't cost much in the way of MHz for the three pipe stage configuration, provides a 1.6% speed up in the best case and no significant loss of performance overall. For the two stage pipeline, there's more of a MHz loss and that outweighs any benefit in the best case and costs over 4% of performance overall. 

Even so, if the DJXX instructions were being implemented, then NEG at least synthesizes faster than those instructions in which case they would be the limiting factor in processor MHz, so NEG could be considered free in both two and three instruction pipelines. It's not a compelling case for inclusion. Perhaps an alterative should be considered:

- would a reverse subtraction be more generally useful (and no slower)?
- would a dedicated ABS(olute) operation be better and more representative of the actual use of NEG ?
  - in the nqueens example the NEG instruction turns a sequence of three instructions into two. For -ve numbers the cycle count remains at 3 (due to a branch) but for +ve numbers the cycle count is reduced from 3 to 2
  - using a dedicated ABS function would reduced the sequence to a single instruction
  - cycle count would be 1 for all cases
  - nqueens would get a more significant boost and possibly that would make the overall benefit positive, depending on how much, if any, hit to MHz there would be for ABS

#### Full Range Barrel Shifting

Finally, synthesis was done for a full 32 place barrel shifter and one restricted to just 16 places, but the benchmarks haven't been run with this change yet.

| Shift Range             | 2 Pipe Stage | 3 Pipe Stage |
| ----------------------- | ------------ | ------------ |
| 0 .. 15 bits            | 111.9MHz     | 112.1MHz     |
| 1 .. 31 bits            | 102.7MHz     | 105.7MHz     |
| Performance Improvement | -8.23%       | -5.21%       |

Loss in maximum frequency is significant here, particularly for the 2 pipe stage case. It's unlikely that any of the benchmarks in this particular basket would offset the MHz drop with improved cycle efficiency.

Limiting shifts to 16 places isn't a major restriction - it's easy to use two instructions to get a 32 place shift - although it is inconvenient from a programming point of view, particularly for byte handling using the word-wide load/store operations. 

### Conclusion and Further Work

Based on the data here, the only instruction which is an obvious improvement on the basic machine is ZLOOP.  This provides significantly improved cycle efficiency on specific benchmarks and a comfortable overall improved cycle efficiency across the entire set. It's particularly good for the three pipe configuration, but still a good addition for the lower latency two pipe case.

The DJXX instructions also provide a significant boost to specific benchmarks, but disappointingly do not have the same easy justification across the whole benchmark set as does the ZLOOP instruction. Employing DJNZ/Z/MI/PL and ZLOOP together appears attractive, and does produce almost additive cycle efficiency improvements, but the loss of MHz for this combination means that overall performance is still less than when using ZLOOP alone. 

- Perhaps there is some recoding of the RTL which could be done to reduce MHz drop for DJXX ?

The case for inclusion of the multiplier is very clear cut - it's out. Although it improves cycle counts in a few of the benchmarks, the hit in maximum operating speed is so much that it always ends up reducing overall performance. For benchmarks which don't use multiply operations at all there are no mitigating factors. 

- Investigate a generic hardware accelerator interface for a multiplier unit

The negate instruction isn't popular in other CPUs, and provide only a marginal gain here in the three-pipe stage case, and a slightly negative one in the two pipe stage configuration. It should be dropped, but there is scope to consider a reverse subtract or absolute value instruction instead.

- Run a trial of ABS in nqueens to see what the best case performance would be

Limiting the barrel shifter to 0-15 places appears to be the best plan - it saves some small amount of hardware and doesn't impact maximum operating speed significantly. A full 32 place shifter would be more convenient, but the 5-8% loss of MHz just seems too high a price to pay.

