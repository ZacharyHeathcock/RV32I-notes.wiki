# RV32I Implementation

## Instruction Set Architecture (ISA)
### RISC-V
RISCV is an open source ISA unique from x86 and ARM.
As it is open source, it is often the choice for home enthusiast and individuals without the necessary licensure for producing x86 or ARM processors. This open source aspect also means that anyone with an idea can work to have a new instruction added to the instruction set. This alone makes RISC-V an interesting ISA to explore. 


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
