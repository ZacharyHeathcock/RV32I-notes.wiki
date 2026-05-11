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

## Pipelining in RISC-V
### What is Pipelining?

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

## Simulation

## Verification

## Testing on an FPGA

### Refrences
Patterson, D. A., & Hennessy, J. L. (2021). Computer Organization and Design RISC-V edition: The hardware software interface. Morgan Kaufmann.