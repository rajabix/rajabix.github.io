---
layout: post
comments: true
title: MIT 6.004 Computation Structures - Fall 2018
tags: [computer-science, digital-systems, hardware, processors]
color: black
author: Ryan
feature-img: "assets/img/pexels/mit-6-004-1920x1280.webp"
thumbnail: "assets/thumbnails/pexels/mit-6-004-960x640.webp"
categories: [cscourses]
excerpt_separator: <!--more-->
videos:
  - url: "https://www.youtube.com/watch?v=7P-LGEJS3A8"
    title: "MIT 6.004 L01 - The Digital Abstraction"
  - url: "https://www.youtube.com/watch?v=hJa6mk8apLo"
    title: "MIT 6.004 L02 - Combinational Devices and Boolean Algebra"
  - url: "https://www.youtube.com/watch?v=2gv39yQqK9g"
    title: "MIT 6.004 L03 - Describing Combinational Circuits in BSV"
  - url: "https://www.youtube.com/watch?v=f8xfVVVWXNU"
    title: "MIT 6.004 L04 - Binary Arithmetic"
  - url: "https://www.youtube.com/watch?v=HyXro5fH9g0"
    title: "MIT 6.004 L05 - Complex Combinational Circuits in Bluespec"
  - url: "https://www.youtube.com/watch?v=hf0g3Ccfer8"
    title: "MIT 6.004 L06 - Sequential Circuits"
  - url: "https://www.youtube.com/watch?v=IR92kSm2uEc"
    title: "MIT 6.004 L07 - Sequentail Circuits in BSV"
  - url: "https://www.youtube.com/watch?v=accXeqAQOg4"
    title: "MIT 6.004 L08 - Hardware Synthesis from Bluespec"
  - url: "https://www.youtube.com/watch?v=Q3B4uZ74p8Y"
    title: "MIT 6.004 L09 - Programmable Machines"
  - url: "https://www.youtube.com/watch?v=8Vh-pZDIQ3c"
    title: "MIT 6.004 L10 - Procedures and Stacks"
  - url: "https://www.youtube.com/watch?v=zNol8duWrro"
    title: "MIT 6.004 L11 - Single Cycle Processors"
  - url: "https://www.youtube.com/watch?v=h2iScfibxfA"
    title: "MIT 6.004 L12 - Multi-Cycle Processors"
  - url: "https://www.youtube.com/watch?v=hg0dTS10uSk"
    title: "MIT 6.004 L13 - Caches"
  - url: "https://www.youtube.com/watch?v=-XqdkA931ag"
    title: "MIT 6.004 L14 - Cache Implementation"
  - url: "https://www.youtube.com/watch?v=5NQkhqZe8_8"
    title: "MIT 6.004 L15 - Introduction to Pipelining"
  - url: "https://www.youtube.com/watch?v=TMpjvAvQCWA"
    title: "MIT 6.004 L16 - Processor Pipelining"
  - url: "https://www.youtube.com/watch?v=Pr3-iFE-nCQ"
    title: "MIT 6.004 L17 - Implementing Pipelining"
  - url: "https://www.youtube.com/watch?v=WdbCaCoOgVY"
    title: "MIT 6.004 L18 - Implementing Pipelined Processors"
  - url: "https://www.youtube.com/watch?v=Dj2hN_pFA8w"
    title: "MIT 6.004 L19 - Operating Systems"
  - url: "https://www.youtube.com/watch?v=W7Scg6LfZhY"
    title: "MIT 6.004 L20 - Virtual Memory"
  - url: "https://www.youtube.com/watch?v=ReRj0Ww0TU4"
    title: "MIT 6.004 L21 - Operating Systems - I/O and System Calls"
  - url: "https://www.youtube.com/watch?v=-4Fg9vMcKJo"
    title: "MIT 6.004 L22 - Complex Pipelines and Branch Prediction"
  - url: "https://www.youtube.com/watch?v=dhJnFvCWw-E"
    title: "MIT 6.004 L23 - Bypassing and EHRs"
  - url: "https://www.youtube.com/watch?v=JzzE7W3ZPXw"
    title: "MIT 6.004 L24 - Synchronization"
  - url: "https://www.youtube.com/watch?v=83jOKVb_HTM"
    title: "MIT 6.004 L25 - Cache Coherence"
  - url: "https://www.youtube.com/watch?v=kxJkWWJ1bbU"
    title: "MIT 6.004 L26 - Early Stored Program Computers and Evolution of Instruction Sets"

---

MIT 6.004 Computation Structures explores the engineering of digital systems, covering the hardware abstraction layers from boolean algebra and combinational circuits to pipelined RISC processors, memory caches, virtual memory, and operating systems fundamentals. Students learn hardware design using Bluespec SystemVerilog (BSV) and examine how processor architecture interacts with software and operating systems.

<!--more-->

A central part of the course focuses on RISC-V architecture. You will see how instructions, calling conventions, single-cycle and multi-cycle datapaths, pipelining, hazards, and bypassing come together on a RISC-V processor so software and hardware work cleanly together.

---

**📋 Quick Course Facts**

| Feature | Detail |
| --- | --- |
| **Institution** | MIT |
| **Course Code** | 6.004 Fall 2018 |
| **Instructors** | Arvind Mithal, Daniel Sanchez, Silvina Hanono Wachman |
| **Primary Language** | Bluespec SystemVerilog (BSV), Assembly |
| **Prerequisites** | Introductory Programming and Basic Electrical Engineering |

---
{% include video-series.html %}
---

**Table of Contents**
* TOC
{:toc}

---

### Lecture 1 - The Digital Abstraction

* **Digital Abstraction:** Digital systems represent information using discrete voltage levels rather than continuous signals. The lecture traces computing from ENIAC (1943, 30 tons, 1000 ops/sec) to modern laptops, highlighting Moore Law and the dramatic improvement in performance-per-watt over 75 years.
* **Binary Representation:** Information is encoded in bits using positional notation with powers of 2. An N-bit string can represent $$2^N$$ distinct values. This foundational abstraction enables all digital computation.

---

---

### Lecture 2 - Combinational Devices and Boolean Algebra

* **Combinational Logic Foundations:** Combinational circuits produce outputs solely determined by current inputs, with no memory or state. The lecture introduces Boolean algebra as the mathematical framework for describing and simplifying digital logic.
* **Basic Gates and Truth Tables:** AND, OR, NOT, NAND, NOR, XOR gates implement Boolean functions. Truth tables enumerate all input combinations and corresponding outputs, serving as the canonical specification for any combinational function.
* **Synthesis and Simplification:** Boolean expressions can be minimized using algebraic identities (De Morgan laws, distributive, associative). Sum-of-products and product-of-sums forms provide systematic paths from truth tables to gate-level implementations.

---

---

### Lecture 3 - Describing Combinational Circuits in BSV

* **Bluespec SystemVerilog Basics:** BSV is a high-level hardware description language that emphasizes rules, interfaces, and strong typing. It allows designers to express combinational logic behaviorally while the compiler generates efficient hardware.
* **Types and Expressions:** BSV provides rich types ( Bit#(n) , Int#(n) , UInt#(n) , Bool) and operators for bit manipulation, arithmetic, and comparison. Type safety catches width mismatches at compile time.
* **Combinational Modules in BSV:** Functions and combinational modules encapsulate logic with clear interfaces. The lecture shows how to translate Boolean expressions and truth tables into BSV code, building toward reusable hardware components.

---

---

### Lecture 4 - Binary Arithmetic

* **Two Complement:** Negative numbers are encoded using two complement representation, which makes addition and subtraction work naturally without special cases. The MSB serves as the sign bit, and negation is achieved by bitwise inversion plus one.
* **Binary Multiplication:** Multiplication extends the grade-school algorithm to binary: partial products are generated and summed. The lecture covers both unsigned and signed multiplication using two complement.
* **Adder Design Strategies:** Adders are fundamental building blocks. The lecture introduces ripple-carry adders (simple but slow, $$O(n)$$ delay) and previews carry-lookahead and other advanced designs that reduce delay to $$O(log n)$$ for high-performance arithmetic.

---

---

### Lecture 5 - Complex Combinational Circuits in Bluespec

* **ALU Design:** The Arithmetic Logic Unit combines arithmetic (add, subtract, multiply) and logical (AND, OR, XOR, shifts) operations. A 32-bit ALU is the target of Lab 2, integrating multiple function units with a multiplexer selecting the output based on the opcode.
* **BSV Module Composition:** Complex circuits are built by composing smaller modules (adders, shifters, logic units) using BSV interface-based design. Rules and methods define behavior; interfaces enforce structural hierarchy.
* **Combinational Logic Completion:** This lecture concludes the combinational logic portion of the course. Sequential circuits (state-holding elements) begin next, requiring solid understanding of combinational foundations.

---

---

### Lecture 6 - Sequential Circuits

* **Combinational Logic Recap:** This lecture serves as the bridge between combinational and sequential logic — it reviews complex combinational circuits before switching to sequential circuits, emphasizing that sequential circuits cannot be understood without first mastering combinational logic foundations.
* **Parametrized W-Bit Adders:** The lecture generalizes the two-bit ripple-carry adder to W-bit adders using parameterization. Instead of hardcoding bit widths, Bluespec allows expressing parametric circuits where bit width is a type parameter, enabling reusable hardware components.
* **ALU Design for Lab 2:** Students design a 32-bit ALU — a realistic component present in virtually every computer. The ALU combines arithmetic (addition/subtraction) and logic operations, and mastering this lecture is essential for completing Lab 2 successfully.

---

---

### Lecture 7 - Sequential Circuits in BSV

* **State Elements:** Sequential circuits introduce memory via flip-flops and registers. Unlike combinational circuits, outputs depend on both current inputs and past state. The clock signal synchronizes state updates.
* **State Machines:** Finite State Machines (FSMs) model sequential behavior with states, transitions, and outputs. The lecture covers Mealy and Moore machines, state encoding, and next-state logic derivation.
* **Common Sequential Building Blocks:** Counters, shift registers, and FIFOs are introduced as reusable sequential components. Decoders (one-hot encoding) are shown as combinational helpers for memory address selection.

---

---

### Lecture 8 - Hardware Synthesis from Bluespec

* **BSV Sequential Syntax:** BSV expresses sequential logic through rules that fire on clock edges. Registers (Reg#(T)) hold state; rules describe atomic state transitions. Multiple rules can fire concurrently if they do not conflict.
* **Module Interfaces with State:** Sequential modules expose methods for inputs/outputs. The mkModule pattern instantiates state elements and rules, returning an interface. This encapsulates state while providing clean external APIs.
* **Structural vs Behavioral View:** The lecture contrasts the textbook structural view (state diagrams, truth tables) with BSV higher-level behavioral style where designers specify what happens, and the compiler handles scheduling and hardware generation.

---

---

### Lecture 9 - Programmable Machines

* **BSV to Hardware Mapping:** The lecture demystifies how BSV constructs translate to physical hardware: interfaces become wire bundles, methods become combinational logic with ready/valid handshaking, and rules become clocked state updates with conflict resolution.
* **Scheduling and Conflict Resolution:** When multiple rules write to the same register, BSV scheduler ensures atomicity by serializing or composing them. Understanding this is key for predicting cycle-accurate behavior and area/timing.
* **GCD Example Walkthrough:** A Greatest Common Divisor module illustrates the full flow: interface definition, rule-based Euclidean algorithm, synthesis to datapath (subtractor, comparator, registers) and control logic.

---

---

### Lecture 10 - Procedures and Stacks

* **Programmability Concept:** A programmable machine separates hardware (fixed datapath) from software (instruction sequence). This enables one piece of hardware to execute many different algorithms by changing the stored program.
* **Instruction Set Architecture:** The ISA defines the programmer-visible interface: registers, instruction formats, addressing modes, and operations. It abstracts hardware implementation details while exposing enough control for efficient programming.
* **Von Neumann Model:** The stored-program architecture keeps instructions and data in the same memory. A program counter sequences execution, fetch-decode-execute cycles process instructions, and branches alter control flow.

---

---

### Lecture 11 - Single Cycle Processors

* **Procedure Call Mechanism:** Procedures (functions) require transferring control, passing arguments, returning values, and resuming execution. The calling convention defines register usage (caller-saved vs callee-saved) and stack responsibilities.
* **Stack Organization:** The runtime stack grows downward in memory. Each procedure call creates a stack frame (activation record) holding return address, saved registers, local variables, and arguments. The stack pointer (SP) tracks the current frame.
* **RISC-V Calling Convention:** RISC-V uses registers a0-a7 for arguments/return values, ra for return address, sp for stack pointer. Nested calls require saving ra and callee-saved registers (s0-s11) on the stack to preserve state across calls.

---

---

### Lecture 12 - Multi-Cycle Processors

* **Single-Cycle Datapath:** A single-cycle RISC-V processor executes every instruction in one clock period. The datapath connects PC, instruction memory, register file, ALU, data memory, and write-back logic in one combinational flow.
* **Control Unit Design:** The control unit decodes instruction opcode/funct fields to generate signals: ALU control, register write enable, memory read/write, branch/jump control, and mux selects. Each instruction type (R, I, S, B, U, J) produces a specific control pattern.
* **Clock Period Limitation:** The clock period must accommodate the slowest instruction path (typically load: instruction fetch + register read + ALU + data memory + register write). This makes single-cycle simple but inefficient for high clock rates.

---

---

### Lecture 13 - Caches

* **RISC-V Single-Cycle Design:** A complete RISC-V processor is built where every instruction executes in one clock cycle. The datapath includes PC, instruction memory, register file, ALU, data memory, and control logic.
* **Magic Memory Assumption:** This idealized design assumes instruction and data memory respond in a single cycle (magic memory). Real memory has latency, necessitating multi-cycle and pipelined designs covered in subsequent lectures.
* **Control Signal Generation:** The decoder translates instruction fields into control signals for ALU operation, register write enable, memory access, and PC update. This establishes the foundation for the processor control unit.

---

---

### Lecture 14 - Cache Implementation

* **Realistic Memory Interface:** The single-cycle processor is extended to handle real memory with latency. Instructions now take multiple cycles: fetch, decode, execute, memory access, writeback. A state machine sequences these steps.
* **Microprogrammed Control:** Control logic is implemented as a microcoded sequencer or explicit state machine generating cycle-specific control signals. This reduces hardware complexity compared to single-cycle long combinational paths.
* **Lab 5 Integration:** By Lab 5, students run their Lab 4 RISC-V assembly programs on this processor, providing end-to-end validation of the hardware-software stack.

---

---

### Lecture 15 - Introduction to Pipelining

* **Memory Hierarchy Motivation:** Caches bridge the speed gap between fast processors and slow DRAM main memory. The goal is to provide the illusion of large, fast memory by exploiting temporal and spatial locality.
* **Direct-Mapped Cache Organization:** A 32-bit address splits into tag, index, and offset fields. For a $$2^k$$-line cache, k index bits select the cache line; offset bits select bytes within a block; tag bits verify the correct line is present.
* **Cache Operation:** On a memory access, the index selects a line, the tag is compared for a hit/miss. Hits return data immediately; misses fetch a block from DRAM, potentially evicting an existing line.

---

---

### Lecture 16 - Processor Pipelining

* **Pipeline Hazards Overview:** Pipelined processors face structural, data, and control hazards that prevent ideal one-instruction-per-cycle throughput. The lecture categorizes hazards and explains why naive pipelining breaks program semantics.
* **Data Hazards and Dependencies:** Read-after-write (RAW) dependencies occur when an instruction needs a result not yet written back. Solutions include stalling (bubbles), forwarding/bypassing paths, and compiler scheduling to separate dependent instructions.
* **Control Hazards:** Branches and jumps disrupt fetch because the next PC is unknown until execution resolves. Techniques include pipeline flushes, branch delay slots, static prediction, and early branch resolution to reduce penalty cycles.

---

---

### Lecture 17 - Implementing Pipelining

* **Pipeline Performance Model:** $$Performance = 1 / (Instructions * CPI * Cycle Time)$$. Pipelining reduces cycle time by splitting work into stages, enabling higher clock frequencies (3-4 GHz in modern CPUs).
* **Five-Stage RISC Pipeline:** Classic IF/ID/EX/MEM/WB pipeline overlaps instruction execution. Data hazards (RAW, WAR, WAW) and control hazards (branches) arise when instructions depend on earlier results.
* **Hazard Mitigation Strategies:** Forwarding (bypassing) resolves RAW hazards by routing results directly from EX/MEM/WB stages to ID/EX. Stalls and flushes handle unresolvable hazards. Branch prediction reduces control hazard penalties.

---

---

### Lecture 18 - Implementing Pipelined Processors

* **Implementing Pipeline in BSV:** Synchronous pipelines in BSV use FIFOs between stages. Each stage dequeues from input FIFO, computes, enqueues to output FIFO. Concurrency is natural: multiple stages process different instructions simultaneously.
* **Handling Stalls and Bubbles:** Empty input FIFOs cause stalls. The lecture shows how to express backpressure and bubble insertion using BSV rule semantics, ensuring correct behavior when stages are not ready.
* **Concurrency Semantics:** BSV rule-based execution model naturally captures pipeline parallelism. Rules fire atomically when their predicates are true, enabling correct-by-construction pipeline implementations.

---

---

### Lecture 19 - Operating Systems

* **OS Role and Abstractions:** The operating system manages hardware resources and provides clean abstractions (processes, virtual memory, files) to programs. It enforces isolation so buggy or malicious programs cannot corrupt others or the kernel.
* **Processes and Context Switching:** A process is a running program with its own PC, registers, and address space. The OS performs context switches via timer interrupts, saving/restoring state so multiple processes share one CPU transparently.
* **Exceptions and Privilege Levels:** Hardware exceptions (interrupts, traps, faults) transfer control to the OS kernel. Privilege modes (user vs supervisor) restrict sensitive instructions and memory access, enabling protected kernel-mediated services.

---

---

### Lecture 20 - Virtual Memory

* **Full Pipeline Implementation:** The complete 5-stage pipelined RISC-V processor is constructed in BSV, integrating hazard detection, forwarding logic, branch prediction, and exception handling.
* **Control and Data Hazard Logic:** Detailed forwarding paths from EX/MEM/WB to ID/EX are implemented. Branch misprediction triggers pipeline flush. Load-use hazards require stall insertion.
* **BSV Rule Composition for Complex Pipelines:** Multiple rules coordinate pipeline stages, hazard unit, and branch predictor. The lecture demonstrates how BSV scheduling guarantees correctness despite complex concurrent rule interactions.

---

---

### Lecture 21 - Operating Systems, I/O and System Calls

* **OS as Hardware-Software Mediator:** Operating systems provide three key abstractions: protection (private address spaces via user/supervisor modes), resource virtualization (files, sockets vs. raw devices), and resource management (CPU scheduling, memory allocation).
* **Privilege Modes:** User mode restricts direct hardware access. Supervisor mode (kernel) has privileged instructions and state. System calls trap from user to kernel, enabling controlled hardware access.
* **Process Abstraction:** A process is a program in execution with its own virtual address space, register state, and resources. The OS multiplexes multiple processes on shared hardware via context switching.

---

---

### Lecture 22 - Complex Pipelines and Branch Prediction

* **Virtual Address Spaces:** Each process gets a private virtual address space mapped to physical memory via page tables. This provides isolation, enables larger-than-physical-memory programs, and simplifies memory management.
* **Page Table Structure:** Multi-level page tables translate virtual to physical addresses. The lecture covers page table walks, Translation Lookaside Buffers (TLBs) for caching translations, and page fault handling.
* **Memory Protection and Sharing:** Page table entries contain permission bits (read/write/execute, user/supervisor) enabling fine-grained protection. Shared memory is implemented by mapping same physical pages into multiple processes page tables.

---

---

### Lecture 23 - Bypassing and EHRs

* **I/O Device Abstraction:** The OS presents uniform interfaces (files, sockets) for diverse hardware (disks, network cards). Device drivers translate OS requests into device-specific commands via memory-mapped I/O or port I/O.
* **Interrupt-Driven I/O:** Devices signal completion via interrupts. The OS interrupt handler runs in kernel mode, processes the event, and wakes waiting processes. This avoids busy-waiting and enables efficient concurrency.
* **System Call Mechanism:** User programs invoke OS services via system calls (trap instructions). The kernel validates arguments, performs the operation, and returns results. This controlled transfer is the primary user-kernel boundary.

---

---

### Lecture 24 - Synchronization

* **Advanced Pipeline Techniques:** Modern processors use deeper pipelines (10-30 stages), superscalar issue (multiple instructions/cycle), and out-of-order execution to improve ILP. The Iron Law: $$Performance = 1/(Instructions * CPI * Cycle Time)$$.
* **Branch Prediction:** Branches disrupt pipeline flow. Static prediction (backward taken, forward not taken) is simple. Dynamic predictors use Branch History Tables (BHT), Pattern History Tables (PHT), and correlating predictors to achieve over 90% accuracy.
* **Speculative Execution:** Instructions after predicted branches are fetched and executed speculatively. On misprediction, the pipeline is flushed and correct-path instructions are fetched. This trades wasted work for reduced branch penalty.

---

---

### Lecture 25 - Cache Coherence

* **Bypassing in Pipelines:** Bypassing (forwarding) routes results from later pipeline stages back to earlier ones to resolve RAW hazards without stalling. The lecture details bypass networks for multi-stage pipelines and their hardware cost.
* **Ephemeral History Registers (EHRs):** EHRs are a BSV construct for managing concurrent read/write access to registers within a single cycle. They provide ordered ports (read-before-write, write-before-read) that enable correct pipeline stage communication.
* **Pipeline Correctness with EHRs:** Using EHRs, designers can express forwarding and state updates cleanly in BSV rules. The compiler schedules rules to respect EHR port ordering, producing correct hardware that matches the intended pipeline behavior.

---

---

### Lecture 26 - Early Stored Program Computers and Evolution of Instruction Sets

* **Early Stored-Program Machines:** The lecture traces early computers (EDSAC, EDVAC, Manchester Mark 1) that realized the stored-program concept, storing instructions in memory alongside data and enabling flexible software-driven computation.
* **ISA Evolution:** Instruction sets evolved from accumulator-based designs to register machines, adding addressing modes, indexing, and richer data types. CISC architectures packed complexity into instructions; RISC later simplified for pipeline efficiency.
* **Lessons for Modern Design:** Historical tradeoffs (code density vs decode simplicity, hardware vs software complexity) shaped modern ISAs. Understanding this evolution clarifies why RISC-V and contemporary processors make their specific architectural choices.

---
