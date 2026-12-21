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
    title: "Digital Abstraction, Noise Margins, and Course Structure"
  - url: "https://www.youtube.com/watch?v=hJa6mk8apLo"
    title: "Combinational Devices and Boolean Algebra"
  - url: "https://www.youtube.com/watch?v=2gv39yQqK9g"
    title: "BSV and Combinational Circuit Design"
  - url: "https://www.youtube.com/watch?v=f8xfVVVWXNU"
    title: "Binary Arithmetic, Two's Complement, and Fast Adders"
  - url: "https://www.youtube.com/watch?v=HyXro5fH9g0"
    title: "BlueSpec Combinational Circuits: Static Elaboration and Types"
  - url: "https://www.youtube.com/watch?v=hf0g3Ccfer8"
    title: "Sequential Circuits"
  - url: "https://www.youtube.com/watch?v=IR92kSm2uEc"
    title: "Sequential Machines as Modules with Interfaces"
  - url: "https://www.youtube.com/watch?v=accXeqAQOg4"
    title: "BlueSpec to Hardware Connection"
  - url: "https://www.youtube.com/watch?v=Q3B4uZ74p8Y"
    title: "Programmable Machines: von Neumann Model and RISC-V RV32I"
  - url: "https://www.youtube.com/watch?v=8Vh-pZDIQ3c"
    title: "Procedures and Stacks: Compiling C to RISC-V"
  - url: "https://www.youtube.com/watch?v=zNol8duWrro"
    title: "Implementing RISC-V Interpreter in Hardware"
  - url: "https://www.youtube.com/watch?v=h2iScfibxfA"
    title: "Multi-cycle five processor: realistic memory and structural hazards"
  - url: "https://www.youtube.com/watch?v=hg0dTS10uSk"
    title: "Memory Hierarchy and Caches"
  - url: "https://www.youtube.com/watch?v=-XqdkA931ag"
    title: "Cache Design and Implementation"
  - url: "https://www.youtube.com/watch?v=5NQkhqZe8_8"
    title: "Pipelining, Performance Metrics, and Pipelined Processors"
  - url: "https://www.youtube.com/watch?v=TMpjvAvQCWA"
    title: "Pipeline hazards and resolution strategies"
  - url: "https://www.youtube.com/watch?v=Pr3-iFE-nCQ"
    title: "Pipeline Systems and Concurrency in BlueSpec"
  - url: "https://www.youtube.com/watch?v=WdbCaCoOgVY"
    title: "Pipelining: Control Hazards, Data Hazards, Epochs, Scoreboard"
  - url: "https://www.youtube.com/watch?v=Dj2hN_pFA8w"
    title: "OS intro: interfaces, virtual machines, exceptions"
  - url: "https://www.youtube.com/watch?v=W7Scg6LfZhY"
    title: "Virtual Memory, Segmentation, Paging, and Demand Paging"
  - url: "https://www.youtube.com/watch?v=ReRj0Ww0TU4"
    title: "Virtual Memory, I/O, and System Calls"
  - url: "https://www.youtube.com/watch?v=-4Fg9vMcKJo"
    title: "Modern Processor Performance and Branch Prediction"
  - url: "https://www.youtube.com/watch?v=dhJnFvCWw-E"
    title: "Bypassing and EHRs in Bluespec"
  - url: "https://www.youtube.com/watch?v=JzzE7W3ZPXw"
    title: "Synchronization Among Multiple Processes"
  - url: "https://www.youtube.com/watch?v=83jOKVb_HTM"
    title: "Cache Coherence"
  - url: "https://www.youtube.com/watch?v=kxJkWWJ1bbU"
    title: "History of Early Computing: Stored-Program Machines, Instruction Sets, and IBM 360"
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
### Lecture 1: Digital Abstraction, Noise Margins, and Course…

* **Digital refines analog: discrete symbols tolerate noise:** Analog = continuous signals (voltage, current, temp). Digital = discrete symbols (bits 0/1) encoded as ranges of physical quantity. Key difference: digital systems tolerate noise, so composable into large, fast, reliable systems. Analog noise accumulates across stages; digital cancels noise at each stage.
* **Four thresholds encoding: VOL < VIL < VIH < VOH:** Single threshold fails: values near threshold flip with tiny noise. Two thresholds (VL/VH) add undefined zone. Two more for separate input/output specs: outputs guaranteed < VOL (0) or > VOH (1); inputs accept < VIL as 0, > VIH as 1. Undefined band = invalid input. Noise margin = how far output perturbation tolerated before invalid at input. Noise margins must be positive -> requires gain (VIH - VIL narrower than VOH - VOL).
* **Digital devices restorative; need active components:** Devices accept marginal inputs, emit clean outputs in narrow ranges. Restoring noise requires active components (amplifiers/transistors) injecting power from supply. Resistors, capacitors, inductors cannot cancel noise. This enables big digital systems, from artisanal to robust engineering.
* **Voltage transfer characteristic (VTC) shows input/output behavior:** Sweep input voltage, wait for transients to settle, measure stable output. For valid device: any valid digital input (below VIL or above VIH) must produce valid output (< VOL or > VOH). Shaded forbidden zones: no output in middle band for valid inputs. Middle region behavior undefined/allowed anything; slope there = gain.
* **Course path: three modules + abstractions:** Bottom-up bridge from logic gates to software. Module 1: digital hardware — combinational circuits (no memory, output = function of current inputs: buffer, inverter, AND), then sequential circuits (state/memory). Module 2: computer architecture — assembly, compile high-level to assembly, build general-purpose processor, memory hierarchy, pipelining. Module 3: computer systems — safely share hardware/memory/IO among apps. Uses BlueSpec HDL (strict type system, concurrency model) compiled to simulated design with area/delay/power spot. Abstractions = stable interfaces hiding implementation, outlive implementations (ENIAC vs laptop both use logic gates; IBM 360 ISA still used). Trade-off: bugs from leaks, inefficiencies from evolving tech (x86 carries 1970s baggage).

---

### Lecture 2: Combinational Devices and Boolean Algebra

* **Combinational device and static discipline:** Device has one or more digital inputs, one or more outputs, functional specification, and propagation delay upper bound. Must satisfy static discipline.
* **Composition rules for combinational circuits:** Each sub-element must be digital device, each input driven by exactly one source, and no cycles. Propagation delay is longest path sum through composed modules.
* **Functional specification via truth tables and Boolean expressions:** Truth tables enumerate all input combinations. Boolean expressions use AND, OR, NOT. Normal form is unique sum of products: product term per output-1 row, then OR terms.
* **Boolean algebra and simplification:** Uses identity, null, negation, duality, reduction, absorption, De Morgan's law. Sum of products can be simplified to minimal sum of products; not unique, fewer gates, often faster and smaller.
* **Gate characteristics and synthesis trade-offs:** AND, OR, NOT universal; NAND and NOR also universal. Inverting CMOS logic often faster and smaller. Larger gates increase delay and area. Synthesis uses high-level description, standard cell library, and optimization target: delay, area, or power.

---

### Lecture 3: BSV and Combinational Circuit Design

* **BSV expresses combinational circuits:** BlueSpec System (BSV) used to describe hardware. BSV must be executable: describes gate wiring precisely and simulates inputs/outputs.
* **Binary arithmetic maps to Boolean algebra:** Binary numbers use base 2. Arithmetic operations can be expressed as Boolean expressions and combinational circuits.
* **Adder design via abstraction and composition:** Half adder gives sum and carry. Full adder uses half adders as black boxes. Ripple-carry adder cascades full adders. BSV functions compose smaller circuits.
* **Selection: constant wiring vs dynamic mux:** Constant index/range selection is just wire selection, no hardware. Dynamic selection needs mux circuit. 2-way mux uses conditional; 4-way mux uses case/2-bit select. n-way mux can use n-1 two-way muxes.
* **Dynamic shifter uses log n shifters:** Fixed shifts are wiring only. Dynamic shift by n uses shifters for powers of two and muxes controlled by bits of n. Binary representation of n decides which shifters activate.

---

### Lecture 4: Binary Arithmetic, Two's Complement, and Fast Adders

* **Two's complement encodes negatives via negative MSB weight:** N-bit string weights: 2^0 up to 2^(N-2), then MSB weight = -2^(N-1). Most negative = -2^(N-1), most positive = 2^(N-1)-1. All-ones string = -1. Negate: invert all bits, add 1. Proof: -a = (-1 - a) + 1; subtracting a from all-ones gives bitwise NOT with no borrow. Subtraction = add negated value, so one circuit handles both add and sub.
* **Fixed-width arithmetic = modular arithmetic mod 2^N:** Fixed N bits; any extra bit out of range is overflow, usually discarded. Discarding = operation followed by mod 2^N. Visualize as wheel: add goes clockwise, sub counterclockwise. Example: 3 - 5 mod 8 = 6. N determines modulus.
* **Binary multiplication = shift-and-add repeated addition:** 1-bit product table trivial: only 1*1=1. For each multiplier bit, add multiplicand shifted by that position, or add 0. Example: 11 * 13 = 143.
* **Adder delay trade-offs: ripple-carry is Θ(n):** Ripple-carry worst-case path = chain of carry propagation, n-1 carry delays plus final XOR — delay grows linearly with input width. Hardware design mirrors software: synthesis tool cannot fix bad algorithm, same as compiler cannot turn quadratic sort into n log n. Track delay, area, power trade-offs.
* **Carry-select and carry-lookahead cut delay to log n:** Carry-select: split adder, compute high half for carry-in 0 and 1 in parallel, mux selects by low-half carry. Recursive splitting gives log n delay, but ~3x adder area and mux delay grows log n, not constant. Carry-lookahead: define generate G = A AND B, propagate P = A OR B, so C_out = G OR (P AND C_in). G/P compose hierarchically (e.g. C1 = G1 OR P1 AND (G0 OR P0 AND C_in)); build tree of GP blocks to compute all carries in logarithmic delay.

---

### Lecture 5: BlueSpec Combinational Circuits: Static Elaboration and Types

* **BlueSpec primary purpose is circuit generation:** BlueSpec describes hardware circuits, not software execution. Simulation checks functional correctness, but reason language exists is synthesizable circuit output.
* **Loops and functions are statically elaborated:** Any loop is unfolded at compile time. Function calls are inline substitution. Elaboration must be finite and cannot depend on dynamic/data-dependent conditions. Result is acyclic wiring diagram of gates/operators.
* **Parameterized circuits instantiated by type context:** W-bit ripple-carry adder uses loop over full adders. Compiler infers W from declared/expected types, e.g. add3. 32-bit adder is fundamentally different circuit from 3-bit adder. Instantiation avoids rewriting circuit.
* **Types constrain values and operations:** Every BlueSpec expression has type. Bool is distinct from bit 1. Vectors are naming devices for fixed-size wire groups, not software lists. Compiler checks explicit types and deduces types, e.g. with let. pack/unpack convert between value and bit pattern; use with caution.
* **Types world separate from values world:** Cannot write W + 1 when W is numeric type. Use valueOf(W) to get value, and TAdd(W, 1) for type-level arithmetic. Numeric type operators include TAdd, TMul, TLog2. Enumerated types with deriving give compiler-assigned bit pattern and equality; prevent mixing unrelated types like color with bits.

---

### Lecture 6: Sequential Circuits

* **Combinational circuits reviewed:** Examples: multiplexer, comparator, decoder, ALU. Decoder does one-hot encoding and can select memory cells. Combinational circuits need static discipline, functional spec, timing spec, and no cycles.
* **Sequential circuits use feedback:** Cycles let circuit hold state. Two back-to-back inverters hold state; three back-to-back inverters oscillate. Timing analysis complex; circuits must be set up correctly.
* **D latch and edge-triggered D flip-flop:** D latch uses mux feedback: C=0 passes D to Q, C=1 holds Q. D latch truth table uses D, C, Q(t-1), with don't cares. Two D latches with inverted control make edge-triggered D flip-flop; Q changes on rising clock edge.
* **Setup, hold, and metastability:** D must stop changing t_setup before rising clock edge and stay stable t_hold after. D changing near rising edge causes metastability; avoid by satisfying constraints. Clock period must cover TPD of flip-flop + TPD of combinational logic + t_setup of downstream flip-flop. Hold constraint uses contamination delays; critical path controls clock period.
* **Registers and sequential examples:** Register is multiple flip-flops sharing clock and enable. Register file shares common read/write ports. Mod-4 counter and GCD circuit built from registers, combinational logic, enables, and multiplexers.

---

### Lecture 7: Sequential Machines as Modules with Interfaces

* **Design view must move above wires:** Structural box-and-wire view too low level. Complex hardware needs modules with interfaces to support IP reuse and different parameterized instantiations for power/performance/application needs.
* **IP blocks need black-box use and modular refinement:** A block must be usable without understanding internals. Replacing one block must preserve overall correctness if local functionality matches. Interface must embody enough information for this guarantee.
* **Interface defines type and allowed methods:** Module has hidden internal state. State only read/manipulated through interface methods. Action methods change state; read/value methods do not. Methods are atomic and define an abstract data type.
* **BlueSpec separates interface from implementation:** Counter interface has increment action and read value method. Implementation creates state with registers. `<-` instantiates modules/registers; `<=` assigns register next-state value. Right side uses current value; left side affects next cycle.
* **Guarded interfaces encode readiness implicitly:** FIFO methods like enq/deq use guards: enqueue when not full, dequeue/first when not empty. Guards act like ready/enable wires. Value output meaningful only when guard is true; action method needs enable. Guarded FIFO removes explicit notFull/notEmpty methods.

---

### Lecture 8: BlueSpec to Hardware Connection

* **Interface defines module wires:** Module interface is module type. It defines all input/output wires and implicit ready/enable/guard signals. Implementation cannot change external wires. Black-box abstraction.
* **Module is sequential machine:** Every module represents sequential machine. All stateful hardware—registers and submodules—must be explicitly instantiated. No compiler-hidden state. Interface defines input/output wires.
* **Method types control syntax and behavior:** Action method changes state, no output. Action-value method changes state and returns value; use left arrow. Read/pure method does not change state; use equal sign. Registers have true guards and enable signals.
* **Methods and rules generate combinational logic:** Method/rule bodies define combinational circuits around state. Register assignment enable = method enable AND condition. Data input gets expression or MUX. Conditional assignment uses condition to gate register enable.
* **Multiple writers and guards need proof:** Multiple methods assigning same register need MUX. Compiler must guarantee writers are never enabled together. Circuit correct only if environment obeys guard constraints. Rule fires only when all called methods are ready.

---

### Lecture 9: Programmable Machines: von Neumann Model and RISC-V RV32I

* **Von Neumann stored-program model:** Three parts: main memory (holds programs AND data), CPU, I/O. CPU = datapath (registers, ALU, muxes) + control unit (fetches, decodes, drives control signals). Stored-program: instructions and data both in memory. Address from control unit = instruction fetch; address from datapath = data access.
* **Memory vs registers; load/store discipline:** Few registers, costly. Variables live in main memory; registers hold temporaries or hot values. ALU only operates on registers. Must load memory→register, operate, store register→memory. Memory = W words of n bits; W words needs log2(W) address bits. Load/store word: address = base register + sign-extended 12-bit immediate (e.g. array base + index).
* **ISA as abstraction layer:** ISA = precise interface between software and hardware: supported operations + available storage. Hides implementation (ripple-carry vs faster adder). x86 programs from 8086 run on modern x86. Downside: ISA lives long, old design baggage persists.
* **Instruction execution cycle + formats:** Cycle: fetch by PC → decode → read source operands → execute → write destination → compute next PC (PC + 4 for sequential, since instructions are 32 bits and addresses are byte addresses). All instructions fixed 32 bits wide; 7-bit opcode tells control unit how to parse remaining 25 bits. Same fields map to same bit positions across formats: rd = 5 bits (32 registers), rs1, rs2 = 5 bits each; funct3/funct7 specify operation. Fixed width simplifies decode; variable width would shrink program size.
* **RV32I storage, instruction types, control flow:** 32 general-purpose registers, x0 hardwired to 0 (read gives 0, writes ignored); PC special; 32-bit byte addresses → consecutive words differ by 4. Three instruction classes: computational (R-type: add/sub, slt/sltu, and/or/xor, sll/srl/sra; I-type immediate, 12 bits sign-extended, no subi—use negative immediate; shift amount uses bottom 5 bits, 0–31), loads/stores, control. U-type lui: 20-bit constant becomes upper bits + 12 zeros. Branches: conditional, 12-bit offset, ±4KB range. jal: unconditional, 20-bit offset, ±1MB range, saves PC+4 in rd. jalr: full 32-bit target from rs1 + immediate. Assembler converts mnemonics to binary, resolves labels, expands pseudo-instructions (e.g. move).

---

### Lecture 10: Procedures and Stacks: Compiling C to RISC-V

* **ISA = storage locations + instructions:** RISC-V ISA defines registers and memory, plus computational, load/store, and control instructions. Compilation translates high-level code into assembly. Class uses small C subset; Python hard to compile (untyped variables).
* **Compiling control flow with branches and labels:** Expressions compiled statement-by-statement into registers plus temporaries. Immediate operands limited to 12 bits (-2048 to 2047); bigger constants need load immediate pseudo-instruction. if/if-else: compile condition, branch if zero; else needs unconditional jump to end_if. while loops use backward branches. Optimization: branch condition can combine compare+branch (e.g., branch if greater/equal).
* **Calling convention: caller/callee roles and registers:** Caller evaluates args, callee returns results. RISC-V ABI: a0-a7 (x10-x17) pass args, a0-a1 return values, ra (x1) holds return address. t0-t6 caller-saved (callee may overwrite; caller saves if needed). s0-s11 callee-saved (callee must save/restore). x0 hardwired zero. jal stores PC+4 in rd and jumps; jr/ret uses ra. Convention is software, not hardware; compilers enforce it.
* **Stack solves per-invocation storage and nesting:** Registers insufficient for arbitrary call sequences. Need storage tied to each invocation, not each procedure. Stack = LIFO. RISC-V stack pointer x2, stack grows down (higher to lower addresses); push decreases SP, pop increases SP. Procedure must restore stack to state before return. Save callee-saved registers and ra (for nested/recursive calls) on stack, restore before return. Recursion is special case of nested procedures.
* **RISC-V memory layout:** Three storage kinds: text (program code, starts at address 0), static data (globals, exists whole program lifetime), heap (dynamically allocated, survives across calls), and stack (procedure-call data, at end of address space, grows down). Heap grows toward higher addresses. SP points to top of stack, global pointer points to static region, PC in text region. C uses manual memory management (malloc/free); most high-level languages use automatic.

---

### Lecture 11: Implementing RISC-V Interpreter in Hardware

* **Interpreter execution loop:** Fetch instruction from memory using PC, decode instruction, read register file, execute, update machine state including PC. Repeat.
* **Register file:** 32 registers, 2 read ports and 1 write port. Register zero hardwired to zero and cannot be overwritten. Simultaneous read/write returns old value; write visible next cycle.
* **Magic memory:** Single port. Reads combinational; writes at clock edge. Request has op, address, data. Load returns data; store returns void.
* **Instruction decoding:** Opcode determines meaning of other fields. Categories: op, op-immediate, branch, jump/link, load/store, LUI. Immediate construction for I/B/J is most complex.
* **Execute and update split:** Execute produces ALU result, branch target, effective address, next PC. Update writes register file, issues memory load/store, updates PC. Load/store execute computes effective address only.

---

### Lecture 12: Multi-cycle five processor: realistic memory and structural hazards

* **Single-cycle processor uses magic memory and reads-before-writes register file:** Every instruction takes one cycle. Register file sustains two reads and one write per cycle; reads see old values before simultaneous write. Data-path drawings conceptual only; real connectivity generated from BlueSpec code.
* **Princeton shared memory causes structural hazard for load/store:** Harvard architecture has separate program and data memory. Princeton architecture has one memory: instruction fetch and data access conflict. Resolve with multiple cycles and temporary storage such as F2D. Structural hazard, hazard, and conflict used interchangeably. Shared program/data memory enables self-modifying code but bad for debugging.
* **Variable-cycle Princeton executes non-memory instructions in one cycle:** Two-cycle version fetches into F2D then executes next cycle. Optimized version fetches, decodes, executes non-load/store, updates PC/register file same cycle. Load/store stores partial result in execute-to-memory register, waits memory access next cycle. If F is load/store fraction, fixed two-cycle takes 2N cycles; variable takes (1-F)N + 2FN = (1+F)N. F around 30 percent but varies.
* **Realistic memory is request/response, not instantaneous:** Memory interface has request action and response value. Store generates no response. Processor rules: fetch initiates instruction request; execute waits for response then decodes and executes; load/store initiates memory operation then waits; multi-cycle operations such as floating point or GCD accelerator initiate then wait. Guards implicit; wait for memory ready/response. System latency insensitive.
* **Multi-cycle timing and test interface:** Single-cycle clock includes instruction fetch, decode, register fetch, ALU, and possible load/store memory access. Propagation delays additive; memory often dominant. Multi-cycle removes one memory delay and can allow faster clock, but instructions take multiple cycles. Program time depends on instruction mix and memory design. Testing: external processor preloads memory, PC starts at 0; program writes predetermined location to stop simulation. Lab omits half-word instructions.

---

### Lecture 13: Memory Hierarchy and Caches

* **Memory tradeoff: capacity vs latency vs cost:** Deeper memory tech gives more capacity but higher latency and lower cost. Registers small/fast/costly; SRAM -> DRAM -> non-volatile memory. Goal: combine levels into hierarchy so CPU sees large fast cheap memory.
* **Locality drives caching:** Temporal locality: accessed address likely reused soon. Spatial locality: nearby addresses likely accessed soon. Seen in instructions (loops), stack (local vars), data (arrays). Caches exploit both automatically in hardware; disk managed by OS.
* **Hit/miss metrics and AMAT:** Hit ratio = fraction of accesses that hit; miss ratio = 1 - hit ratio. Average memory access time = hit time + miss ratio * miss penalty. Recursively expands across multi-level caches. Minimize AMAT.
* **Direct mapped cache addressing:** Address split into offset bits (low bits, word alignment), index bits (select cache line), and tag bits (remaining high bits). Cache line stores tag, data, valid bit. Hit requires tag match AND valid bit = 1. Index uses low address bits to preserve spatial locality.
* **Associativity trades conflict misses vs cost:** Direct mapped: one line per index, suffers conflict misses when multiple addresses map to same index. N-way set associative: each set has N ways, parallel tag compares; fewer conflict misses, more comparators/cost. Fully associative: no conflict misses but comparator per word, costly. Typical: low associativity (4/8/16-way) gives most benefit.

---

### Lecture 14: Cache Design and Implementation

* **Cache Addressing and Organization:** Address divide into tag, index, offset bits. Bottom two bits zero for word alignment. Direct-mapped map address to one line. Set-associative allow multiple ways with LRU replacement.
* **Cache Policies and State Tracking:** Implementation use write-back, write-miss-allocate, blocking operation. Cache lines track invalid, clean, or dirty state. Main memory write occur only when dirty line evict.
* **Cache Array Unit Structure:** CAU build from three fast SRAMs: data, tag, status. Support request, response, update methods. CAU return word on load hit, line on miss, no data on store hit.
* **Blocking Cache Controller FSM:** Top-level cache wrap CAU with FIFOs and request registers. FSM handle one request at time: ready, wait CAU response, send DRAM request on dirty eviction, wait DRAM response.

---

### Lecture 15: Pipelining, Performance Metrics, and Pipelined Processors

* **Latency vs. throughput:** Latency = time from input to corresponding output. Throughput = rate of producing new outputs. Combinational circuit: latency = propagation delay of critical (longest) path; throughput = 1/critical path delay. Example: airbag needs latency; processor needs throughput.
* **Pipelining improves throughput, not latency:** Insert registers between combinational modules. Example: F=15ns, G=20ns, H=25ns, no registers: latency 45ns, throughput 1/45. With 2-stage pipeline (F,G stage 1; H stage 2): clock = 25ns (longest register-to-register path, assuming ideal registers), latency = 2 cycles = 50ns (worse), throughput = 1/25 (better).
* **Well-formed K-stage pipeline:** No cycles. Exactly K registers on every input-to-output path. Convention: register at output of every pipeline stage (allows composition). Clock period Tclock covers register-to-register path: combinational propagation delay + setup time. Latency = K * Tclock; throughput = 1/Tclock (independent of number of stages).
* **Pipelining methodology and tradeoffs:** Draw contours (pipeline stages) crossing all outputs; add register at every contour-wire intersection. All wires must cross contour in same direction. Isolate slowest component in its own stage; add contours until no combinational path exceeds slowest component. Tradeoff: one stage per slowest component minimizes Tclock; too many stages increases latency without improving throughput. Pipeline diagram: rows = stages, columns = clock cycles; inputs propagate diagonally. Startup: pipeline fills over first K cycles.
* **Pipelined processor and hazards:** Time per program = instructions per program * CPI * cycle time. Single-cycle: CPI=1, Tclock = full datapath (dominated by longest path, e.g. data memory), wasteful for ALU instructions. Classic 5-stage pipeline: instruction fetch, decode, execute, memory, write back. Tclock becomes max stage delay instead of sum. New issues: state (registers, PC, memory) and loops. Data hazard = instruction reads result of earlier instruction (e.g. XOR reads X11 in cycle 3, add writes X11 cycle 5 -> stale value; fix with stalls/no-ops, CPI worsens). Control hazard = PC update via branch/jump.

---

### Lecture 16: Pipeline hazards and resolution strategies

* **Processor performance and pipeline hazards:** Performance depends on instruction count, CPI, and clock cycle time. Pipelining reduces cycle time by overlapping instructions, but data and control hazards increase CPI and must be handled.
* **Stalling:** Freeze PC and IF/ID pipeline register, inject NOP into execute stage. Always correct but adds bubbles and hurts performance.
* **Bypassing / forwarding:** Route result from execute, memory, or writeback stage back to decode muxes when destination matches source. Select closest producer for latest value. Do not bypass x0; x0 hardwired to zero. Still need stalls for load-use hazards.
* **Load-use hazards and compiler scheduling:** Load result not available until writeback, so dependent instruction needs stall even with bypass. Compiler can place dependent instruction farther away by interleaving independent instructions.
* **Control hazards and speculation:** Next PC available at decode for normal instructions, execute for branches/jumps. Predict PC+4; if wrong, annul wrong-path instructions and update PC. When branch annul conflicts with data stall, earlier instruction takes precedence.

---

### Lecture 17: Pipeline Systems and Concurrency in BlueSpec

* **Synchronous pipeline needs valid bits and start/stop handling:** Simple pipeline rule has implicit guard: input queue not empty and output queue not full. Fails when pipeline holds token but input empty, output full, or gaps create bubbles. Attach valid bit to every pipeline register to mark real data vs garbage.
* **FIFO-based pipeline is simpler but needs concurrent enqueue/dequeue:** Replace stage registers with FIFOs. Stage rules become enqueue/dequeue between FIFOs. To increase throughput, all rules must fire concurrently, so FIFO must support concurrent NQ and DQ. Otherwise pipeline is functionally correct but not a real pipeline.
* **One-rule-at-a-time semantics defines correctness:** Any legal BlueSpec behavior must match some sequential order of executing one rule at a time. Concurrent execution is allowed only if no double-write error and final state matches some sequential order. This is linearizability.
* **Conflict matrix classifies concurrent rule execution:** Conflict-free: rules execute together and result matches both orders. Conflict: concurrent result matches neither sequential order. Ordered conflict: result behaves as if one rule ran before the other. Mutually exclusive: rules cannot be enabled together.
* **Scheduler enforces conflict constraints in generated hardware:** Compiler uses conflict matrix to generate scheduler. Rule guards become can-fire signals; scheduler outputs fire signals, ensuring only non-conflicting rules proceed concurrently. For conflicting rules, scheduler allows only one to fire, often using priority logic and one-hot enable.

---

### Lecture 18: Pipelining: Control Hazards, Data Hazards, Epochs, Scoreboard

* **Multi-cycle baseline performance:** Non-load instruction takes 2 cycles. Load takes 3 cycles: fetch, execute, load wait. At 20% loads, average 2.2 cycles per instruction. Multi-cycle machine has much unused hardware at any time, motivating pipelining for higher performance and better hardware use.
* **Control hazards require speculation and squash:** Pipelined fetch must guess next PC, typically PC + 4, because execution result not known yet. Carry PC, predicted PC (PPC), and epoch with instruction. At execute, compare real next PC to PPC. Misprediction means squash wrong-path instructions. They must not update register file or PC, and must not launch store.
* **Epoch solution for squashing wrong path:** Attach epoch bit (color) to fetched instruction from global epoch register. On misprediction, flip epoch register and set PC to correct PC together. Instructions with old epoch are dropped; new-epoch instructions are correct path. In this two-color case one bit is enough. Epochs work regardless of pipeline depth.
* **Data hazards and stall solution:** In decode/execute split pipeline, decode reads register file while execute may later write it. Read-after-write hazard exists when instruction ahead modifies destination register being read. Must stall until ahead instruction finishes. Scoreboard tracks destination registers being written; interface supports search, insert, remove.
* **Rule conflicts and performance:** Fetch rule and misprediction rule both update PC, so conflict unless split. Split misprediction path into separate rule with predicate guard, or remember misprediction in register and delay one cycle. Early pipelined design slower on GCD and control-hazard benchmark (16 cycles to 37), faster on no-hazard benchmark. Starting instruction fetch in misprediction part saves one cycle and improves results.

---

### Lecture 19: OS intro: interfaces, virtual machines, exceptions

* **OS interposes between processes and hardware:** OS kernel talks to hardware via ISA. Processes talk via ABI. Kernel only component with unrestricted hardware access.
* **Program vs process; OS kernel:** Program = code. Process = running program plus state: registers, memory, open files, resources. OS kernel = special privileged process.
* **Three OS benefits and mechanisms:** Protection: private address space isolates processes. Abstraction: files hide storage-device details. Resource management: scheduler shares CPU. System calls let processes invoke OS services.
* **Virtual machines as abstraction layers:** VM = emulation of computer system. Process sees virtual CPU, virtual memory, ABI. Lab stack had 5 VMs: RISC-V emulator, Python VM, Linux OS VM, VirtualBox VM, host OS VM. Types: system/hardware, process, language-level.
* **Exceptions/interrupts and hardware support:** Synchronous exceptions generated by process: illegal instruction, bad memory access, divide by zero. Asynchronous interrupts generated by devices: timer, keyboard, I/O. Precise exception: earlier instructions complete, later instructions no effect. Handler saves PC/cause, enables supervisor mode, disables interrupts, jumps to handler. Timer interrupts time-slice CPU. Illegal instruction can emulate unsupported instruction, e.g. multiply. Hardware adds user/supervisor modes, privileged CSRs, `mret`.

---

### Lecture 20: Virtual Memory, Segmentation, Paging, and Demand Paging

* **OS Goals and Virtual Memory:** OS mediates between processes and hardware for three goals: privacy/protection, hardware abstraction, resource management. Virtual memory abstracts storage, gives each process private address space, and adds demand paging.
* **Segmentation:** Base/bound address translation maps virtual address space into contiguous physical chunk. Base register + virtual address gives physical address; bound register checks out-of-bounds access and triggers exception. Base and bound are privileged. Two segments: code and data, preventing self-modifying code and allowing code sharing.
* **Segmentation Drawbacks:** Fragmentation: fixed space per process, processes start/finish over time, grows via heap/stack. Free memory becomes scattered small chunks. Moving large chunks is expensive. Not flexible enough for processes requesting more memory.
* **Paging:** Divide physical memory into fixed-size pages, typically 4 or 8 KB. Virtual address = virtual page number + offset. Page table maps virtual page number to physical page number. Pages stored non-contiguously. Each process has its own page table; page tables are under OS control, stored in main memory; page table base register changes on context switch.
* **Demand Paging and TLB:** Demand paging uses main memory as cache for disk. Swap space stores non-resident pages. Page table entry has resident bit, physical page number or disk block number, dirty bit, writable bit. Access to non-resident page triggers page fault exception; OS evicts a page, writes back if dirty, loads needed page, updates page table, retries instruction. TLB caches page table entries: tag = virtual page number, stores physical page number and status bits. TLB miss goes to page table; page fault handles non-resident page. On process switch, TLB must be flushed or process ID included in tag.

---

### Lecture 21: Virtual Memory, I/O, and System Calls

* **Paging and TLB:** Paging splits address space into fixed-size pages. Page table maps virtual page to physical page. Resident bit enables demand paging. TLB caches virtual-to-physical translations to avoid page table access on every reference.
* **Hierarchical page tables:** Large flat page tables waste memory. Multi-level page tables split virtual page number into indices. Walk tree: level 1 entry points to level 2 table. Populate only used entries. Space grows with mapped pages. Cost: more memory accesses per translation; TLB hides cost.
* **Cache and TLB interaction:** Virtual cache avoids TLB on cache hit but must flush on address-space switch. Physical cache avoids flush on context switch but adds TLB latency. Parallel TLB and cache lookup possible if cache index bits fit inside page offset. Larger cache then needs more associativity, not more sets.
* **Memory-mapped I/O and polling:** I/O registers mapped into physical address space. Processor uses normal loads/stores. Accesses must bypass cache. Polling checks device status register repeatedly. Display example: ready bit set when display can accept new character. Polling simple but wastes processor time.
* **Interrupts and system calls:** Interrupts are asynchronous: device signals processor when attention needed. Processor can do other work while waiting. System calls let process request kernel service via exception instruction such as ecall. Kernel uses ABI convention for syscall number and arguments. Kernel must validate pointers; security check required. Blocking syscall can put process in waiting state until condition satisfied.

---

### Lecture 22: Modern Processor Performance and Branch Prediction

* **Deeper and Wider Pipelines:** Deepening pipeline cuts cycle time for high gigahertz frequency. Widening pipeline executes multiple instructions per cycle, reducing ideal CPI to 1/W. Both increase bypass paths, hazard penalties, and wiring overhead.
* **Out-of-Order Execution:** Hardware recovers dataflow graph dynamically to mitigate data hazard stalls. Instructions run when operands ready regardless of program order. Final writeback stage commits in program order to safely discard wrong-path speculative work.
* **Branch Target Buffer:** Fetch-stage cache maps PC to predicted target PC, converting loose dependency loop to tight single-cycle loop. Partial tags and truncated targets reduce size because prediction miss harms performance, not program correctness.
* **2-Bit Saturating Counters:** Direction predictor uses 2-bit counter with hysteresis instead of simple valid bit. States 0-1 predict not-taken; states 2-3 predict taken. Absorbs single loop exit anomalies, reducing loop branch mispredictions from two to one.

---

### Lecture 23: Bypassing and EHRs in Bluespec

* **Bypassing reduces stalls by adding extra producer-to-consumer path:** Bypass lets value be used in same cycle instead of waiting for register write/read. No free lunch: adds area, may create longer combinational critical path, may increase clock period. Benefit depends on how often bypass is used and software behavior.
* **EHR = ephemeral history register:** Primitive element for modules with concurrent methods. Subsumes ordinary register but use explicitly. Has 2 read ports R0/R1 and 2 write ports W0/W1. W1 has priority over W0. R0 sees normal old state. R1 sees bypass value if W0 is enabled; R1 sees old value if only W1 is enabled.
* **EHR conflict matrix defines same-cycle ordering:** W0 before W1. W0 before R1: R1 sees W0 bypass value. R0 before W1: R0 still sees old value; W1 visible next cycle. R1 reads conflict-free. Two W1 writes conflict. Two writes to same register conflict as ordinary register; EHR separates them by ports and priority.
* **Systematic register-to-EHR transformation:** Desired earlier operation uses port 0; later operation uses port 1. Earlier writes W0; later reads R1 to see bypass. Later writes W1; W1 priority prevails. Examples: pipeline FIFO = enqueue after dequeue; bypass FIFO = enqueue before dequeue; conflict-free FIFO = canonicalization reads port-1 bypass values, no dead cycle.
* **Higher-level bypass designs and caveats:** Bypass register file: either make all RF elements EHRs, or keep ordinary RF + searchable FIFO buffer + move rule. RF write goes to bypass FIFO; RF read checks bypass FIFO first, else RF. Write ready signal comes from bypass FIFO. One-rule-at-a-time semantics remains valid. EHRs preserve black-box module use but can lengthen critical path; use carefully in big designs.

---

### Lecture 24: Synchronization Among Multiple Processes

* **Thread safety and shared-memory communication:** Thread-safe program output same as running on uniprocessor. Shared-memory threads use same address space, communicate via load/store. Risk: threads step on each other. Message passing avoids shared-memory conflict but has more overhead.
* **Semaphores: wait and signal:** Semaphore is integer >= 0. wait blocks until value > 0, then decrements by 1. signal increments by 1. Init to 0 for precedence: signal before wait establishes ordering. Init to K for resource allocation: K available resources.
* **Producer-consumer with ring buffer:** Shared vars: buffer size N, in pointer, out pointer. Producer writes buffer[in], increments in mod N, signals characters. Consumer waits characters, reads buffer[out], increments out mod N, signals spaces. Init characters=0, spaces=N. Prevents consume-before-produce and buffer overflow.
* **Mutual exclusion and critical sections:** Critical section must execute atomically; only one thread inside at a time. Lock semaphore initialized to 1: wait before critical section, signal after. Needed for multiple producers/consumers so two threads do not write or read same buffer location. Test-and-set instruction implements atomic lock; system call alternative on uninterruptible uniprocessor kernel.
* **Deadlock and avoidance:** Deadlock: no process makes forward progress, e.g. two transfers each hold one account lock and wait for other. Conditions include mutual exclusion, hold-and-wait, no preemption, circular wait. Avoid by consistent lock ordering: always acquire lower-numbered account lock first. Dining philosophers solved by taking low-number chopstick before high-number chopstick.

---

### Lecture 25: Cache Coherence

* **Cache coherence problem:** Private caches can hold stale data after another core writes shared address. Coherence makes private caches appear invisible to programmer and keeps shared memory consistent.
* **Coherence requirements:** Write propagation: write eventually visible to all processors. Write serialization: all processors see multiple writes to same address in same order.
* **Write-invalidate vs write-update:** Write-invalidate invalidates other cached copies before write. Write-update sends new value so other caches update. Lecture focuses on write-invalidate.
* **Snoopy MSI and MESI protocols:** Snoopy caches listen to shared bus. MSI states: Modified, Shared, Invalid. Write-back cache avoids always writing memory. MESI adds Exclusive state to save bus transaction when data not shared.
* **Directory coherence and false sharing:** Directory-based coherence divides memory among processors and tracks sharers per directory; scales better than broadcast snoopy bus. False sharing: unrelated words in same cache line cause invalidation ping-ponging; separate them to avoid.

---

### Lecture 26: History of Early Computing: Stored-Program Machines, Instruction…

* **Stored-program computer: program stored in machine memory:** Prior machines used read-only memory (paper tape, diode array). EDVAC paper spelled out idea: program and data in same storage. Consequence: program can be manipulated as data. EDSAC at Cambridge was first successful machine built on this idea.
* **Accumulator-based instruction sets and self-modifying code:** Early instruction sets were accumulator-based because registers were expensive; nearly all instructions referenced memory (load X, store, add). Loops first required self-modifying code: fetch instruction, arithmetic on its address field, store back. Very high overhead (17 instruction fetches per iteration, 14 overhead).
* **Index registers, general-purpose registers, indirection:** Tom Kilburn (Manchester) introduced index registers to avoid modifying instructions. Index registers looked like accumulators, so distinction dropped → general-purpose registers. Subroutine calls led to jump-and-link, then indirect addressing for arguments. Indexing, indirection, and jump-and-link are backbone of modern instruction sets.
* **IBM 360: first ISA defined independent of implementation:** IBM had four incompatible computer families; 360 unified them. Defined architectural state (registers, PC, memory visible between instructions), data types, precise interrupts. Announced 1964 with six models of different speeds; any program guaranteed to run on any. ISA outlasted implementations; still in use decades later.
* **Reduced instruction set idea: separate load/store from register operations:** Seymour Cray pioneered separation in 1960s. Only load and store touch memory; all other instructions are register-to-register. Gives clean boundary: inside vs outside. Enables pipelining, superscalar, and memory systems tolerating multiple cache misses. x86 is exception, for compatibility reasons.

---

