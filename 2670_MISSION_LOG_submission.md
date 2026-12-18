 ISA Design Project Mission Log

**Student Name:** Zaid Abdulrahim
**GitHub Username:** ZaidAbdulrahim
**Repository:** https://github.com/ZaidAbdulrahim/comp-org
**Semester:** Fall 2026

---

## How to Use This Log

This is a paper-and-pencil design project. You will design a small
instruction set architecture (ISA) over eight missions, each based on one
section of the Nandsmith guide:

https://nandsmith.com/learn/design-your-own-instruction-set

You do **not** need to build hardware or write a simulator. You will make
design decisions, document them, revise them when later missions force you
to, and prove the result works by hand-assembling and hand-executing a
program in your own ISA.

Complete one mission at a time, in order. Later missions depend on earlier
decisions.

**Format:** Tables, diagrams, and short prose answers. Hand-drawn diagrams
are fine if photographed or embedded clearly.

**Honesty requirement:** If a later mission forces you to change an earlier
decision, that is not a mistake, that is the project working. Document the
revision and explain what forced it.

**Reminder:** Commit and push this file to GitHub after every mission.

---

## Grading Criteria

| Criterion | Weight |
|-----------|--------|
| All eight missions complete with required tables/diagrams | 30% |
| Internal consistency (spec, opcodes, and programs agree) | 25% |
| Justified trade-offs using the guide's vocabulary | 25% |
| Hand-assembly and hand-execution correctness | 10% |
| Final reflection quality | 10% |

---

## Design Brief

Your machine is the **M-12**. Unless your instructor assigns you a
variation, it must satisfy these fixed constraints:

- Fixed **12-bit instruction word**
- Fixed **12-bit data word** (two's complement signed integers)
- Between **4 and 8 general-purpose registers**
- At least **256 words of addressable memory**
- Must be able to execute these four target programs:
  1. `max(a, b)` — larger of two values
  2. `sum_array` — sum of 8 consecutive values in memory
  3. `countdown` — a loop from 7 down to 0
  4. `abs_value` — absolute value of a signed number

These four programs are the test suite for every decision you make. If a
choice makes one of them impossible or absurd, it is the wrong choice.

---

## Resources

| Resource | Link | Used in |
|---|---|---|
| Nandsmith ISA guide | https://nandsmith.com/learn/design-your-own-instruction-set | All missions |
| Nandsmith — MARIE museum | https://nandsmith.com/computers/marie | Optional reference |
| Nandsmith — LC-3 museum | https://nandsmith.com/computers/lc-3 | Optional reference |
| Your course notes on ISA, two's complement, assembly | In class | Missions 01, 03, 06 |

---

## Mission 01 · The Contract

**Date completed:** December 18, 2026

### Deliverables

The M-12 will have fixed 12-bit instructions and signed 12-bit two's-complement data words, four to eight general-purpose registers, and at least 256 addressable memory words. It must run `max(a,b)`, `sum_array` over eight consecutive memory words, `countdown` from 7 to 0, and `abs_value`. My choices are four registers and a three-address, load/store instruction style. I choose 4,096 addressable memory words (addresses 0–4095), matching my 12-bit PC and address values; the assignment requires at least 256 words.

An ISA is the set of rules for what the machine's instructions mean, including their binary layouts and effects. The implementation is how the hardware carries out those rules. Two processors could support the same M-12 instructions but use different circuits or pipelines and run at different speeds. As long as both produce the specified results, they implement the same ISA.

| Target program | Required capabilities |
|---|---|
| `max(a,b)` | Hold two values, compare signed values, select the larger one, and branch. |
| `sum_array` | Load a memory word, add to an accumulator, advance a pointer, count eight elements, and loop. |
| `countdown` | Initialize a counter, decrement it, test for zero, and jump backward. |
| `abs_value` | Test whether a signed value is negative, subtract it from zero when needed, and branch. |

### Experiment (Constraint Change)

**What changed:** The instruction word shrinks from 12 bits to 8 bits.

**What I expected:** I expected fewer bits for registers, operations, or addresses, making the programs more complicated.

**What actually happened:** My 4-bit opcode and three 2-bit register fields already need 10 bits before any reserved bits. They cannot fit in 8 bits. Even `ADDI` with a 4-bit opcode and 2-bit register leaves just 2 bits for an immediate. `sum_array` is especially difficult because it needs loads, pointer updates, and loop control. Some tasks would need much longer instruction sequences or a completely different encoding.

**What I changed / interpretation:** I kept 12 bits. Shrinking the instruction word is not free: it forces a trade-off among register selection, opcode capacity, and immediate/address ranges.

### Comprehension Questions

1. The ISA leaves out the hardware details so different machines can use the same instructions without having identical internal designs.
2. A physical machine could support two instruction sets if it contains hardware or translation support for both, but the instructions must still be decoded and executed correctly.
3. I found `sum_array` the most demanding original program because it combines memory access, repeated arithmetic, pointer changes, and a loop.

---

## Mission 02 · Choose Your Operand Style

**Date completed:** December 18, 2026

### Deliverables

I chose the **three-address load/store style** because I want to preserve my source operands instead of overwriting them each time. A 12-bit instruction with a 4-bit opcode and three 2-bit register fields fits in 10 bits, leaving 2 unused/reserved bits.

For `c = a + b`, assuming `R1=a`, `R2=b`, and `R3=c`:

```asm
ADD R3, R1, R2     # R3 = R1 + R2
```

For `max(a,b)`, assume inputs `R1=a` and `R2=b`, with output `R3`. `R0` is not needed here:

```asm
LHI R3, 0          # clear output
ADD R3, R2, R3    # default answer is b
BLT R2, R1, greater
JMP finish
greater:
LHI R3, 0
ADD R3, R1, R3    # replace with a when a > b
finish:
HALT
```

The comparison is signed; equal inputs leave `b` in R3, which is the same maximum value.

| Operand style I chose | Why |
|---|---|
| Three-address load/store | An arithmetic result can go to a separate register without destroying either source. Two-bit register fields allow this under the 12-bit limit. |

### Experiment (Constraint Change)

**What changed:** I considered the opposite, **two-address** instruction style.

**What I expected:** The instruction fields would be shorter, but I would need more moves or temporary copies.

**What actually happened:** In a hypothetical two-address ISA that has `MOV`, the same maximum calculation could be:

```asm
MOV R3, R2
BLT R2, R1, greater
JMP finish
greater:
MOV R3, R1
finish:
HALT
```

That is 5 instructions versus the 7 real M-12 instructions above. This particular comparison is shorter *only because the hypothetical ISA has a convenient MOV*. For `c=a+b`, the two-address style needs `MOV R3,R1` then `ADD R3,R2`, versus one three-address `ADD`. Thus the instruction-count result depends on the available operations, not simply the number of operands.

**My interpretation:** With only 8 bits, two-address instructions would have more room for opcodes or immediates. With 12 bits and four registers, I prefer three-address arithmetic for clarity and keeping original values.

### Comprehension Questions

1. Naming fewer operands uses fewer register bits, but values may need extra instructions to be moved or preserved.
2. Three-address load/store machines generally use registers for arithmetic and separate instructions to move data between registers and memory. This keeps arithmetic instruction formats simpler.
3. A stack-based style would make `sum_array` more painful because I would repeatedly push, pop, and rearrange values while looping through memory.

---

## Mission 03 · The Encoding Budget

**Date completed:** December 18, 2026

### Deliverables

All instructions are **exactly 12 bits**, with bit 11 being the most significant. Every opcode is 4 bits. Four opcode patterns (`1100` through `1111`) are reserved for future extensions.

| Format | Exact bit fields (high to low) | Widths | Used by |
|---|---|---|---|
| R | `[11:8] opcode | [7:6] Rd | [5:4] Rs1 | [3:2] Rs2 | [1:0] 00` | 4+2+2+2+2 | `ADD`, `SUB` |
| I | `[11:8] opcode | [7:6] Rd | [5:0] imm6` | 4+2+6 | `ADDI`, `LHI`, `ORI` |
| M | `[11:8] opcode | [7:6] data-reg | [5:4] base-reg | [3:0] off4` | 4+2+2+4 | `LW`, `SW` |
| B | `[11:8] opcode | [7:6] test-reg | [5:0] off6` | 4+2+6 | `BZ`, `BN` |
| C | `[11:8] opcode | [7:6] reg1 | [5:4] reg2 | [3:0] off4` | 4+2+2+4 | `BLT` |
| J | `[11:8] opcode | [7:0] off8` | 4+8 | `JMP` |
| H | `[11:8] opcode | [7:0] 00000000` | 4+8 | `HALT` |

| Mnemonic | Operation | Format | Opcode (binary) | Notes |
|---|---|---|---|---|
| `ADD` | `Rd = Rs1 + Rs2` | R | `0000` | 12-bit wraparound arithmetic |
| `SUB` | `Rd = Rs1 - Rs2` | R | `0001` | 12-bit wraparound arithmetic |
| `ADDI` | `Rd = Rd + signext(imm6)` | I | `0010` | Signed immediate −32 to +31 |
| `LHI` | `Rd = imm6 << 6` | I | `0011` | Unsigned 6-bit immediate; clears low six bits |
| `ORI` | `Rd = Rd OR zeroext(imm6)` | I | `0100` | Unsigned 6-bit immediate |
| `LW` | `Rd = memory[base + off4]` | M | `0101` | Signed 4-bit word offset −8 to +7 |
| `SW` | `memory[base + off4] = Rs` | M | `0110` | Same offset; no register modification |
| `BZ` | Branch if specified register equals zero | B | `0111` | Signed 6-bit PC-relative offset |
| `BN` | Branch if specified register is negative | B | `1000` | Signed 6-bit PC-relative offset |
| `BLT` | Branch if first register < second (signed) | C | `1001` | Signed 4-bit PC-relative offset |
| `JMP` | Unconditional PC-relative jump | J | `1010` | Signed 8-bit PC-relative offset |
| `HALT` | Stop execution | H | `1011` | Remaining bits all zero |

The assembler calculates relative offsets as `target - (instruction_address + 1)`. Branches and jumps compute the next PC from `PC+1+offset`; sequential instructions normally use `PC+1`. R-type reserved bits must be `00`. Arithmetic results are kept to the low 12 bits and interpreted in two's complement. For example, `ADD R3,R1,R2` is `0000 11 01 10 00` = `0000 1101 1000` = `0x0D8`.

**a.** The maximum `ADDI` immediate is +31 (minimum −32). `LHI`/`ORI` immediates have unsigned range 0–63, and `JMP` has signed range −128 to +127.

**b.** Reducing the register identifier from 2 bits to 1 would allow only two registers, contrary to the project's four-register minimum. The freed bit could theoretically grow the opcode to 5 bits (32 operation codes) or increase some immediate fields, but it would not satisfy the register constraint.

**c.** Three-address register arithmetic still fits 12 bits, so I did not need to change my operand style. The cost is limited room for immediates and offsets.

### Experiment (Constraint Change)

**What changed:** Each register identifier grows from 2 bits to 3 bits, allowing eight named registers.

**What I expected:** More registers would make programs easier to write but consume instruction bits.

**What actually happened:** R-type instructions would need `4 + 3 + 3 + 3 = 13` bits even after removing their 2 reserved bits, so the three-register operation would not fit. An I-type instruction could fit only with a 5-bit immediate (`4+3+5=12`). An M-type format would have just a 2-bit offset (`4+3+3+2=12`). The current R-type layout would need redesigned opcodes or a changed operand style.

**My interpretation:** The instruction width is a fixed budget: more register-addressing bits mean fewer bits elsewhere.

### Comprehension Questions

1. Multiple formats allow some instructions to name three registers while others use their bits for larger immediates or branch offsets.
2. Keeping common fields, especially the opcode and primary register, in the same positions makes instruction decoding more consistent.
3. With fixed-length instructions, the machine can fetch the next instruction by advancing one word and does not first have to determine its variable length.

---

## Mission 04 · Registers

**Date completed:** December 18, 2026

### Deliverables

I chose four general-purpose **12-bit** registers. Their 2-bit numbers are `R0=00`, `R1=01`, `R2=10`, `R3=11`. All four are writable; no register is hardwired to zero.

| Number | Name | Purpose | Special behavior |
|---|---|---|---|
| `00` | R0 | General-purpose; often running sum or temporary zero | None; writable |
| `01` | R1 | General-purpose; often input or array pointer | None; writable |
| `10` | R2 | General-purpose; often second input or loaded value | None; writable |
| `11` | R3 | General-purpose; often result or loop counter | None; writable |

A separate **12-bit PC** stores the current instruction word address. I do not use condition-code flags, stack pointer, or link register as part of this ISA. Comparisons happen directly in branches. Calls/returns are not required for the target programs.

No hardwired zero register means every general-purpose register can hold data. When zero is needed, `LHI Rd, 0` explicitly clears a register; it is not the same as a free zero register.

### Experiment (Constraint Change)

**What changed:** The exercise forces the register count down to four. My design already uses four, so there is no further register reduction to perform.

**What I expected:** I expected `sum_array` to be tight on registers because it needs several values at once.

**What actually happened:** I allocated R0 to the sum, R1 to the array pointer, R2 to the loaded element, and R3 to the remaining count. The program still works without spilling registers to memory, but it consumes all four registers.

**My interpretation:** More registers can reduce extra data movement, but their identifiers take more instruction bits. Very large register files make the encoding and physical hardware more expensive.

### Comprehension Questions

1. If a machine has a hardwired zero register, adding zero to a source value can copy it to another register. My M-12 does not have that special register, so it would need an explicitly cleared destination before using `ADD` to copy a value.
2. Branch and jump instructions must be able to change the PC; otherwise execution would only proceed sequentially and loops could not work.
3. A subroutine that saves many registers takes additional memory operations, time, and stack space, and then must restore those registers before returning.

---

## Mission 05 · Addressing Modes

**Date completed:** December 18, 2026

### Deliverables

I use base-plus-offset for `LW`/`SW` and PC-relative addressing for control flow. Offset zero also gives register-indirect memory access.

| Mode | Syntax example | Effective address calculation | Used for |
|---|---|---|---|
| Base + signed offset | `LW R2, 0(R1)` | `EA = R1 + signext(offset4)` | Arrays, data loads/stores |
| PC-relative | `BZ R3, finish` | `next PC = current PC + 1 + signext(offset6)` if branch taken | Loops and labels |
| PC-relative jump | `JMP loop` | `next PC = current PC + 1 + signext(offset8)` | Unconditional control flow |
| Immediate constant | `ADDI R1, 1` | No memory address: immediate is in instruction | Counter and pointer update |

For the array beginning at address 100, `LHI R1,1` then `ORI R1,36` builds the address 100. Incrementing R1 by one advances one 12-bit memory word. This loops through eight consecutive words:

```asm
LHI R0, 0        # running sum = 0
LHI R1, 1        # high bits for address 100
ORI R1, 36      # address = 64 + 36 = 100
LHI R3, 0
ADDI R3, 8      # eight elements
loop:
LW R2, 0(R1)
ADD R0, R0, R2
ADDI R1, 1
ADDI R3, -1
BZ R3, finish
JMP loop
finish:
HALT
```

The code occupies addresses 0–11, and data can occupy addresses 100–107. This demonstrates why a loop is preferable to eight copies of the load-and-add instructions; unrolling is possible but larger. The final sum is a 12-bit result; overflow wraps modulo 4096.

I did not choose rich memory-to-memory arithmetic because load/store operations keep arithmetic formats simple. A fixed direct address inside every memory instruction is also too large for the current M-type encoding; a full 12-bit address plus opcode and register cannot fit in a 12-bit instruction.

### Experiment (Constraint Change)

**What changed:** Only direct memory addressing is permitted: each `LW`/`SW` must encode the target memory address itself.

**What I expected:** I expected `sum_array` to become much harder because I could no longer increment a pointer and reuse the same `LW` instruction.

**What actually happened:** I would need separate fixed-address loads for addresses 100, 101, ... 107, and the currently chosen M-format cannot encode each of those addresses directly: `opcode4 + register2 + address8 = 14` bits even for only 256 memory locations. A new format, reduced address range, or multi-instruction address setup would be required. A single loop with one pointer-relative `LW` would no longer work.

**My interpretation:** Base-plus-offset gives me compact instructions and a simple way to traverse arrays by changing the base register, rather than needing elaborate address fields.

### Comprehension Questions

1. Immediate addressing puts a literal operand value in the instruction, whereas direct addressing encodes a location in memory that contains the operand.
2. Register-indirect addressing is useful for arrays because advancing a pointer register lets the same load instruction access successive elements.
3. PC-relative addresses are calculated from the current instruction location, so code can often be moved in memory without changing its internal branch distances.

---

## Mission 06 · Control Flow

**Date completed:** December 18, 2026

### Deliverables

I use **register-tested branches and direct register comparison**, not condition-code flags. Branches are PC-relative and compare signed values when required. The PC increments one word for ordinary instructions.

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| `BZ Rn,label` | Branch to label | B | `0111` | Register is zero |
| `BN Rn,label` | Branch to label | B | `1000` | Signed register is negative |
| `BLT Ra,Rb,label` | Branch to label | C | `1001` | Signed `Ra < Rb` |
| `JMP label` | Jump to label | J | `1010` | Always |
| `HALT` | Stop execution | H | `1011` | Always |

Countdown program:

```asm
LHI R1, 0
ADDI R1, 7
loop:
BZ R1, finish
ADDI R1, -1
JMP loop
finish:
HALT
```

`BZ` provides the exit condition and `JMP` repeats the loop. I do not support `CALL`/`RET` because none of the required four programs needs a subroutine. If procedures were added later, a return-address mechanism would be necessary.

The remaining original target `abs_value` can use the signed-negative branch, assuming input/output are R1:

```asm
BN R1, negative
JMP finish
negative:
LHI R0, 0
SUB R1, R0, R1
finish:
HALT
```

For the signed value **−2048**, the mathematical absolute value +2048 is not representable in 12-bit signed data. With my defined 12-bit wraparound arithmetic, negating −2048 still produces −2048. This is an overflow limitation, not a correct positive absolute value; the program can guarantee the mathematical result only for inputs −2047 through +2047 unless I add an overflow mechanism or special-case rule.

### Experiment (Constraint Change)

**What changed:** Replace my register-tested branch mechanism with an alternative that uses ALU flags.

**What I expected:** Branch instructions might be shorter, but I would have to track flags produced by earlier instructions.

**What actually happened:** I could replace `BZ R1, finish` with a hypothetical pair like `CMPZ R1` followed by `BZ finish`, where `CMPZ` sets a zero flag and `BZ` checks it. This is not part of my final opcode table; it is only for the experiment. The changed version uses an extra instruction and introduces flag state that other arithmetic instructions could overwrite.

**My interpretation:** Direct register tests make the condition clear in the branch itself. Flag-based control may save operand bits, but it also creates hidden dependencies between instructions.

### Comprehension Questions

1. A loop needs a backward branch or jump to execute its body repeatedly rather than always moving to a later instruction.
2. A branch depends on a test such as zero or less-than, while `JMP` changes the PC unconditionally.
3. A call needs a saved return address so execution can return to the instruction after the call. This can be stored in a link register or on a stack.

---

## Mission 07 · The Assembler

**Date completed:** December 18, 2026

### Deliverables

1. Assembly syntax:

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | Uppercase mnemonic followed by operands | `ADD R3, R1, R2` |
| Registers | `R0` through `R3` | `R1` |
| Immediates | Decimal integer; signed values allowed where format supports them | `ADDI R1, -1` |
| Labels | Name followed by colon | `loop:` |
| Comments | Start with `#` | `# decrease counter` |

2. The `.word` directive stores one 12-bit data value at the current assembly location. Unlike an instruction mnemonic, it does not tell the CPU to perform an operation.

3. My assembler uses two passes. In pass 1, it reads the program and records the address of every label. In pass 2, it encodes each instruction and uses those addresses to calculate offsets for branches and jumps. It reports an assembly error for a mnemonic outside my opcode table.

4. Forward reference:

```asm
# Assume the first instruction is at address 100.
JMP finish       # address 100
ADDI R1, 1      # address 101
finish:
HALT            # address 102
```

`finish` is at address 102. The jump's PC-relative offset is `102 - (100 + 1) = +1`, so `JMP finish` assembles to `1010 0000 0001` (`0xA01`).

### Experiment (Constraint Change)

**What changed:** My assembler becomes one-pass.

**What I expected:** If the assembler reaches a jump before the target label, it may not know the destination address and could report an error.

**What actually happened:** In the example above, `finish` appears after `JMP finish`, so the assembler does not know its address when it first reads the jump. A simple one-pass assembler cannot immediately encode the correct offset.

**My interpretation:** A one-pass assembler would need to keep an unresolved reference and go back to fill in the correct offset after it finds the label. This is called backpatching.

### Comprehension Questions

1. A two-pass assembler is useful because some instructions reference labels that appear later. The first pass records the labels and their addresses, and the second pass converts instructions into machine code and calculates the correct offsets.
2. A mnemonic is a human-readable name for an operation, such as `ADDI`. A data directive tells the assembler how to place data in memory, such as `.word 25`.
3. If an assembler encounters a mnemonic outside my instruction set, it should report an assembly error so the programmer can correct the instruction.

---

## Mission 08 · Validation

**Date completed:** December 18, 2026
**Final checkpoint passed:** Yes (countdown hand-assembly and trace)

### Deliverables

1. My chosen target program is `countdown`:

```asm
LHI R1, 0
ADDI R1, 7
loop:
BZ R1, finish
ADDI R1, -1
JMP loop
finish:
HALT
```

2. Hand-assembled instructions:

| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| 0 | `LHI R1, 0` | `0011 0100 0000` | `0x340` |
| 1 | `ADDI R1, 7` | `0010 0100 0111` | `0x247` |
| 2 | `BZ R1, finish` | `0111 0100 0010` | `0x742` |
| 3 | `ADDI R1, -1` | `0010 0111 1111` | `0x27F` |
| 4 | `JMP loop` | `1010 1111 1101` | `0xAFD` |
| 5 | `HALT` | `1011 0000 0000` | `0xB00` |

The branch offset from address 2 is `5 - (2 + 1) = +2`. The backward jump offset from address 4 is `2 - (4 + 1) = -3` (8-bit two's complement `11111101`).

3. Hand-execution (PC shown is the address **before** execution):

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---:|---|---|---|---|
| 1 | 0 | `LHI R1, 0` | R1 = 0 | None | Next PC = 1 |
| 2 | 1 | `ADDI R1, 7` | R1 = 7 | None | Next PC = 2 |
| 3 | 2 | `BZ R1, finish` | None (R1 = 7) | None | Not taken; next PC = 3 |
| 4 | 3 | `ADDI R1, -1` | R1 = 6 | None | Next PC = 4 |
| 5 | 4 | `JMP loop` | None (R1 = 6) | None | Jump to PC = 2 |
| 6 | 2 | `BZ R1, finish` | None (R1 = 6) | None | Not taken; next PC = 3 |

4. Each iteration subtracts one from R1. Once R1 becomes 0, the branch at address 2 takes us to `HALT` at address 5. The expected final R1 value is 0, so the countdown behaves as intended.

### Consistency Checklist

- [x] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [x] Every register I used appears in my Mission 04 register table
- [x] Every addressing mode I used appears in my Mission 05 table
- [x] Every branch condition I used appears in my Mission 06 table
- [x] My hand-assembled binary matches my Mission 03 format diagrams
- [x] The hand-execution reaches the correct answer for the chosen countdown example

### Experiment (Final Constraint Change)

**What changed:** The instructor added `count_ones(x)`, which counts the 1 bits in a 12-bit value.

**What I expected:** I thought I would need a way to shift bits to check them one at a time.

**What actually happened:** My ISA does not include `SHR`, which would make checking bit positions easier. I initially thought this meant I needed to add another opcode. But the count can still be worked out with my existing comparisons, subtraction, branches, and arithmetic by checking the powers of two. It would just take more instructions. With signed 12-bit values, the highest bit also needs special handling because it is the sign bit.

**My interpretation:** I learned that an ISA does not need a specialized instruction for every possible problem. However, adding instructions such as `SHR` can make some programs simpler. New requirements can reveal where an ISA is inefficient even when a task is still possible.

### Comprehension Questions

1. The `count_ones(x)` program was the most difficult because I did not expect to need an instruction to count 1 bits until the final constraint appeared. I had already designed my ISA without instructions for directly checking individual bits, so it was more complicated to implement.
2. Based on my experience, I would leave room for additional opcodes. Registers are important because they hold data, but having more registers does not help much if you lack useful operations. My original design does reserve four unused opcodes, so I would think more carefully about how to use those for future instructions.
3. My M-12 is not technically Turing complete because it has a limited amount of memory. Every physical computer also has memory limitations, so Turing completeness describes a theoretical computational model, not unlimited RAM in a real machine. My M-12 can still do many operations with arithmetic, loops, and branches. I also learned that lacking a specialized instruction does not always make a task impossible; sometimes it takes more steps.

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

### My Response

The most important decision I would reconsider was choosing which opcodes and instructions to include in my M-12 architecture. I was able to work within the requirement of 12-bit instructions, and I found that four registers were enough to accomplish the original tasks. However, choosing the right instructions was more difficult. There were many possible instructions available, but I had to decide which ones would give me the easiest path to solving the problems. The hardest part was not knowing what additional problems might come up later. I wanted to make sure I had a good toolbox of instructions that could handle different situations without having to redesign my architecture. When the count_ones problem was introduced, I realized that some instructions would make certain tasks much easier, even though I could still accomplish them using other methods. This experience helped me understand why real instruction sets involve so many trade-offs. Designers have to balance the instructions they include with the limitations of the architecture and anticipate what programmers may need in the future.

### Prompt 2: From Lecture to Design

### My Response

When I first started learning MIPS, one of the things that gave me the most difficulty was understanding the source and destination of an instruction. I would sometimes get confused about where the information was coming from and where it was going, especially when working with load word and store word. I also spent many hours trying to understand pipeline stages and when a register would be available for the next instruction. Another challenge was converting between binary, hexadecimal, and decimal, which took a lot of practice. However, while working on this project, I started to see how everything came together. Designing my own instruction set helped me understand the flow of information much better. I also realized how important it was to choose instruction formats and operations that would work together. Because I had spent so much time studying MIPS, I decided to keep my M-12 instruction set familiar. For example, I chose LW and SW instead of LD and ST because I was already comfortable with that terminology. This project helped me take what I learned in class and apply it to designing something of my own.

### Prompt 3: The Honest Limitation

### My Response

I would feel fairly comfortable having someone build and run my M-12 architecture as long as the instructions were fundamentally sound. We discussed how different hardware can be designed internally in different ways, which can affect things such as speed and overall performance. Those are things that I would not have complete control over when designing the instruction set. However, I also understand that testing the architecture on actual hardware or in a simulator could reveal problems that I did not notice on paper, such as timing issues or instructions not executing exactly as expected. Another thing that was important to me was making sure the instructions were familiar and understandable. That is one reason I chose terminology similar to MIPS. I wanted someone else who might work with my architecture to understand how it operates without having to figure out a completely unfamiliar system. I believe keeping things consistent and following established programming conventions is important because someone else may eventually need to maintain or build upon your work.

**Reflection word count (three answers): 532 words.**

---

## Submission Checklist

Before submitting, confirm:

- [x] All eight mission sections populated
- [x] Every mission has its required tables or text-based bit-field diagrams
- [x] Every mission has a documented constraint-change experiment
- [x] Every mission's comprehension questions are answered in my own words
- [x] Mission 08 hand-assembly and hand-execution tables are complete
- [x] The Consistency Checklist in Mission 08 is checked
- [x] Final reflection is 400–700 words in complete prose
- [ ] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."
