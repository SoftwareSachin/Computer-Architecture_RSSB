# 🎯 Computer Organization & Architecture — Master Sheet (Exam Edition)

> **Rajasthan Senior Computer Instructor Exam**
> **Von Neumann Architecture, Registers, Micro-operations, Control Logic, Addressing, Bus Organization, I/O, DMA, Memory Organization, Cache Coherence**
> **Complete reference + 200 MCQs + cheat sheet**

---

## 📑 CONTENTS
1. Von Neumann Architecture (1-12)
2. Registers (13-25)
3. Micro-operations (26-38)
4. Instruction Cycle (39-50)
5. Control Unit & Logic (51-65)
6. Addressing Modes (66-78)
7. Bus Organization (79-90)
8. ALU & Arithmetic (91-102)
9. I/O Organization (103-115)
10. DMA (116-125)
11. Memory Organization (126-145)
12. Cache & Cache Coherence (146-165)
13. Pipelining (166-175)
14. 200 MCQs
15. Cheat Sheet

**Expected exam questions: 8-12**

---

# 1️⃣ VON NEUMANN ARCHITECTURE

## 1. Architecture vs Organization ⭐
| Architecture | Organization |
|--------------|--------------|
| WHAT computer does (logical) | HOW it does (physical) |
| Visible to programmer | Hidden |
| Instruction set, addressing | Control signals, circuits |
| Design | Implementation |

**Architecture = blueprint (WHAT); Organization = construction (HOW)**

## 2. Von Neumann Architecture ⭐⭐
Proposed by **John von Neumann (1945)**. Foundation of modern computers.

**Key concept — Stored Program:** Both DATA and INSTRUCTIONS stored in SAME memory.

**5 Components:**
1. **ALU** — calculations
2. **Control Unit** — directs operations
3. **Memory** — stores data + instructions
4. **Input** — receives data
5. **Output** — sends results

## 3. Von Neumann Features
1. Stored program concept
2. Single shared memory (data + instructions)
3. Sequential execution (one instruction at a time)
4. Shared bus
5. Binary representation

## 4. Von Neumann Bottleneck ⭐
Shared bus between CPU and memory limits performance. CPU faster than memory → CPU waits.
**Solutions:** cache, registers, Harvard architecture, pipelining.

## 5. Harvard Architecture ⭐
Separate memory + buses for data and instructions.

| Feature | Von Neumann | Harvard |
|---------|-------------|---------|
| Memory | Single shared | Separate |
| Buses | One | Two |
| Speed | Slower | Faster |
| Cost | Cheaper | Expensive |
| Use | General PCs | Microcontrollers, DSP |

**Modified Harvard** = modern CPUs (separate L1 caches, shared main memory).

## 6. CPU Components
- **ALU** — arithmetic & logic
- **Control Unit** — coordinates
- **Registers** — fast storage

CPU operations: Fetch → Decode → Execute → Store

## 7. ALU ⭐
Performs arithmetic (+,-,×,÷), logic (AND,OR,NOT,XOR), shift operations.

**Status Flags:** Zero(Z), Carry(C), Sign(S), Overflow(V), Parity(P)

## 8. Control Unit ⭐
Directs all operations. Fetches/decodes instructions, generates control signals.
Types: **Hardwired** (fast) and **Microprogrammed** (flexible).

## 9. Memory Unit
Primary (RAM, cache — fast, volatile) + Secondary (HDD, SSD — slow, non-volatile).
Accessed via MAR (address) and MBR/MDR (data).

## 10. System Bus
Three buses: **Data** (bidirectional), **Address** (unidirectional), **Control** (bidirectional).

## 11. CISC vs RISC ⭐
| Feature | CISC | RISC |
|---------|------|------|
| Instructions | Many, complex | Few, simple |
| Length | Variable | Fixed |
| Execution | Multi-cycle | Single cycle |
| Registers | Fewer | Many |
| Examples | Intel x86 | ARM, MIPS |
| Code size | Smaller | Larger |
| Control | Microprogrammed | Hardwired |

## 12. Microprocessor Generations
4004 (4-bit) → 8085 (8-bit) → 8086 (16-bit) → 80386/Pentium (32-bit) → Core i (64-bit)

---

# 2️⃣ REGISTERS ⭐⭐

## 13. Register
Small high-speed storage inside CPU. Made of flip-flops. Fastest memory.

## 14. Common Registers ⭐⭐ MEMORIZE
| Register | Function |
|----------|----------|
| **PC** (Program Counter) | Address of NEXT instruction |
| **IR** (Instruction Register) | CURRENT instruction |
| **MAR** (Memory Address Register) | Address to access memory (→ address bus) |
| **MBR/MDR** (Memory Buffer/Data Register) | Data to/from memory (→ data bus) |
| **AC** (Accumulator) | Intermediate ALU results |
| **SP** (Stack Pointer) | Top of stack |
| **PSW/FLAGS** | Status flags |
| **DR** (Data Register) | Operands |
| **INPR/OUTR** | Input/Output data |

## 15. Program Counter (PC) ⭐
Holds address of NEXT instruction. Incremented after fetch; updated on branch/jump. Also called **Instruction Pointer (IP)**.

## 16. Instruction Register (IR) ⭐
Holds CURRENT instruction. Control unit decodes the instruction in IR.

## 17. Memory Address Register (MAR) ⭐
Holds memory address to access. Connected to **address bus**. Determines max addressable memory.

## 18. Memory Buffer Register (MBR/MDR) ⭐
Holds data transferred to/from memory. Connected to **data bus**. READ: memory→MBR; WRITE: MBR→memory.

## 19. Accumulator (AC) ⭐
Holds intermediate ALU results. Central to arithmetic/logic operations.

## 20. Stack Pointer (SP)
Points to top of stack. PUSH decrements, POP increments (stack grows down typically). Used for function calls.

## 21. Program Status Word (PSW)
Holds condition flags (Z,C,S,V,P), interrupt enable, mode bits.

## 22. GPR vs Special-Purpose
- **GPR**: various uses (R0-R31, EAX, EBX)
- **Special**: specific (PC, IR, MAR, MBR, SP, PSW)

## 23. Word Length
Register size usually = word size. 32-bit CPU → 32-bit registers.

## 24. 8085 Registers
A, B, C, D, E, H, L (8-bit each); SP, PC (16-bit); Flags (8-bit). Pairs: BC, DE, HL.

## 25. Register File
Collection of registers. RISC has large register files → fewer memory accesses.

---

# 3️⃣ MICRO-OPERATIONS ⭐

## 26. Micro-operation ⭐
Smallest operation on register data. One instruction = several micro-ops. Executed in one clock cycle.

## 27. Types
Register Transfer, Arithmetic, Logic, Shift.

## 28. Register Transfer ⭐
`R2 ← R1` (R1 copied to R2, R1 unchanged). Conditional: `P: R2 ← R1`.

## 29. RTL (Register Transfer Language) ⭐
| Symbol | Meaning |
|--------|---------|
| ← | Transfer |
| , | Parallel ops |
| : | Condition |
| [ ] | Memory address |

Examples: `R1←R2`, `R1←R1+R2`, `M[AR]←R1` (store), `R1←M[AR]` (load)

## 30. Arithmetic Micro-ops ⭐
| Op | RTL |
|----|-----|
| Add | R3←R1+R2 |
| Subtract | R3←R1-R2 |
| Increment | R1←R1+1 |
| Decrement | R1←R1-1 |
| 1's complement | R1←R1' |
| 2's complement | R1←R1'+1 |

Subtraction: `R1-R2 = R1 + R2' + 1`

## 31. Logic Micro-ops ⭐
| Op | Use |
|----|-----|
| AND | Masking/clearing bits |
| OR | Setting bits |
| XOR | Toggling bits |
| NOT | Complement |

## 32. Selective Operations
- **Selective Set** (OR): set bits where mask=1
- **Selective Clear** (AND complement)
- **Selective Complement** (XOR): toggle where mask=1
- **Mask** (AND): keep bits where mask=1

## 33. Shift Micro-ops ⭐
| Type | Description |
|------|-------------|
| Logical Shift Left | Fill 0 right |
| Logical Shift Right | Fill 0 left |
| Arithmetic Shift Right | Preserve sign bit (÷2) |
| Arithmetic Shift Left | (×2) |
| Rotate Left/Right | Bits wrap around |

**ASR ÷2, ASL ×2.** Rotate = circular (bits wrap).

## 34. Shift Summary
ASR preserves MSB (sign). Rotate wraps bits. Logical shifts fill 0.

## 35. Bus & Register Transfer
Common bus + multiplexers select source register. 4 registers → 2 select lines.

## 36. Memory Transfer
Read: `DR←M[AR]`. Write: `M[AR]←R1`.

## 37. Arithmetic Logic Shift Unit
Combined unit; selection lines choose operation; output to destination.

## 38. Micro-op Timing
Each micro-op = one clock cycle. Control unit sequences them.

---

# 4️⃣ INSTRUCTION CYCLE ⭐

## 39. Instruction Cycle ⭐⭐
**Fetch → Decode → Execute (→ Store).** Some add interrupt check.

## 40. Fetch Cycle ⭐
```
1. MAR ← PC
2. MBR ← M[MAR], PC ← PC+1
3. IR ← MBR
```

## 41. Decode
Control unit reads opcode from IR, determines operation, identifies operands.

## 42. Execute
Performs operation: ADD (AC←AC+operand), LOAD, STORE, JUMP (PC←address).

## 43. Instruction Format ⭐
`[Opcode][Operand/Address]`

| Type | Format |
|------|--------|
| 3-address | OP A,B,C (R1=R2+R3) |
| 2-address | OP A,B (R1=R1+R2) |
| 1-address | OP A (AC=AC+A) |
| 0-address | OP (stack-based) |

## 44. Opcode & Operand
Opcode = operation (n bits → 2ⁿ operations). Operand = data/address.

## 45. Instruction Types
Data transfer (LOAD/STORE/MOVE), Arithmetic, Logic, Shift, Control (JUMP/CALL/RET), I/O.

## 46. Machine vs Instruction Cycle
Machine cycle = one memory access. Instruction cycle = complete instruction (multiple machine cycles).

## 47. Clock & CPI
Clock synchronizes (Hz/GHz). **CPI** = Cycles Per Instruction (lower = better).

## 48. CPU Performance ⭐
```
CPU Time = (Instructions × CPI) / Clock Rate
MIPS = Clock Rate / (CPI × 10⁶)
```

## 49. Interrupt ⭐
Signal interrupting CPU. Process: complete current instruction → save state → jump to ISR → execute → restore → resume.
Types: Hardware, Software (INT), Internal/Trap (divide by zero).

## 50. Interrupt Types ⭐
- **Maskable** (can disable) vs **Non-Maskable/NMI** (cannot)
- **Vectored** (provides ISR address) vs **Non-vectored**
- Priority-based handling

---

# 5️⃣ CONTROL UNIT & LOGIC ⭐⭐

## 51. Control Unit Function
Generates control signals coordinating all CPU operations.

## 52. Types
Hardwired Control + Microprogrammed Control (Horizontal/Vertical).

## 53. Hardwired Control ⭐
Control signals from FIXED hardware circuits (gates, decoders, flip-flops).
**Fast, fixed, complex design, used in RISC.**

## 54. Microprogrammed Control ⭐
Control signals stored as microinstructions in **Control Memory**.
**Flexible, slower, used in CISC.**
Components: Control Memory (CM), Control Address Register (CAR), Control Data Register (CDR), Sequencer.

## 55. Hardwired vs Microprogrammed ⭐⭐
| Feature | Hardwired | Microprogrammed |
|---------|-----------|-----------------|
| Implementation | Hardware circuits | Microprogram in memory |
| Speed | Fast | Slow |
| Flexibility | Hard to modify | Easy to modify |
| Cost | Lower | Higher (control memory) |
| Design | Complex | Simpler |
| Used in | RISC | CISC |

## 56. Horizontal vs Vertical Microprogramming ⭐
| Feature | Horizontal | Vertical |
|---------|-----------|----------|
| Length | Long | Short |
| Encoding | Minimal (1 bit/signal) | Encoded |
| Parallelism | High | Low |
| Speed | Fast | Slow |
| Memory | Large | Small |
| Decoder | Not needed | Needed |

## 57. Control Memory
ROM/RAM storing microprogram. Addressed by CAR.

## 58. Control Signals
Read/Write memory, register load/clear, ALU select, bus enable.

## 59. Microinstruction Format
`[Control fields][Condition][Branch address]`

## 60. Microprogram Sequencing
Next address: increment CAR (sequential), branch (conditional), mapping (from opcode), subroutine.

## 61. Instruction Decoder
Decodes opcode → control signals or microprogram address.

## 62. Timing & Control
Timing signals from clock sequence micro-ops (T0, T1, T2...).

## 63. Sequence Counter
Counts time states for micro-ops (hardwired). Reset after instruction completes.

## 64. Control Word
Set of control signals at a given time. Each bit = one signal.

## 65. Nanoprogramming
Two-level microprogramming. Microprogram points to nanoprogram. Reduces control memory size.

---

# 6️⃣ ADDRESSING MODES ⭐⭐

## 66. Addressing Mode ⭐
Way an instruction specifies operand location. Provides flexibility, efficient memory use.

## 67. Types ⭐⭐ MEMORIZE
| Mode | Operand Location | Example |
|------|------------------|---------|
| **Immediate** | In instruction | ADD #5 |
| **Direct** | Address in instruction | ADD 1000 |
| **Indirect** | Address points to address | ADD (1000) |
| **Register** | In register | ADD R1 |
| **Register Indirect** | Register holds address | ADD (R1) |
| **Indexed** | Base + index register | ADD 1000(R1) |
| **Relative** | PC + offset | branch +5 |
| **Implied** | Implied by instruction | CLA |

## 68. Immediate ⭐
Operand in instruction. `ADD #5 → AC=AC+5`. Fastest (no memory access). Constant only.

## 69. Direct ⭐
Address in instruction. `ADD 1000 → AC=AC+M[1000]`. One memory access. Also "absolute."

## 70. Indirect ⭐
Address of address. `ADD (1000) → AC=AC+M[M[1000]]`. Two memory accesses (slowest). Pointer-like.

## 71. Register ⭐
Operand in register. `ADD R1 → AC=AC+R1`. Very fast (no memory access).

## 72. Register Indirect ⭐
Register holds address. `ADD (R1) → AC=AC+M[R1]`. One memory access. For arrays/loops.

## 73. Indexed ⭐
EA = base + index register. `ADD 1000(R1) → AC=AC+M[1000+R1]`. For arrays.

## 74. Relative ⭐
EA = PC + offset. Used in branches. Position-independent code.

## 75. Base Register
EA = base register + displacement. For relocatable programs.

## 76. Implied ⭐
Operand implied. `CLA` (clear AC), `CMA` (complement AC). No operand field.

## 77. Effective Address (EA) ⭐
| Mode | EA |
|------|-----|
| Direct | address field |
| Indirect | M[address field] |
| Register Indirect | R |
| Indexed | address + index |
| Relative | PC + offset |

## 78. Memory Accesses Summary ⭐
- Immediate/Register: 0
- Direct/Register Indirect/Indexed: 1
- Indirect: 2 (slowest)

---

# 7️⃣ BUS ORGANIZATION ⭐

## 79. Bus ⭐
Set of wires for transferring data between components.

## 80. Bus Types ⭐⭐ MEMORIZE
| Bus | Carries | Direction |
|-----|---------|-----------|
| **Data Bus** | Data | Bidirectional |
| **Address Bus** | Addresses | Unidirectional (CPU→Memory) |
| **Control Bus** | Control signals | Bidirectional |

## 81. Data Bus ⭐
Bidirectional. Width = data transfer size (8/16/32/64-bit).

## 82. Address Bus ⭐
Unidirectional. Width determines addressable memory.
```
Memory locations = 2^(address bus width)
```
| Bits | Memory |
|------|--------|
| 16 | 64 KB |
| 20 | 1 MB |
| 24 | 16 MB |
| 32 | 4 GB |

## 83. Control Bus ⭐
Carries: Memory Read/Write, I/O Read/Write, IRQ, Clock, Reset, Bus Request/Grant.

## 84. Bus Width Calc ⭐
```
Total memory = 2^(address lines) × (data lines/8) bytes
```

## 85. Bus Architecture
Single bus (simple, slow) vs Multiple bus (fast, expensive).

## 86. System vs Internal Bus
System bus = CPU to memory/IO. Internal bus = within CPU.

## 87. Bus Arbitration ⭐
Deciding bus control: Daisy chaining, Polling, Independent request.

## 88. Synchronous vs Asynchronous Bus
Sync = common clock (faster). Async = handshaking (flexible).

## 89. Bus Standards
ISA, PCI, PCIe (modern fast), AGP, USB, SATA.

## 90. Bus Bandwidth
```
Bandwidth = Bus Width × Clock Frequency
```

---

# 8️⃣ ALU & ARITHMETIC ⭐

## 91. ALU
Arithmetic and logic operations.

## 92. Addition/Subtraction
Full adders. Subtraction: A-B = A + 2's complement of B.

## 93. Adders
- Half Adder: Sum=A⊕B, Carry=A·B
- Full Adder: Sum=A⊕B⊕Cin, Cout=AB+Cin(A⊕B)
- Ripple Carry (slow), Carry Look-Ahead (fast)

## 94. Multiplication ⭐
Repeated addition, **Booth's Algorithm** (signed), array multiplier, shift-and-add.

## 95. Division
Restoring and non-restoring division (subtraction + shifting).

## 96. Floating-Point (IEEE 754) ⭐
`[Sign][Exponent][Mantissa]`
- Single (32-bit): 1 sign, 8 exp, 23 mantissa
- Double (64-bit): 1 sign, 11 exp, 52 mantissa

## 97. FP Operations
Add/Sub: align exponents, add mantissas, normalize. Multiply: multiply mantissas, add exponents.

## 98. Fixed vs Floating Point ⭐
| Fixed | Floating |
|-------|----------|
| Fixed decimal | Variable (scientific) |
| Limited range | Wide range |
| Faster | Slower |
| Integers | Real numbers |

## 99. Overflow/Underflow
Overflow = result too large. Underflow = too small (near zero).

## 100. Number Representations
Sign-magnitude, 1's complement, **2's complement** (most common — single zero, easy arithmetic).

## 101. BCD Arithmetic
4 bits/digit. Add 6 correction if result > 9.

## 102. ALU Flags ⭐
| Flag | Set when |
|------|----------|
| Zero (Z) | Result 0 |
| Carry (C) | Carry/borrow out |
| Sign (S) | Negative (MSB=1) |
| Overflow (V) | Signed overflow |
| Parity (P) | Even 1s |
| Aux Carry | Carry bit 3→4 (BCD) |

---

# 9️⃣ I/O ORGANIZATION ⭐

## 103. I/O Organization
How CPU communicates with I/O devices. Challenge: devices slower than CPU.

## 104. I/O Module
Connects devices to bus. Functions: buffering, format conversion, control, error detection.

## 105. I/O Techniques ⭐⭐
Programmed I/O, Interrupt-Driven I/O, DMA.

## 106. Programmed I/O ⭐
CPU continuously checks device status (**polling**). CPU wastes time. Slowest. Simple.

## 107. Interrupt-Driven I/O ⭐
Device interrupts CPU when ready. CPU does other work meanwhile. More efficient than polling.

## 108. DMA ⭐⭐
Data transferred directly memory↔I/O without CPU. Fastest for bulk data.

## 109. I/O Techniques Comparison ⭐⭐
| Feature | Programmed | Interrupt-Driven | DMA |
|---------|------------|------------------|-----|
| CPU involvement | Continuous (poll) | Per data unit | Minimal (block) |
| Speed | Slowest | Medium | Fastest |
| Efficiency | Poor | Better | Best |
| Transfer by | CPU | CPU (ISR) | DMA controller |

## 110. Memory-Mapped vs Isolated I/O ⭐
| Feature | Memory-Mapped | Isolated |
|---------|---------------|----------|
| Address space | Shared with memory | Separate |
| Instructions | Same as memory | Special (IN/OUT) |
| Memory available | Less | Full |

## 111. I/O Ports
Input port, Output port, Bidirectional port.

## 112. I/O Processor (IOP)
Specialized processor for I/O. Frees CPU. Also called "channel" (IBM).

## 113. Buffering
Temporary storage to match CPU-device speed difference.

## 114. Handshaking
Coordination protocol: Ready, Acknowledge, Strobe.

## 115. Sync vs Async I/O
Sync = fixed timing/clock. Async = handshaking, flexible.

---

# 🔟 DMA ⭐⭐

## 116. DMA ⭐⭐
Direct Memory Access — I/O transfers data directly to/from memory WITHOUT CPU. Frees CPU, faster bulk transfer.

## 117. DMA Controller (DMAC) ⭐
Manages transfers. Takes bus control, generates addresses, counts data.
Registers: Address Register, Count Register, Control Register.

## 118. DMA Operation Steps ⭐
1. Device requests DMA
2. DMAC requests bus (**Bus Request - BR**)
3. CPU grants (**Bus Grant - BG**), pauses
4. DMAC transfers data directly
5. DMAC signals completion (interrupt)
6. CPU resumes

## 119. DMA Transfer Modes ⭐⭐
| Mode | Transfer | CPU Impact | Speed |
|------|----------|------------|-------|
| **Burst** (Block) | Whole block | Paused fully | Fastest |
| **Cycle Stealing** | One word | Slowed | Medium |
| **Transparent** | When bus free | None | Slowest |

## 120. Cycle Stealing ⭐
DMAC "steals" one bus cycle to transfer one word. CPU slowed but not stopped. Good balance.

## 121. Bus Request/Grant ⭐
BR = DMAC needs bus. BG = CPU releases bus, enters hold state.

## 122. DMA vs Interrupt-Driven ⭐
| DMA | Interrupt-Driven |
|-----|------------------|
| DMAC transfers | CPU transfers (ISR) |
| Not involved per transfer | Involved each unit |
| Faster | Slower |
| Bulk data | Smaller data |

## 123. DMA Advantages
Fast transfer, CPU free, efficient for large blocks.

## 124. DMA Disadvantages
DMAC hardware cost, cache coherence issues, bus contention.

## 125. DMA Uses
Disk↔memory, network card, sound card, graphics, bulk transfers.

---

# 1️⃣1️⃣ MEMORY ORGANIZATION ⭐⭐

## 126. Memory Hierarchy ⭐⭐
```
Registers → Cache(L1/L2/L3) → RAM → SSD → HDD → Tape
(fast,small,costly)              (slow,large,cheap)
```

## 127. Memory Characteristics
| Memory | Speed | Volatile |
|--------|-------|----------|
| Registers | Fastest | Yes |
| Cache | Very fast | Yes |
| RAM | Fast | Yes |
| SSD/HDD | Slow | No |

## 128. Primary vs Secondary ⭐
Primary = directly accessed by CPU (RAM, cache). Secondary = not directly (HDD, SSD).

## 129. RAM Types ⭐
| Feature | SRAM | DRAM |
|---------|------|------|
| Storage | Flip-flop | Capacitor |
| Speed | Faster | Slower |
| Cost | Higher | Lower |
| Refresh | No | Yes |
| Use | Cache | Main memory |

## 130. ROM Types ⭐
ROM (factory) → PROM (once) → EPROM (UV erase) → EEPROM (electrical) → Flash (block erase).

## 131. Memory Capacity ⭐
```
Capacity = 2^(address lines) × data width
```
| Capacity | Address lines |
|----------|---------------|
| 1 KB | 10 |
| 1 MB | 20 |
| 1 GB | 30 |
| 4 GB | 32 |

## 132. Byte vs Word Addressable
Byte-addressable (each byte addressed) — most common. Word-addressable (each word).

## 133. Access Types ⭐
- **Random** (RAM, O(1))
- **Sequential** (tape)
- **Direct** (disk: seek+sequential)
- **Associative** (cache, by content)

## 134. Associative Memory (CAM) ⭐
Content-Addressable Memory. Search by content, parallel comparison (fast). Used in cache, TLB. Expensive.

## 135. Memory Interleaving ⭐
Divide memory into modules accessed simultaneously. Faster, parallel access.

## 136. Virtual Memory ⭐
Disk as RAM extension. Run programs larger than RAM. Paging/segmentation. Page fault = page not in RAM.

## 137. Paging ⭐
Fixed-size **pages** (virtual) mapped to **frames** (physical) via **page table**.

## 138. Segmentation
Variable-size segments (code, data, stack). Segment table.
| Paging | Segmentation |
|--------|--------------|
| Fixed size | Variable size |
| No external fragmentation | External fragmentation |

## 139. TLB ⭐
Translation Lookaside Buffer — cache for page table entries. Speeds address translation.

## 140. Memory Management
Allocate/deallocate, track usage, protection, virtual memory.

## 141. Memory Mapping
Logical→physical address mapping (direct, associative, set-associative).

## 142. Memory Protection
Base/limit registers, protection keys, privilege levels.

## 143. Locality of Reference ⭐
- **Temporal**: recently accessed data accessed again soon
- **Spatial**: nearby data accessed soon

Basis for cache effectiveness.

## 144. Memory Bandwidth
`Bandwidth = Bus width × Frequency`

## 145. Memory Latency
Access delay. Lower = faster. Cache reduces effective latency.

---

# 1️⃣2️⃣ CACHE & CACHE COHERENCE ⭐⭐

## 146. Cache Memory ⭐⭐
Small fast memory between CPU and RAM. Stores frequently accessed data. Exploits locality. SRAM-based.

## 147. Cache Levels ⭐
| Level | Location | Speed | Size |
|-------|----------|-------|------|
| L1 | Inside core | Fastest | Smallest (KB) |
| L2 | On chip | Fast | Medium |
| L3 | Shared | Slower | Largest (MB) |

## 148. Cache Hit/Miss ⭐⭐
Hit = data in cache. Miss = fetch from memory.
```
Hit Ratio = Hits / Total accesses
Avg Time = (Hit Ratio × Cache Time) + (Miss Ratio × Memory Time)
```

## 149. Cache Mapping ⭐⭐
Direct, Fully Associative, Set-Associative.

## 150. Direct Mapping ⭐⭐
Each memory block → exactly ONE cache line.
`Cache line = (Block) MOD (Number of lines)`
Address: `[Tag][Line][Word]`. Simple, cheap, **high conflict misses**.

## 151. Fully Associative ⭐⭐
Block → ANY cache line. Address: `[Tag][Word]`. Most flexible, **lowest conflict misses**, expensive (CAM, parallel search).

## 152. Set-Associative ⭐⭐
Compromise. Cache divided into **sets**, each with multiple lines. Block → a set, any line in set. N-way (2/4/8-way). Address: `[Tag][Set][Word]`. **Most common.**

## 153. Mapping Comparison ⭐⭐
| Feature | Direct | Set-Assoc | Fully Assoc |
|---------|--------|-----------|-------------|
| Placement | One line | One set | Any line |
| Search | Fast | Medium | Slow |
| Conflict misses | High | Medium | Lowest |
| Cost | Cheap | Medium | Expensive |

## 154. Replacement Policies ⭐⭐
| Policy | Description |
|--------|-------------|
| **LRU** | Least Recently Used (most common) |
| **FIFO** | First In First Out |
| **LFU** | Least Frequently Used |
| **Random** | Random block |

## 155. Write Policies ⭐⭐
| Feature | Write-Through | Write-Back |
|---------|---------------|------------|
| Writes to | Cache + Memory | Cache only |
| Consistency | Always | Delayed |
| Speed | Slower | Faster |
| Dirty bit | No | Yes |

## 156. Write Miss Policies
Write-Allocate (load then write, with write-back). No-Write-Allocate (write-around, with write-through).

## 157. Dirty Bit
Indicates modified block (write-back). Dirty=1 → must write to memory before replacing.

## 158. Valid Bit
Indicates valid data. Valid=1 → data valid.

## 159. Cache Coherence ⭐⭐
**Problem:** In multiprocessor systems, multiple caches hold copies of same block. When one modified, others become STALE.
**Coherence:** ensuring all caches have consistent view of memory.

## 160. Coherence Protocols ⭐⭐
Snooping (bus-based) and Directory-based.

## 161. Snooping Protocol ⭐
Each cache monitors (snoops) the bus.
- **Write-Invalidate**: writing invalidates other copies (most common)
- **Write-Update**: writing updates all copies (broadcast)

## 162. MESI Protocol ⭐⭐
4 states per cache line:
| State | Meaning |
|-------|---------|
| **M** Modified | Modified, only here, memory stale |
| **E** Exclusive | Only here, matches memory (clean) |
| **S** Shared | May be in other caches, matches memory |
| **I** Invalid | Invalid/stale |

## 163. MSI & MOESI
MSI = 3 states. MOESI = 5 states (adds Owned = modified but shared).

## 164. Directory-Based ⭐
Central directory tracks which caches have copies. Scalable for many processors. No bus snooping.
| Snooping | Directory |
|----------|-----------|
| Bus monitoring | Central directory |
| Small systems | Large systems |

## 165. False Sharing
Two processors modify different data in same cache block. Block ping-pongs. Solution: padding to separate lines.

---

# 1️⃣3️⃣ PIPELINING ⭐

## 166. Pipelining ⭐⭐
Overlapping execution of multiple instructions (like assembly line).
**5 stages:** IF (Fetch) → ID (Decode) → EX (Execute) → MEM (Memory) → WB (Write Back).

## 167. Pipeline Benefits
Higher throughput. Speedup ≈ number of stages (ideal).

## 168. Pipeline Hazards ⭐⭐
1. **Structural** — hardware resource conflict
2. **Data** — needs result of previous instruction
3. **Control** — branch changes flow

## 169. Data Hazards ⭐
| Hazard | Description |
|--------|-------------|
| **RAW** (Read After Write) | True dependency (most common) |
| **WAR** (Write After Read) | Anti-dependency |
| **WAW** (Write After Write) | Output dependency |

## 170. Hazard Solutions
Data: forwarding/bypassing, stalling. Control: branch prediction, delayed branch, flush.

## 171. Flynn's Classification ⭐⭐
| Type | Instruction | Data | Description |
|------|-------------|------|-------------|
| **SISD** | Single | Single | Uniprocessor |
| **SIMD** | Single | Multiple | Vector/GPU |
| **MISD** | Multiple | Single | Rare |
| **MIMD** | Multiple | Multiple | Multiprocessor |

## 172. Parallel Processing
Multiprocessing (multiple CPUs), Multicore (cores on chip), Distributed (multiple computers).

## 173. Multiprocessor Systems
Tightly coupled (shared memory) vs Loosely coupled (message passing).

## 174. Superscalar
Multiple instructions per clock cycle. Instruction-level parallelism (ILP).

## 175. RISC Pipelining
Fixed length, simple instructions, load-store architecture → better pipelining.

---

# 1️⃣4️⃣ 200 EXAM MCQs

## SECTION A: ARCHITECTURE & VON NEUMANN (Q1-25)

**Q1.** Von Neumann stores: (A) Only data (B) Only instructions (C) Both in same memory (D) Nothing → **C**

**Q2.** Von Neumann proposed by: (A) Babbage (B) John von Neumann (C) Turing (D) Ritchie → **B**

**Q3.** Von Neumann components: (A) 3 (B) 4 (C) 5 (D) 6 → **C**

**Q4.** Stored program means: (A) On paper (B) Instructions in memory (C) In CPU (D) On disk → **B**

**Q5.** Von Neumann bottleneck due to: (A) Slow CPU (B) Shared bus CPU-memory (C) Small memory (D) No cache → **B**

**Q6.** Harvard architecture has: (A) Single memory (B) Separate data/instruction memory (C) No memory (D) Only cache → **B**

**Q7.** Computer architecture deals with: (A) How (B) What (logical) (C) Neither (D) Only HW → **B**

**Q8.** Computer organization deals with: (A) What (B) How (implementation) (C) Neither (D) Only SW → **B**

**Q9.** Brain of computer: (A) Memory (B) CPU (C) I/O (D) Bus → **B**

**Q10.** ALU performs: (A) Storage (B) Arithmetic and logic (C) Control (D) I/O → **B**

**Q11.** Control Unit: (A) Stores data (B) Performs math (C) Coordinates operations (D) Holds programs → **C**

**Q12.** CISC: (A) Complex Instruction Set Computer (B) Common ISC (C) Computer ISC (D) Control ISC → **A**

**Q13.** RISC: (A) Reduced Instruction Set Computer (B) Rapid (C) Random (D) Real → **A**

**Q14.** RISC has: (A) Many complex (B) Few simple instructions (C) None (D) Variable only → **B**

**Q15.** Intel x86 is: (A) RISC (B) CISC (C) Both (D) Neither → **B**

**Q16.** ARM is: (A) CISC (B) RISC (C) Both (D) Neither → **B**

**Q17.** First microprocessor: (A) 8086 (B) Intel 4004 (C) Pentium (D) 8085 → **B**

**Q18.** Modified Harvard used in: (A) Old computers (B) Modern CPUs (C) Calculators (D) Nowhere → **B**

**Q19.** Sequential execution feature of: (A) Harvard (B) Von Neumann (C) Parallel (D) Quantum → **B**

**Q20.** Status flag for zero: (A) Carry (B) Zero (C) Sign (D) Overflow → **B**

**Q21.** Negative result flag: (A) Zero (B) Carry (C) Sign (D) Parity → **C**

**Q22.** Fixed instruction length: (A) CISC (B) RISC (C) Both (D) Neither → **B**

**Q23.** Smaller code size: (A) RISC (B) CISC (C) Same (D) Neither → **B**

**Q24.** More registers: (A) CISC (B) RISC (C) Same (D) Neither → **B**

**Q25.** Von Neumann processes: (A) Parallel (B) Sequentially (C) Random (D) Simultaneously → **B**

## SECTION B: REGISTERS (Q26-50)

**Q26.** Holds NEXT instruction address: (A) IR (B) PC (C) MAR (D) AC → **B**

**Q27.** Holds CURRENT instruction: (A) PC (B) IR (C) MAR (D) MBR → **B**

**Q28.** Holds memory address to access: (A) PC (B) IR (C) MAR (D) AC → **C**

**Q29.** Holds data to/from memory: (A) PC (B) MAR (C) MBR (D) IR → **C**

**Q30.** Holds intermediate ALU results: (A) PC (B) Accumulator (C) MAR (D) IR → **B**

**Q31.** PC: (A) Personal Computer (B) Program Counter (C) Process Control (D) Program Code → **B**

**Q32.** IR: (A) Index Register (B) Instruction Register (C) Input Register (D) Internal → **B**

**Q33.** MAR: (A) Memory Address Register (B) Main Address (C) Memory Access (D) Main Access → **A**

**Q34.** MBR also called: (A) MAR (B) MDR (C) PC (D) IR → **B**

**Q35.** Stack Pointer points to: (A) Bottom (B) Top of stack (C) Middle (D) Memory start → **B**

**Q36.** Fastest memory: (A) Cache (B) RAM (C) Registers (D) HDD → **C**

**Q37.** Registers made of: (A) Capacitors (B) Flip-flops (C) Magnetic (D) Optical → **B**

**Q38.** After fetch, PC is: (A) Cleared (B) Incremented (C) Decremented (D) Unchanged → **B**

**Q39.** Connected to address bus: (A) MBR (B) MAR (C) AC (D) IR → **B**

**Q40.** Connected to data bus: (A) MAR (B) MBR (C) PC (D) SP → **B**

**Q41.** PSW contains: (A) Data (B) Status flags (C) Address (D) Instruction → **B**

**Q42.** GPR example: (A) PC (B) IR (C) R0-R31 (D) MAR → **C**

**Q43.** 8085 accumulator size: (A) 4-bit (B) 8-bit (C) 16-bit (D) 32-bit → **B**

**Q44.** 8085 PC size: (A) 8-bit (B) 16-bit (C) 32-bit (D) 4-bit → **B**

**Q45.** 8085 register pairs: (A) AB,CD (B) BC,DE,HL (C) XY,ZW (D) PQ,RS → **B**

**Q46.** Max addressable memory determined by: (A) Data register (B) MAR size (C) Accumulator (D) IR → **B**

**Q47.** Holds operands for ALU: (A) PC (B) Data Register (C) MAR (D) IR → **B**

**Q48.** Instruction Pointer = (A) IR (B) PC (C) MAR (D) SP → **B**

**Q49.** Register file is: (A) Single register (B) Collection of registers (C) Memory (D) Cache → **B**

**Q50.** RISC has: (A) Few registers (B) Large register file (C) No registers (D) One → **B**

## SECTION C: MICRO-OPERATIONS (Q51-70)

**Q51.** Smallest operation on register data: (A) Instruction (B) Micro-operation (C) Program (D) Macro → **B**

**Q52.** R2←R1 means: (A) R1 gets R2 (B) R2 gets copy of R1 (C) Swap (D) Add → **B**

**Q53.** RTL: (A) Register Transfer Language (B) Real Time Logic (C) Random (D) Register Timing → **A**

**Q54.** Micro-op executed in: (A) Multiple cycles (B) One clock cycle (C) No cycle (D) Variable → **B**

**Q55.** AND used for: (A) Setting (B) Masking/clearing bits (C) Toggling (D) Adding → **B**

**Q56.** OR used for: (A) Clearing (B) Setting bits (C) Toggling (D) Subtracting → **B**

**Q57.** XOR used for: (A) Setting (B) Clearing (C) Toggling bits (D) Adding → **C**

**Q58.** R1←R1+1 is: (A) Decrement (B) Increment (C) Complement (D) Clear → **B**

**Q59.** 2's complement: (A) R1←R1' (B) R1←R1'+1 (C) R1←R1+1 (D) R1←R1-1 → **B**

**Q60.** Arithmetic shift right by 1 = (A) Multiply by 2 (B) Divide by 2 (C) Add 2 (D) No change → **B**

**Q61.** Logical shift left fills right with: (A) 1 (B) 0 (C) Sign bit (D) MSB → **B**

**Q62.** Arithmetic shift right preserves: (A) LSB (B) Sign bit (C) Nothing (D) Carry → **B**

**Q63.** Circular shift: (A) Loses bits (B) Bits wrap around (C) Fills 0 (D) Fills 1 → **B**

**Q64.** Logical shift left by 1 = (A) Divide by 2 (B) Multiply by 2 (C) Add 1 (D) Subtract 1 → **B**

**Q65.** M[AR]←R1: (A) Load (B) Store R1 to memory (C) Clear (D) Add → **B**

**Q66.** R1←M[AR]: (A) Store (B) Load from memory into R1 (C) Clear (D) Increment → **B**

**Q67.** Selective complement uses: (A) AND (B) OR (C) XOR (D) NOT → **C**

**Q68.** Masking uses: (A) OR (B) AND (C) XOR (D) ADD → **B**

**Q69.** Micro-op types: (A) Only arithmetic (B) Register transfer, arithmetic, logic, shift (C) Only logic (D) Only shift → **B**

**Q70.** Parallel micro-ops separated by: (A) Semicolon (B) Comma (C) Colon (D) Period → **B**

## SECTION D: INSTRUCTION CYCLE & CONTROL (Q71-100)

**Q71.** Instruction cycle: (A) Fetch only (B) Fetch, Decode, Execute (C) Execute only (D) Store only → **B**

**Q72.** First phase: (A) Decode (B) Execute (C) Fetch (D) Store → **C**

**Q73.** During fetch MAR gets: (A) Data (B) PC value (C) Result (D) Instruction → **B**

**Q74.** Decoding interprets: (A) Data (B) Opcode (C) Address (D) Result → **B**

**Q75.** Opcode specifies: (A) Data (B) Operation (C) Address (D) Result → **B**

**Q76.** 3-address: (A) OP A (B) OP A,B (C) OP A,B,C (D) OP → **C**

**Q77.** 0-address uses: (A) Registers (B) Stack (C) Memory (D) Cache → **B**

**Q78.** n-bit opcode allows: (A) n (B) 2n (C) 2ⁿ (D) n² operations → **C**

**Q79.** Signal interrupting CPU: (A) Clock (B) Interrupt (C) Reset (D) Data → **B**

**Q80.** ISR: (A) Instruction Service (B) Interrupt Service Routine (C) Internal (D) Input → **B**

**Q81.** NMI: (A) Non-Maskable Interrupt (B) New Memory (C) Network (D) None → **A**

**Q82.** Maskable interrupt can be: (A) Always served (B) Disabled (C) Never disabled (D) None → **B**

**Q83.** Fixed circuits control: (A) Microprogrammed (B) Hardwired (C) Both (D) Software → **B**

**Q84.** Control memory control: (A) Hardwired (B) Microprogrammed (C) Both (D) None → **B**

**Q85.** Faster control unit: (A) Microprogrammed (B) Hardwired (C) Same (D) Neither → **B**

**Q86.** More flexible: (A) Hardwired (B) Microprogrammed (C) Same (D) Neither → **B**

**Q87.** RISC uses: (A) Microprogrammed (B) Hardwired (C) Both (D) None → **B**

**Q88.** CISC uses: (A) Hardwired (B) Microprogrammed (C) Neither (D) Both → **B**

**Q89.** Microprogram stored in: (A) RAM (B) Control memory (C) Cache (D) Registers → **B**

**Q90.** CAR: (A) Control Address Register (B) Cache Address (C) Computer ALU (D) Control ALU → **A**

**Q91.** Horizontal microprogramming: (A) Short (B) Long, more parallelism (C) None (D) Encoded only → **B**

**Q92.** Vertical microprogramming: (A) Long (B) Short, encoded (C) No encoding (D) High parallelism → **B**

**Q93.** Vertical needs: (A) No decoder (B) Decoder (C) Large memory (D) Nothing → **B**

**Q94.** CPI: (A) Cycles Per Instruction (B) Cost (C) Code (D) Control Per Inst → **A**

**Q95.** Lower CPI means: (A) Worse (B) Better performance (C) No effect (D) Slower → **B**

**Q96.** MIPS: (A) Million Instructions Per Second (B) Memory IPS (C) Multiple (D) Micro → **A**

**Q97.** Machine cycle: (A) Complete instruction (B) One memory access (C) Multiple instructions (D) Program → **B**

**Q98.** Software interrupt by: (A) Device (B) Program (INT) (C) Clock (D) Power → **B**

**Q99.** Divide by zero causes: (A) Hardware interrupt (B) Internal interrupt/trap (C) Software (D) None → **B**

**Q100.** Nanoprogramming: (A) Single level (B) Two-level microprogramming (C) Hardware (D) None → **B**

## SECTION E: ADDRESSING & BUS (Q101-130)

**Q101.** Operand in instruction itself: (A) Direct (B) Immediate (C) Indirect (D) Register → **B**

**Q102.** Address in instruction: (A) Immediate (B) Direct (C) Indirect (D) Register → **B**

**Q103.** Address points to address: (A) Direct (B) Immediate (C) Indirect (D) Register → **C**

**Q104.** Operand in register: (A) Immediate (B) Direct (C) Register (D) Indirect → **C**

**Q105.** Register holds address: (A) Register (B) Register indirect (C) Direct (D) Immediate → **B**

**Q106.** Base + index: (A) Direct (B) Indexed (C) Immediate (D) Indirect → **B**

**Q107.** PC + offset: (A) Direct (B) Relative (C) Immediate (D) Indexed → **B**

**Q108.** Fastest mode (no memory): (A) Direct (B) Immediate (C) Indirect (D) Indexed → **B**

**Q109.** Slowest mode (2 accesses): (A) Direct (B) Immediate (C) Indirect (D) Register → **C**

**Q110.** Indexed useful for: (A) Constants (B) Arrays (C) Single values (D) Branches → **B**

**Q111.** Relative used in: (A) Arithmetic (B) Branch instructions (C) Load (D) Store → **B**

**Q112.** Implied example: (A) ADD 1000 (B) CLA (C) ADD #5 (D) ADD R1 → **B**

**Q113.** EA in direct mode: (A) M[address] (B) Address field (C) PC+offset (D) Register → **B**

**Q114.** EA in indirect mode: (A) Address field (B) M[address field] (C) Register (D) PC → **B**

**Q115.** Number of buses: (A) 1 (B) 2 (C) 3 (D) 4 → **C**

**Q116.** Data bus is: (A) Unidirectional (B) Bidirectional (C) No direction (D) Triple → **B**

**Q117.** Address bus is: (A) Bidirectional (B) Unidirectional (C) No direction (D) Quad → **B**

**Q118.** Carries memory addresses: (A) Data bus (B) Address bus (C) Control bus (D) Power → **B**

**Q119.** Carries control signals: (A) Data (B) Address (C) Control bus (D) None → **C**

**Q120.** 20 address lines address: (A) 64 KB (B) 1 MB (C) 16 MB (D) 4 GB → **B**

**Q121.** 32 address lines address: (A) 1 MB (B) 16 MB (C) 4 GB (D) 64 KB → **C**

**Q122.** 16 address lines address: (A) 64 KB (B) 1 MB (C) 16 MB (D) 1 KB → **A**

**Q123.** Data bus width determines: (A) Memory size (B) Data transfer size (C) Address range (D) Speed only → **B**

**Q124.** Address bus width determines: (A) Data size (B) Addressable memory (C) Speed (D) Nothing → **B**

**Q125.** Bus arbitration method: (A) Daisy chaining (B) Polling (C) Independent request (D) All → **D**

**Q126.** Modern fast bus: (A) ISA (B) PCIe (C) AGP only (D) None → **B**

**Q127.** Bus bandwidth = (A) Width × Frequency (B) Width + Frequency (C) Width / Frequency (D) Frequency only → **A**

**Q128.** Synchronous bus uses: (A) Handshaking (B) Common clock (C) No timing (D) Random → **B**

**Q129.** Internal bus is: (A) CPU to memory (B) Within CPU (C) To I/O (D) External → **B**

**Q130.** SATA bus used for: (A) Graphics (B) Storage devices (C) Network (D) Sound → **B**

## SECTION F: I/O & DMA (Q131-160)

**Q131.** Programmed I/O uses: (A) Interrupt (B) Polling (C) DMA (D) Channel → **B**

**Q132.** Slowest I/O technique: (A) Programmed (B) Interrupt-driven (C) DMA (D) Channel → **A**

**Q133.** Fastest I/O for bulk data: (A) Programmed (B) Interrupt (C) DMA (D) Polling → **C**

**Q134.** DMA: (A) Direct Memory Access (B) Data Memory Access (C) Dynamic (D) Direct Module → **A**

**Q135.** DMA transfers data: (A) Via CPU (B) Directly memory↔I/O without CPU (C) Via cache (D) Via registers → **B**

**Q136.** DMA managed by: (A) CPU (B) DMA controller (C) ALU (D) Cache → **B**

**Q137.** Burst mode: (A) One word (B) Whole block, CPU paused (C) When bus free (D) Never → **B**

**Q138.** Cycle stealing: (A) Whole block (B) One word at a time (C) When free (D) Never → **B**

**Q139.** Transparent mode: (A) CPU paused (B) When bus free, no slowdown (C) One word (D) Whole block → **B**

**Q140.** Fastest DMA mode: (A) Burst (B) Cycle stealing (C) Transparent (D) Same → **A**

**Q141.** DMA mode with no CPU slowdown: (A) Burst (B) Cycle stealing (C) Transparent (D) None → **C**

**Q142.** Bus Request signal from: (A) CPU (B) DMAC to CPU (C) Memory (D) Cache → **B**

**Q143.** Bus Grant from: (A) DMAC (B) CPU to DMAC (C) Memory (D) I/O → **B**

**Q144.** Interrupt-driven I/O: (A) CPU polls (B) Device interrupts CPU when ready (C) DMA (D) No CPU → **B**

**Q145.** Memory-mapped I/O: (A) Separate address space (B) Shared with memory (C) Special instructions (D) No address → **B**

**Q146.** Isolated I/O uses: (A) Memory instructions (B) Special IN/OUT instructions (C) DMA (D) Nothing → **B**

**Q147.** I/O processor also called: (A) ALU (B) Channel (C) Cache (D) Register → **B**

**Q148.** Buffering matches: (A) Colors (B) CPU-device speed difference (C) Addresses (D) Voltage → **B**

**Q149.** DMA frees: (A) Memory (B) CPU (C) Cache (D) Bus → **B**

**Q150.** DMA used for: (A) Single byte (B) Bulk data transfer (C) No transfer (D) Control → **B**

**Q151.** Polling means: (A) Voting (B) CPU continuously checks device status (C) DMA (D) Interrupt → **B**

**Q152.** DMA disadvantage: (A) Slow (B) Cache coherence issues (C) CPU busy (D) No transfer → **B**

**Q153.** Handshaking signals: (A) Ready, Acknowledge (B) Read only (C) Write only (D) None → **A**

**Q154.** I/O module function: (A) Buffering (B) Format conversion (C) Control (D) All → **D**

**Q155.** Most efficient CPU usage I/O: (A) Programmed (B) Interrupt (C) DMA (D) Polling → **C**

**Q156.** DMAC registers include: (A) Address, Count (B) Only data (C) Only address (D) None → **A**

**Q157.** During burst DMA, CPU: (A) Works (B) Completely paused (C) Slowed (D) Faster → **B**

**Q158.** DMA completion signaled by: (A) Reset (B) Interrupt (C) Clock (D) Nothing → **B**

**Q159.** Memory-mapped I/O memory available: (A) Full (B) Less (shared) (C) More (D) Unlimited → **B**

**Q160.** Cycle stealing CPU impact: (A) None (B) Slowed but runs (C) Paused (D) Faster → **B**

## SECTION G: MEMORY (Q161-185)

**Q161.** Fastest in hierarchy: (A) Cache (B) RAM (C) Registers (D) HDD → **C**

**Q162.** Slowest in hierarchy: (A) RAM (B) Cache (C) Tape (D) Registers → **C**

**Q163.** SRAM uses: (A) Capacitor (B) Flip-flop (C) Magnetic (D) Optical → **B**

**Q164.** DRAM uses: (A) Flip-flop (B) Capacitor (C) Magnetic (D) Optical → **B**

**Q165.** DRAM needs: (A) No refresh (B) Refresh (C) Light (D) Heat → **B**

**Q166.** Used in cache: (A) DRAM (B) SRAM (C) ROM (D) HDD → **B**

**Q167.** Used in main memory: (A) SRAM (B) DRAM (C) Registers (D) Cache → **B**

**Q168.** Faster: (A) SRAM (B) DRAM (C) Same (D) Neither → **A**

**Q169.** Non-volatile: (A) RAM (B) ROM (C) Cache (D) Registers → **B**

**Q170.** EPROM erased by: (A) Electrical (B) UV light (C) Heat (D) Time → **B**

**Q171.** EEPROM erased by: (A) Electrical (B) UV light (C) Heat (D) Time → **A**

**Q172.** 10 address lines, 8-bit data: (A) 1 KB (B) 1 MB (C) 8 KB (D) 80 bits → **A**

**Q173.** Content-addressable memory: (A) RAM (B) Associative memory/CAM (C) ROM (D) Cache → **B**

**Q174.** Temporal locality: (A) Nearby data (B) Recently accessed data accessed again (C) Random (D) None → **B**

**Q175.** Spatial locality: (A) Recent data (B) Nearby data accessed soon (C) Random (D) None → **B**

**Q176.** Virtual memory uses: (A) Cache (B) Disk as RAM extension (C) Registers (D) ROM → **B**

**Q177.** Paging uses: (A) Variable blocks (B) Fixed-size pages (C) No blocks (D) Segments → **B**

**Q178.** Segmentation uses: (A) Fixed size (B) Variable-size segments (C) Pages (D) None → **B**

**Q179.** TLB: (A) Cache for page table (B) Main memory (C) Register (D) ROM → **A**

**Q180.** Page fault: (A) Hardware error (B) Required page not in RAM (C) CPU error (D) Disk failure → **B**

**Q181.** Memory interleaving: (A) Single module (B) Multiple modules accessed simultaneously (C) No access (D) Slow → **B**

**Q182.** Primary memory: (A) HDD (B) RAM (C) USB (D) DVD → **B**

**Q183.** Secondary memory: (A) RAM (B) Cache (C) HDD/SSD (D) Register → **C**

**Q184.** Random access memory: (A) Tape (B) RAM (any location same time) (C) HDD only (D) None → **B**

**Q185.** Sequential access: (A) RAM (B) Tape (C) Registers (D) Cache → **B**

## SECTION H: CACHE & COHERENCE (Q186-200)

**Q186.** Cache is between: (A) CPU and RAM (B) RAM and HDD (C) HDD and tape (D) None → **A**

**Q187.** Cache exploits: (A) Speed (B) Locality of reference (C) Size (D) Cost → **B**

**Q188.** Fastest cache level: (A) L1 (B) L2 (C) L3 (D) Same → **A**

**Q189.** Cache hit: (A) Data not found (B) Data found in cache (C) Error (D) Miss → **B**

**Q190.** Direct mapping: (A) Block to any line (B) Block to exactly one line (C) Block to one set (D) None → **B**

**Q191.** Fully associative: (A) Block to one line (B) Block to any line (C) Block to set (D) None → **B**

**Q192.** Set-associative: (A) One line (B) Any line (C) One set, any line in set (D) None → **C**

**Q193.** Lowest conflict misses: (A) Direct (B) Set-associative (C) Fully associative (D) Same → **C**

**Q194.** Most common replacement policy: (A) FIFO (B) LRU (C) LFU (D) Random → **B**

**Q195.** Write-through writes to: (A) Cache only (B) Cache and memory (C) Memory only (D) Registers → **B**

**Q196.** Write-back writes to: (A) Cache and memory (B) Cache only (C) Memory only (D) Disk → **B**

**Q197.** Dirty bit used in: (A) Write-through (B) Write-back (C) Both (D) Neither → **B**

**Q198.** Cache coherence problem in: (A) Single processor (B) Multiprocessor systems (C) No system (D) Cache only → **B**

**Q199.** MESI states: (A) Modified, Exclusive, Shared, Invalid (B) Memory states (C) 3 states (D) 2 states → **A**

**Q200.** Snooping protocol: (A) Central directory (B) Caches monitor bus (C) No monitoring (D) Software → **B**

---

# 1️⃣5️⃣ FINAL CHEAT SHEET ⭐

## 🔥 VON NEUMANN
5 components: ALU, Control Unit, Memory, Input, Output. Stored program (data + instructions in same memory). Bottleneck = shared bus.

## 🔥 ARCHITECTURE vs ORGANIZATION
Architecture = WHAT (logical, visible). Organization = HOW (physical, hidden).

## 🔥 CISC vs RISC
CISC: many complex, variable length, microprogrammed (x86). RISC: few simple, fixed length, hardwired, many registers (ARM).

## 🔥 REGISTERS
- PC → next instruction address
- IR → current instruction
- MAR → memory address (→ address bus)
- MBR/MDR → data (→ data bus)
- AC → ALU results
- SP → stack top
- PSW → flags

## 🔥 MICRO-OPS
AND = mask/clear, OR = set, XOR = toggle. ASR ÷2, ASL ×2. Rotate = wrap. 2's comp = R1'+1.

## 🔥 INSTRUCTION CYCLE
Fetch → Decode → Execute. Fetch: MAR←PC, MBR←M[MAR] & PC←PC+1, IR←MBR.

## 🔥 CONTROL UNIT
Hardwired = fast, fixed, RISC. Microprogrammed = flexible, slow, CISC (control memory).
Horizontal = long, parallel. Vertical = short, encoded, needs decoder.

## 🔥 ADDRESSING MODES
Immediate(0 mem), Direct(1), Indirect(2-slowest), Register(0), Register Indirect(1), Indexed(arrays), Relative(branches, PC+offset), Implied(CLA).

## 🔥 BUSES
Data (bidirectional), Address (unidirectional, 2^n addressable), Control (bidirectional).
20 lines=1MB, 32 lines=4GB.

## 🔥 I/O TECHNIQUES
Programmed (polling, slowest) < Interrupt-driven < DMA (fastest).
Memory-mapped (shared) vs Isolated (IN/OUT instructions).

## 🔥 DMA MODES
Burst (whole block, CPU paused, fastest), Cycle stealing (one word, CPU slowed), Transparent (when bus free, no slowdown).

## 🔥 MEMORY HIERARCHY
Registers → Cache(L1/L2/L3) → RAM → SSD → HDD → Tape.
SRAM (flip-flop, cache) vs DRAM (capacitor, refresh, main memory).
Locality: temporal (time) + spatial (nearby).

## 🔥 CACHE MAPPING
Direct (1 line, high conflict), Fully Associative (any line, CAM, expensive), Set-Associative (compromise, common).
Replacement: LRU (common), FIFO, LFU.
Write: Write-through (cache+memory) vs Write-back (cache only, dirty bit).

## 🔥 CACHE COHERENCE
Problem: stale copies in multiprocessor. Protocols: Snooping (write-invalidate/update) + Directory-based.
**MESI**: Modified, Exclusive, Shared, Invalid.

## 🔥 PIPELINING
5 stages: IF/ID/EX/MEM/WB. Hazards: Structural, Data (RAW/WAR/WAW), Control.
**Flynn's**: SISD, SIMD (GPU), MISD, MIMD (multicore).

## 🔥 EXAM STRATEGY
Top topics: Von Neumann, Registers, Addressing modes, Bus types, DMA modes, Cache mapping, Cache coherence (MESI), Control unit (hardwired vs microprogrammed), Instruction cycle, Flynn's classification.

---

# 🎯 FINAL HONEST WORD

**Coverage:** 175 concepts + 200 MCQs across 8 sections covering Von Neumann architecture, registers, micro-operations, control logic, addressing modes, bus organization, I/O, DMA, memory organization, and cache coherence.

**With this sheet + practice = 90-95% accuracy realistic.** No 100% guarantee on unknown paper (same honest truth as all subjects), but this is comprehensive coverage of the topic.

**Practice the MCQs, memorize the cheat sheet. You've got this, bro!** 🎯🚀

---

## 🎯 Your Complete Arsenal

| Subject | Sheets | MCQs | Marks |
|---------|--------|------|-------|
| **Computer Networks** | 1 | 250 | 25-30 |
| **DSA** | 6 | 800+ | 15-18 |
| **OOP** | 3 | 300+ | 10-15 |
| **Digital Logic** | 1 | 200 | 8-12 |
| **Fundamentals** | 1 | 200 | 8-15 |
| **COA** | 1 (NEW) | 200 | 8-12 |

**Total: 1,950+ practice MCQs!**

**Remaining: OS (15-20 marks), DBMS (12-15 marks), MS Office (8-10 easy marks)**

**What's next, bro — OS, DBMS, or MS Office?** 💪
