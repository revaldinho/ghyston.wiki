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

## Synthesis and Place and Route

In all cases, the Ghyston CPU was synthesised in a small system comprising CPU, 8Kx32 of instruction ROM, 8Kx32 of data RAM and a small GPIO unit. All stats are for the system as a whole, although the CPU dominates the critical timing paths and LUT usage. 

Synthesis was performed for a Xilinx Spartan XC6SLX9-3ns FPGA with timing constraints set to use a 9.25ns clock period. 

Synthesis and PAR was run using 12 different strategies under SmartXplorer and the summary data for each configuration is taken from the 'best' run as far as performance is concerned. Other runs were able to use fewer FPGA resources, or less power but in this analysis we are only concerned with achieving maximum performance.

All runs completed PAR successfully and all timings are taken from the post-route static timing analysis reports.

![SynthStats](SynthStats.png)

<u>Table 1: Early Synthesis Data for the Ghyston CPU in a small subsystem.</u>

## Notes

In the table above, row 1 is the baseline for comparison.

### ZLOOP

ZLOOP appears to be more or less 'free'. It doesn't affect the critical timing paths of the design at all (as expected). The additional loop start and end registers and some comparator logic add around 50 slices to the FPGA resource usage. Early data for the pi spigot benchmark (described in [Looping and Loop Control in Ghyston](https://github.com/revaldinho/ghyston/wiki/Looping-and-Loop-Control-in-Ghyston)) shows ZLOOP improving performance by around 15%. Signs are good for inclusion for this one.

### DJNZ/Z/MI/PL

These dedicated loop control instructions aren't quite free in implementation. Top speed is reduced by around 3%, and system cost is raised by ~40 slices. However these instructions are more generally useful (and usable) than the zero-overhead loop instruction, and again early data from the pi-spigot shows some good performance improvement of ~8% more than balancing out the loss in MHz. Combining these instructions with ZLOOP also appears to add their relative benfits together. Promising, but need to seem more benchmark data.

### Full Range Barrel Shifting

The baseline data in the table shows 111MHz achieveable with the barrel shifter limited to 0-15 places per instruction. In a 32b machine it would be nice, from a programming point of view, to have the full 0-31 range available but there is a clear cost to this one. The additional hardware is only ~16 slices, but enabling the full 32 bit range reduces the maximum clock frequency by nearly 8%.  It's unlikely this can be recovered in the basket of benchmarks available so far. It might be more useful in dealing with byte and half-word handling code, able to shift any byte to the LSB position in one instruction ... but again this can easily be done with two shift instructions anyway. Probably won't make the cut.

### Hardware Multiplication

The Spartan FPGA provides dedicated DSP slices, the DSP48, which implements an 18x18 integer multiplication in a single clock cycle.  If not used these slices are wasted, since they can't be used for generic logic. Targetting this for a single cycle multiply instruction then is good use of the resource, but more importantly there is a major hit in Mhz. Top speed is reduced to around 87MHz enabling only the hardware multiply and none of the other instructions here. Adding the multiply and all the looping instructions appears to reduce that further to 85MHz. That's a loss of around 24% of performance. 

The pi-spigot program is dominated by integer division operations, followed by integer multiplications. So, there is a big speed up in that benchmark by including this instruction in place of a software routine. However, for the program as a whole the benefit was only  15% - clearly not outweighing the cost of implementation. 

Need to see some more benchmarks, but probably hardware multiply is better provided by way of a co-processor rather than in the core of the CPU.

### NEG - 2's complement instruction

No synthesis data for this option yet, but it's a rarely used instruction so needs to be more or less free in terms of MHz and FPGA resources. It's not a universally popular instruction in CPUs. Here's an unscientific poll of CPUs with NOT and NEG instructions

![NotNeg](NotNeg.png)

ARM has the both normal and reverse subtract operations which makes NEG 'free'. Perhaps reverse subtract would be a better option for Ghyston too?