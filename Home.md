# RV32I Implementation

## Instruction Set Architecture (ISA)
"To command a computer’s hardware, you must speak its language.
The words of a computer’s language are called instructions, and its
vocabulary is called an instruction set" (David A Patterson and John L. Hennessy p.166). Two ISA's may have a way to command a jump or branch, but the ISA specifies to the hardware how that jump or branch is handled. 
 
### RISC-V
RISCV is an open source ISA unique from x86 and ARM.
As it is open source, it is often the choice for home enthusiast and individuals without the necessary licensure for producing x86 or ARM processors. This open source aspect also means that anyone with an idea can work to have a new instruction added to the instruction set. This alone makes RISC-V an interesting ISA to explore. 

<img width="860" height="657" alt="image" src="https://github.com/ZacharyHeathcock/RV32I-notes/blob/main/Images/RISC-V%20Single%20Cycle%20Processor.png" />
Figure 1 An abstract view of the implementation
of the RISC-V subset showing the major functional
units and the major connections between them (Figure 4.12 David A Patterson and John L. Hennessy p.478)

## Control in RISC-V
The control unit handles the control of various MUX's along the process of the processor. The Control unit takes an input of 7 bits [6-0] from the instruction and maps it into 6 single bit control streams, and one 2 bit, the ALUop. These control bits select behavior of the system by changing where data is pathing by way of 2 input multiplexors. 

The ALUop control bits get sent to the specific control for the ALU. The alu control unit also takes in 4 bits of input [30, 14-12] from the instruction. This allows the ALU to do the correct operations with the data it is fed from the registers. 

## Pipelining in RISC-V
### What is Pipelining?
Pipelining breaks down the single cycle processor into more simple modules. By doing so, the processor is able to operate on different instructions at every stage of the pipeline, increasing instruction throughput. A fairly standard pipeline, and the one we will use here, is Instruction fetch, Instruction Decode, Execution, Memory, Write Back. Where IF takes an input of instruction from the registers, ID takes the current instruction and breaks it down into control logic system behaviors. Also setting which registers are being used, and what operation be executed on those. The execution uses the ALU and control unit to take in the registers and/or imm as input and output the corresponding values. Memory takes the output values of the execution phase, including operation results, register addresses, and other pertinent information and stores it into the memory, or alternatively it reads the values requested by the instruction and places that into the necessary registers. Lastly, Write back takes the correct instruction and sends it back to the PC for execution of the next operation. In a branch (or jump) this value will not simply be PC + 4.

In order to gain any value from breaking down this execution into modules, we must be able to store the states in registers. This is necessary because each stage may take more cycles than a previous. If the data was sent immediately to the next stage, then the expected value and the read value may not align, causing major issues within the function of the processor. 

### How does RISC-V handle pipelining
| Stage | Description |
| ----- | ----------- |
| Instruction Fetch (IF) | Desc1 |
| Instruction Decode (ID) | Desc2 |
| Execution (EX) | Desc3 |
| Memory (MEM) | Desc4 |
| Write Back (WB) | Desc5 |


```mermaid
flowchart LR
IF --> ID
ID --> EX
EX --> MEM
MEM --> WB
```

## Hazards
Hazards are problems introduced into the processor by piplining. These are issues that arise from multiple executions occuring at the same time and happen for a variety of reasons. Access to and updates to data can result in reading the new value instead of the old, writing two different values at the same time can raise a hazzard, and reading a value before the new one has been read are all hazards of the memory variety.

Another are of hazards comes in from jump and branch commands. When the program counter executes the next instruction, this can result in wasted resources that need to be tossed or processes that need to be stalled. Because CPU's speculate, these false speculations can be called a miss. These hazards can be handled by stalling processes when a branch is to occur, or flushing the bad data before it is read by an instruction or written to memory. 

The last common type of hazards occurs from competing for the same resources. When two operations want access to the ALU, only one can have it. This can be easily avoided with stalling, but can also be addressed by increasing the amount of resources when applicable. An example is an application requiring 8gb of ram, when the system only has 6gb to provide. Increasing the systems ram amount may address this structural hazard. 
## Simulation

## Verification

## Testing on an FPGA

### Refrences
Patterson, D. A., & Hennessy, J. L. (2021). Computer Organization and Design RISC-V edition: The hardware software interface. Morgan Kaufmann.