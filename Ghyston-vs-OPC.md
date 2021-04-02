# Comparing Ghyston with the OPC Machines

### Contents

* [Background](#background)
* [Benchmarks](#benchmarks)
* [Comparing CPUs](#comparing-cpus)
  + [Code Size](#code-size)
  + [Performance](#performance)
  + [FPGA Resources](#fpga-resources)
* [Conclusions and Further Work](#conclusions-and-further-work)

## Background

Although Ghyston doesn't have any real commonality with the previous [One Page Computing (OPC) project](https://revaldinho.github.io/opc/) as far as the structure of the CPU is concerned, the assembler and many of the benchmarks were ported directly.

Ghyston is a fully pipelined, Harvard Architecture CPU where all instructions complete in a single cycle once the pipeline is full. The instruction word is 24 bits wide and the data word is 32 bits wide. There are two build-time configurations currently, enabling a 2 or 3 pipe-stage version to be built. Additionally, and described elsewhere, a number of optional instructions are being evaluated on top of the core instruction set. Some of these will improve performance of Ghyston further and will be included in any updated analysis later.

OPC6 is a 16 bit data, 16bit instruction von Neumann machine, with shared instruction and data memory access. It is controlled by a state machine which has Fetch, Effective Address/Data Calculation (EAD), Execute, Read/Write memory and Write Back Pointer states (for the late addition of PUSH/POP instructions). It's not properly pipelined, but the fetch and execute phases can overlap so that for many instructions, only 2 cycles are required (EAD/Execute). Furthermore some instructions don't require a second operand to be read from the register file and so are able to skip the EAD step. These take just one cycle to execute.

OPC7 is a simplified version of OPC6, but with a full 32 bit data and instruction word. The main goal of OPC7 was to make more readable code for the implementation (addressing the one-page-of-verilog constraint) but also to try and improve the clock speed despite doubling the width of the ALU. There are two main simplifications in OPC7. Firstly, the PUSH and POP instructions were dropped, removing the need to have extra register file ports for writing back pointers as well as memory data. In all the OPC machines indexed addressing is a fundamental part of the machine, so removing PUSH and POP is not a great loss. Secondly, the state machine logic was simplified so that processing of all instructions passes through the EAD step. This removed some code and in particular reduced the flag handling logic for the predicated evaluation of all instructions which is another key feature of these OPC machines. 

As with OPC6, the OPC7 CPU can overlap fetch and execute phases. This means that most instructions will take two cycles to complete, although in the case where instructions are 'skipped' due to the predication not being satisfied, this reduces to a single cycle. Since all OPC code makes heavy use of predication rather than short branches, this can reduce the overall cycles per instruction count to less than 2 for some benchmarks.

## Benchmarks

For this comparison just three benchmarks were used which happened to be readily available for all three machines:

1. bigsieve - sieve of Erastosthemes implementation, packing the markers 32 to a word and so making good use of the various bit setting/clearing and testing functions, ported from the OPC7 version
2. nqueens - the NQUEENS problem, ported originally from BASIC in the [Rosetta Code project](https://rosettacode.org/wiki/N-queens_problem)
3. pi-spigot-rev - a spigot algorithm computing digits of Pi which has been used to evaluate and test almost all of the OPC CPUs. Originally this was ported from a 6502 implementation, but later was rewritten from scratch to improve the use of predication but also to handle overflow conditions and enable calculation of much longer streams of digits than the original. 

There are a couple of inequalities in the benchmarks to consider across the different implementations.

Firstly, both OPC7 and Ghyston are performing full 32 bit integer arithmetic while OPC6 is using 16 bit operations. OPC6 is also able to address less memory that the other two machines. So, for both bigsieve and pi benchmarks here, OPC6 would not be able to find as many primes or compute as many digits of pi as the two 32 bit machines. For the range of primes/digits chosen in these short benchmarks this doesn't matter,  but strictly speaking, to better match up the CPUs, the OPC6 code would have to be rewritten to use 32 bit arithmetic which would definitely bulk up the code and slow things down. 

Secondly for the tests which were immediately available, the OPC6 code had unrolled the integer division loop in the Pi test by 4x. For the other CPUs the code was available with and without this unrolling, but for the purposes of this comparison we are looking at all CPUs having the same degree of unrolled loops for that test.

## Comparing CPUs

The following table shows a comparison for all the different CPUs, and setting the OPC7 performance as the reference point.

![OPCvsGhyston](OPCvsGhyston.png)

<u>Table 1: Comparison of OPC6 and OPC7 vs Ghyston for selected benchmarks</u>

### Code Size

For these the 24bit instruction word Ghyston CPU achieves a code density very close to that of the 16 bit OPC6. Both these machines are nearly 30% better than OPC7.

### Performance

Performance measured here takes into account the cycle efficiency and the maximum frequency achieved when synthesizing into the same Xilinx Spartan XC6SLX9-3 target FPGA. All CPUs were built inside a small system consisting of program/data RAM and system logic blocks. 

The OPC6 system synthesizes to about 103MHz in this FPGA, while OPC7 managed a slightly higher 105MHz. (In fact OPC7 synthesizes to around 120MHz for the CPU alone, whereas the OPC6 didn't significantly improve on the 103MHz figure - so there is probably some scope for improving the OPC system timing.)

OPC6 out-performs OPC7 on these benchmarks by about 16%.  This is mainly because it hasn't lost significant MHz compared with the OPC7 synthesis, and the ability to execute some instruction in 1 rather than 2 cycles has improved its overall throughput. This shows up in the bottom line of the table where OPC6 needs only 1.7 cycles per instruction compared with 2.08 for OPC7. Again, Ghyston has the best throughput, thanks to its fully pipelined structure and separate instruction and data memory ports, needing just 1.19 cycles per instruction for the 2 pipe version and 1.38 cycles/instruction in 3 pipe configuration.

Ghyston bested both the other CPUs with a 112MHz operating frequency for both the 2 and 3 pipe configurations. So, with a head-start in MHz and improved cycle efficiency over the OPC machines, it's not a surprise that the two Ghyston configurations come out on top with a near 100% speed up over OPC7 for Ghyston's two pipe option, and a 71% speed up for the three pipe setting.

### FPGA Resources

More synthesis on the CPUs standalone is needed to make a comparison here.

Initial results show that OPC7 needs nearly double the number of slices of OPC6. Ghyston needs about 50% more slices again compared with OPC7. Ghyston has double the performance of OPC7 however, and it may be possible to build in fewer slices if settling for lower performance.

In all cases the number of slices required is relatively low - it's easily possible to fit multiple CPUs onto a single XC6SLX9 FPGA.

## Conclusions and Further Work

Ghyston wins out in this comparison by quite a way.

The main goal of the OPC projects was to build small processors in one page of readable code, so both OPC6 and 7 are somewhat compromised in feature sets. Nonetheless they are surprisingly effective, particularly OPC6, and suitable for use in microcontroller type applications (both support hardware and software interrupts for example) in FPGAs. OPC6 has a somewhat restricted address range  - 128KBytes (64K words) of program/data memory and a separate 128KByte address space. OPC7 removes this limitation with a 20bit memory and IO space,  but really only improves on performance when full 32bit data processing is required.

Ghyston manages to more or less match the code density of the smaller OPC6 CPU while outperforming both through a combination of improved cycle efficiency and being able to reach a higher MHz figure in synthesis. This is for the basic CPU, and some optional instructions being considered will improve this further - for example the zero loop (ZLOOP) instruction alone would boost the performance of the Pi benchmark by up to 15%. The comparison will be revisited once the instruction set is final, but this will only widen the gap between Ghyston and OPCs.

Elsewhere, the OPC7 synthesis might be bettered, since the system synthesis is so much slower than the original standalone CPU synthesis. This might mean some tweaks to the CPU, the system or just the Xilinx tools settings.



