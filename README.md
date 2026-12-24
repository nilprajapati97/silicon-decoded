<div align="center">

![Silicon Decoded](https://capsule-render.vercel.app/api?type=waving&color=0:0A1A2E,50:1E3A5F,100:00BFFF&height=180&section=header&text=Silicon%20Decoded&fontSize=48&fontColor=ffffff)

[Embedded Linux Handbook](https://github.com/nilprajapati97/embedded-linux-handbook) · [Silicon Decoded](https://github.com/nilprajapati97/silicon-decoded) · [Byte Lab](https://github.com/nilprajapati97/byte-lab)

</div>

**Computer architecture · Single-threaded CPU**

How does a sequence of bits turn into an arithmetic operation? Follow one instruction from its encoding to the hardware that executes it.

## Reading guide

| Topic | Question to keep in mind |
| --- | --- |
| [Architecture overview](01_SingleThreaded_CPU/Architecture/00_Overview.md) | Which blocks participate in executing an instruction? |
| [Instruction set](01_SingleThreaded_CPU/Architecture/01_ISA.md) | Which bits specify the operation and operands? |
| [Memory model](01_SingleThreaded_CPU/Architecture/02_Memory_Model.md) | How does the processor address data? |
| [Arithmetic logic unit](01_SingleThreaded_CPU/Architecture/03_ALU.md) | How does the ALU select a result? |
| [Decoder](01_SingleThreaded_CPU/Architecture/04_Decoder.md) | How does the opcode become control signals? |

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
