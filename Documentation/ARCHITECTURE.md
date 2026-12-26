# NEURON-X Architecture

**Status:** Planned specification; no RTL or verified implementation exists.

This document records the intended baseline and distinguishes requirements
inherited from the selected ISA from proposed microarchitectural choices.
Requirements are identified in [REQUIREMENTS.md](REQUIREMENTS.md); verification
planning is in [TESTING.md](TESTING.md).

## 1. Scope and terminology

The planned architectural target is the RISC-V RV32I base integer instruction
set, with 32-bit integer registers and 32-bit instructions. Targeting RV32I does
not by itself establish that the project will implement or claim full RV32I
compliance. Until the exact instruction set and execution environment are
approved, the implementation scope may be a documented RV32I-derived subset.
The processor is intended to be in-order with five stages: IF (instruction
fetch), ID (instruction decode and register read), EX (execution and address
calculation), MEM (data-memory access), and WB (register write-back).

RV32I architectural behavior is the source of truth for instruction results and
architecturally visible state. Pipeline organization and hazard mechanisms are
microarchitectural choices. This document does not define RTL interfaces,
signal names, a bus protocol, cycle timings, or a specific FPGA.

The initial scope is a baseline integer processor. Caches, MMU, branch
prediction, interrupts, privileged architecture, peripherals, and ISA
extensions are explicitly excluded unless separately approved as future
extensions. Excluding privileged architecture does not automatically remove
base-ISA instructions such as FENCE, ECALL, and EBREAK. Full RV32I compliance
requires addressing all base instructions, including those instructions in
the context of a defined execution environment (EEI). The exact compliance
boundary and handling of unsupported encodings are Open decisions; no full
compliance claim is made.

## 2. Architectural requirements versus proposed choices

| Topic | Architectural requirement | Proposed microarchitectural choice |
| --- | --- | --- |
| ISA | Implement the agreed RV32I instruction behavior and architectural state | Single in-order pipeline |
| Instruction order | Results and control flow must match sequential architectural execution | IF, ID, EX, MEM, WB stages |
| Integer registers | RV32I register semantics, including a constant-zero `x0` | Register file read in ID and write-back in WB |
| Arithmetic and logic | Results, comparisons, shifts, and signedness follow instruction semantics | ALU performs the corresponding operation in EX |
| Control flow | Branches and jumps produce the architecturally correct next instruction address | Resolve control flow in EX unless design review changes it |
| Loads/stores | Effective addresses, access widths, signedness, and destination/source behavior follow the agreed ISA and memory contract | Address generation in EX; data access in MEM |
| Hazards | Dependencies must not change architectural results | Forward available results; stall when forwarding is insufficient; suppress wrong-path work after a control-flow change |

The architectural requirements do not prescribe a particular cycle count,
register-file port implementation, branch resolution stage, or memory protocol.
The proposed choices above are subject to review before RTL work.

## 2.1 Instruction coverage and scope matrix

The status applies to every mnemonic in its row:

- **Planned**: proposed for the baseline instruction subset; not implemented,
  verified, or an approved compliance claim.
- **Open**: inclusion and/or the required execution-environment behavior
  needs an explicit decision.
- **Deferred**: outside the current baseline.

The 37 planned integer instructions below are candidates for an
RV32I-derived baseline. Their inclusion does not resolve the full compliance
boundary. Individual verification paths are listed in
[TESTING.md](TESTING.md).

| Instruction group | Instructions | Status |
| --- | --- | --- |
| Integer arithmetic | ADD, SUB, ADDI | Planned |
| Integer comparisons | SLT, SLTU, SLTI, SLTIU | Planned |
| Logical operations | AND, OR, XOR, ANDI, ORI, XORI | Planned |
| Shifts | SLL, SRL, SRA, SLLI, SRLI, SRAI | Planned |
| Loads | LB, LH, LW, LBU, LHU | Planned |
| Stores | SB, SH, SW | Planned |
| Conditional branches | BEQ, BNE, BLT, BGE, BLTU, BGEU | Planned |
| Jumps | JAL, JALR | Planned |
| Upper-immediate operations | LUI, AUIPC | Planned |
| Memory ordering | FENCE | Open |
| Environment call | ECALL | Open |
| Breakpoint | EBREAK | Open |
| Additional ISA extensions (for example, multiply/divide or compressed instructions) | Extension instructions | Deferred |

FENCE requires a defined memory-ordering contract. ECALL and EBREAK require
defined EEI behavior, including how the environment observes or handles them;
excluding privileged architecture alone does not settle that behavior. Each
remains a separately identified scope decision. No instruction in this matrix
is implemented or verified.

## 3. Planned datapath and components

### Program counter and instruction fetch (IF)

IF obtains the instruction at the current instruction address and advances the
address for sequential execution. A taken branch or jump redirects subsequent
fetches. The reset address, instruction-memory organization, and fetch behavior
when access is unavailable are unresolved.

### Instruction decode and register read (ID)

ID identifies the instruction class, extracts register indices and control
information, and requests source operands from the register file. Decode must
distinguish immediate and register operand forms and must not treat unsupported
encodings as valid instructions. The precise illegal/unsupported instruction
response is not yet specified.

### Immediate generation

The decode logic will reconstruct each supported immediate from the relevant
instruction fields, including the required sign or zero extension and bit
placement. The resulting value must match the RV32I instruction definition.
Immediate formats will be covered by directed tests before integration.

### Register file

The architectural register set contains `x0` through `x31`, each 32 bits wide.
Reads of `x0` must yield zero; writes to `x0` must not change its value. Writes
to other registers become visible according to architectural instruction
ordering. A two-read/one-write organization is a proposed implementation
choice, not an ISA requirement. Reset initialization of writable registers is
unresolved and must be specified without assuming a reset value for them.

### Execute stage and ALU (EX)

EX performs integer arithmetic and logical operations, comparisons, shifts,
effective-address calculation, and proposed branch/jump target evaluation.
Operations must honor the instruction's signed or unsigned interpretation.
The exact ALU organization and branch-resolution implementation are not fixed.

### Control unit and instruction control

Control logic translates a valid decoded instruction into the actions needed
across the stages: operand selection, ALU behavior, memory access, control-flow
selection, and register write-back. Control must prevent unintended state
updates for bubbles, flushed instructions, and unsupported encodings. Control
encoding and implementation are intentionally unspecified.

### Load/store interface (MEM)

Loads and stores use an effective address calculated from the base register
and immediate. The memory operation must use the access width and signedness
required by the instruction and return or write the correct byte lanes. The
external interface, memory latency, alignment behavior, and behavior on
misaligned or faulting accesses are unresolved. Do not assume caches or a
particular bus protocol.

### Write-back (WB)

WB selects the architecturally correct result for a destination register,
which may originate from an ALU operation, a load, or a link result. Writes to
`x0` are suppressed. The selected result must be committed in program order.

## 4. Pipeline state and hazard handling

Pipeline registers are planned between IF/ID, ID/EX, EX/MEM, and MEM/WB to carry
instruction information, operands, control, and intermediate results. Their
contents, reset values, and exact stage timing will be decided during RTL
design. A bubble must not cause an architectural write or memory side effect.

### Data hazards and forwarding

The design must preserve sequential architectural behavior when instructions
depend on earlier results. Forwarding is planned for results available from
later pipeline stages. A stall is required when a needed value is not yet
available for forwarding, such as a dependency on a value returned by a
load. The forwarding paths, comparisons, and exact stall duration remain
design details to be confirmed. Hazard tests are defined in [TESTING.md](TESTING.md).

### Control hazards and flushes

Branches and jumps may change the fetch address. The proposed design resolves
control flow in EX and discards younger instructions fetched along the
wrong path. The exact number of flushed instructions depends on the final
stage timing. Flushed instructions must not write registers or memory. Branch
prediction is outside the baseline.

### Stalls

A stall holds the state needed to preserve an instruction and prevents younger
work from advancing incorrectly. Control must insert a bubble where needed
without duplicating an instruction or allowing it to produce side effects more
than once. The exact stall protocol is not an RTL interface specification.

## 5. Branches, jumps, and next-address behavior

Conditional branches compare the operands according to the instruction's
signed or unsigned condition and redirect only when the condition is true.
Unconditional jumps redirect control flow and produce any architecturally
required link value. Immediate reconstruction and target alignment must follow
the ISA definition. The precise resolution stage is a proposed choice; the
architectural target and link behavior are requirements.

## 6. Reset behavior

Reset must place the processor in a deterministic starting condition, clear
pipeline activity, and prevent stale instructions from causing side effects.
The reset address and whether/how architectural registers and memories are
initialized remain open decisions. The reset type, polarity, and
synchronous/asynchronous behavior are also not selected. Reset requirements
must be made concrete before implementation and verified as described in
[REQUIREMENTS.md](REQUIREMENTS.md) and [TESTING.md](TESTING.md).

## 7. Design boundaries and unresolved decisions

The baseline does not include caches, MMU, branch prediction, interrupts,
privileged architecture, peripherals, or extensions such as compressed or
multiply/divide instructions. These are deferred and are not implied by the
planned RV32I baseline.

Decisions to resolve and record before the affected implementation or tests:

1. Reset address, reset style, and initialization guarantees.
2. Exact RV32I compliance boundary: approve or exclude each base instruction,
   including FENCE, ECALL, and EBREAK, and define the EEI behavior needed for
   any compliance claim. A documented subset must not be presented as full
   RV32I compliance.
3. Treatment of illegal and unsupported encodings.
4. Instruction and data memory interface, latency assumptions, access
   alignment, and misaligned/fault behavior.
5. Exact branch-resolution stage, pipeline register contents, and
   forwarding/stall timing.
6. Verification reference model and executable test format.
7. FPGA board/device and selected editor, simulator, lint, synthesis, and
   implementation tools.

Decisions must preserve the stated scope or be explicitly approved as scope
changes. See [TOOLCHAIN.md](TOOLCHAIN.md) for tool selection questions.