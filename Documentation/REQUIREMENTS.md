# NEURON-X Requirements

**Status convention:** `Planned` means accepted for the intended baseline but
not implemented; `Implemented` means present in RTL or verification code;
`Verified` means the defined verification evidence has passed; `Deferred`
means intentionally outside the current baseline; `Open` means a decision is
needed before implementation. Requirements in this initial document are
`Planned` unless marked otherwise. No requirement is currently reported as
implemented or verified.

Each requirement has a unique ID, rationale, and intended verification method.
Test case IDs referenced here are defined in [TESTING.md](TESTING.md). Unresolved
contract details are called out rather than assigned invented values.

## Functional requirements

| ID | Requirement | Rationale | Verification method | Status |
| --- | --- | --- | --- | --- |
| FR-001 | The project shall identify and document the exact baseline instruction set and execution-environment boundary before claiming RV32I compliance. A documented RV32I-derived subset shall not be described as full RV32I compliance; full compliance requires addressing every RV32I base instruction, including FENCE, ECALL, and EBREAK in a defined execution environment. | Prevents conflating an ISA target with full compliance or assuming that excluding privileged architecture removes base instructions. | Review the approved instruction matrix and EEI decisions; verify instruction behavior and unsupported encodings using TC-ISA-001 through TC-ISA-005 and the individual TC-INSN cases. | Open |
| FR-002 | The processor shall maintain 32-bit architectural integer registers `x0` through `x31`; reads of `x0` shall return zero and writes to `x0` shall have no effect. | Enforces the RV32I register model. | Register read/write tests, including attempted writes to `x0`; TC-REG-001, TC-REG-002. | Planned |
| FR-003 | Each approved integer arithmetic or upper-immediate instruction shall produce its architecturally defined 32-bit result. | Arithmetic and upper-immediate operations are core processor functions and must be checkable per instruction. | Individual instruction checks plus arithmetic boundary tests; TC-INSN-001 through TC-INSN-003 and TC-INSN-036 through TC-INSN-037, TC-ALU-001. | Planned |
| FR-004 | Each approved logical, shift, and comparison instruction shall produce its architecturally defined result, including required signed/unsigned distinctions. | Covers each ALU instruction and edge semantics, rather than relying only on category-level tests. | Individual instruction checks plus operation and signedness tests; TC-INSN-004 through TC-INSN-019, TC-ALU-002, TC-ALU-003. | Planned |
| FR-005 | Each approved conditional branch shall select the architecturally correct target or sequential path; each approved jump shall redirect control flow and produce the architecturally required link result. | Defines control-flow correctness per instruction. | Individual branch and jump checks plus taken/not-taken and target/link tests; TC-INSN-028 through TC-INSN-035, TC-CFLOW-001, TC-CFLOW-002. | Planned |
| FR-006 | Each approved load and store shall calculate the correct effective address and honor the instruction's access width, signedness, source, and destination semantics under the agreed memory contract. | Ensures every data-memory instruction matches architectural behavior. | Individual instruction checks and memory tests after memory-contract approval; TC-INSN-020 through TC-INSN-027, TC-MEM-001, TC-MEM-002. | Open |
| FR-007 | Pipeline execution shall preserve the same architecturally visible results and instruction order as the agreed sequential execution model. | A pipeline must not change ISA-visible behavior. | Integration programs compared against an architectural reference; TC-INT-001. | Planned |
| FR-008 | Data dependencies shall be handled using forwarding and/or stalls so that each consumer observes the correct older producer's value. | Prevents read-after-write hazards from corrupting results. | Directed adjacent-dependency and load-use hazard tests; TC-HAZ-001, TC-HAZ-002. | Planned |
| FR-009 | Control-flow changes shall prevent wrong-path instructions from causing register or memory side effects. | Ensures branches and jumps safely interact with the pipeline. | Branch/jump tests place observable side effects on wrong paths and check they do not occur; TC-HAZ-003. | Planned |
| FR-010 | Reset shall establish the specified deterministic processor start state, clear in-flight pipeline activity, and prevent pre-reset work from causing post-reset side effects. Reset address and register initialization behavior shall be specified before implementation. | Makes startup and reset behavior reproducible and safe. | Reset-at-start and reset-with-in-flight-work tests against the approved reset contract; TC-RST-001, TC-RST-002. | Open |
| FR-011 | Pipeline bubbles, stalls, and flushed instructions shall not cause unintended register writes or memory operations, nor duplicate a committed instruction's side effects. | Prevents control sequencing from introducing architectural effects. | Side-effect monitoring during directed stall/flush sequences; TC-HAZ-004. | Planned |

## Non-functional requirements

| ID | Requirement | Rationale | Verification method | Status |
| --- | --- | --- | --- | --- |
| NFR-001 | RTL shall use synthesizable SystemVerilog constructs supported by the selected implementation flow; simulation-only constructs shall remain outside synthesizable design logic. | Keeps the design suitable for eventual FPGA implementation. | Lint/static checks and synthesis elaboration with the selected tools; TC-RTL-001. | Open |
| NFR-002 | Given the same defined initial state and test inputs, verification shall produce deterministic expected outcomes and pass/fail results. | Reproducibility is necessary for trustworthy debugging and regression. | Repeat selected tests with fixed inputs and compare outcomes and architectural traces; TC-VER-001. | Planned |
| NFR-003 | Every verification case shall have explicit expected behavior, pass/fail criteria, a unique ID, and traceability to one or more requirements. Every instruction in the approved baseline shall also have an individual expected-behavior check and separately reportable result; category-level results alone are insufficient. | Makes verification auditable and ensures an aggregate category result cannot hide an untested instruction. | Review per-instruction cases against the approved architecture matrix and traceability; TC-VER-002, TC-ISA-001, and TC-INSN-001 through TC-INSN-037. | Planned |
| NFR-004 | The project shall document architectural scope, unresolved decisions, implementation status, and verification status without presenting plans as completed work. | Prevents unsupported claims and guides future contributors. | Documentation review against repository state and the status convention; TC-DOC-001. | Planned |
| NFR-005 | RTL and verification code, when added, shall be organized so that instruction behavior, pipeline control, and tests can be reviewed and maintained independently where practical. | Supports clear reviews and future changes without unnecessary coupling. | Design and testbench review against the approved architecture and repository conventions; TC-MAINT-001. | Planned |
| NFR-006 | The project shall not adopt performance, area, power, clock-frequency, or FPGA-device acceptance targets without documented rationale and approval. | Avoids fabricated or arbitrary targets at the planning stage. | Review approved requirements and implementation reports for justified targets before claiming compliance; TC-DOC-001. | Planned |

## Deferred scope

The following are excluded from the initial baseline unless explicitly approved
as future extensions: caches, MMU, branch prediction, interrupts, privileged
architecture, peripherals, and additional ISA extensions. These exclusions
must not be interpreted as implemented features or requirements.