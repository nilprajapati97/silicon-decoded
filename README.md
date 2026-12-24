<div align="center">

![Silicon Decoded — Computer Architecture & Kernel Design](assets/engineering-banner.svg)

**Computer Architecture & Kernel Design**

[Start here](#start-here) · [Roadmap](#architecture-roadmap) · [CPU reading guide](#reading-guide) · [Instruction exercise](#try-tracing-an-addition)

</div>

## About

A systems-design reference exploring the connection between CPU architecture, operating-system scheduling, interrupt handling and low-level kernel development. The notes and examples are for study and experimentation.

## Start here

| Track | Focus |
| :--- | :--- |
| [Single-threaded CPU](01-single-threaded-cpu/) | Instruction execution, datapath, memory and ALU |
| [Scheduler](02-scheduler/) | Scheduling concepts and design |
| [High-frequency ISR design](03-high-frequency-isr-design/) | Interrupt handling and system responsiveness |
| [Kernel development](04-kernel-development/) | Low-level kernel concepts and experiments |
| [Technical questions](Questions.Md) | Review and interview preparation |

## Architecture roadmap

```mermaid
flowchart LR
  A[Instruction encoding] --> B[Decode]
  B --> C[Execute]
  C --> D[Memory and writeback]
  D --> E[CPU and OS interaction]
  E --> F[Scheduling and interrupts]
```

## CPU deep dive

How does a sequence of bits turn into an arithmetic operation? Follow one instruction from its encoding to the hardware that executes it.

## Reading guide

| Topic | Question to keep in mind |
| --- | --- |
| [Architecture overview](01-single-threaded-cpu/Architecture/00_Overview.md) | Which blocks participate in executing an instruction? |
| [Instruction set](01-single-threaded-cpu/Architecture/01_ISA.md) | Which bits specify the operation and operands? |
| [Memory model](01-single-threaded-cpu/Architecture/02_Memory_Model.md) | How does the processor address data? |
| [Arithmetic logic unit](01-single-threaded-cpu/Architecture/03_ALU.md) | How does the ALU select a result? |
| [Decoder](01-single-threaded-cpu/Architecture/04_Decoder.md) | How does the opcode become control signals? |

## Try tracing an addition

Take the illustrative operation `R3 ← R1 + R2`. With R1 holding 7 and R2 holding 5, follow the path to a result of 12.

```mermaid
flowchart TD
  I[Instruction] --> D[Decoder]
  I --> R[Register file]
  D -->|Select addition| A[ALU]
  R -->|7 and 5| A
  A -->|12| W[Write back to R3]
  D -->|Enable register write| W
```

Now change the operation to subtraction. Which control signal changes, and which parts of the data path stay the same?

## Related repositories

[Embedded Linux Handbook](https://github.com/nilprajapati97/embedded-linux-handbook) · [Silicon Decoded](https://github.com/nilprajapati97/silicon-decoded) · [Byte Lab](https://github.com/nilprajapati97/byte-lab)
