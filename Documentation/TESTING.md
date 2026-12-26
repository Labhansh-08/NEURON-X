# NEURON-X Verification Plan

**Status:** Planned only. No testbench, executable tests, or verification
results currently exist. Every defined test case below is **Not Run**. The
instruction scope statuses in the coverage matrix are not test results.

This plan defines how the future implementation will be checked against the
requirements in [REQUIREMENTS.md](REQUIREMENTS.md) and the architecture in
[ARCHITECTURE.md](ARCHITECTURE.md). Test cases reference only valid requirement
IDs. Their listed status must remain `Not Run` until executable evidence is
available and recorded.

## Verification strategy and levels

1. **Specification review:** resolve requirements and verify consistency of
   architectural behavior, test expectations, and open decisions.
2. **Unit tests:** exercise decode/immediate generation, register behavior,
   ALU operations, and control decisions independently where the eventual
   implementation permits.
3. **Directed instruction tests:** check each approved instruction class and
   its defined corner cases with known initial state and expected results.
4. **Pipeline integration tests:** execute short instruction sequences and
   compare architectural state with an independent expected model.
5. **Hazard and reset tests:** exercise forwarding, stalls, control-flow
   flushes, side-effect suppression, and reset conditions.
6. **Regression:** run the complete approved test set after changes and retain
   case-level outcomes, tool/configuration information, and failure evidence.
7. **Static and implementation checks:** apply the selected lint and synthesis
   flow; these complement simulation and do not replace architectural tests.

The reference model, test program representation, simulator, and exact memory
contract are open decisions. A reference model must be independent enough to
avoid simply duplicating the implementation's logic.

## Testbench approach

The planned environment will provide a controllable clock/reset, a means to
present instructions and service data-memory operations according to the
approved interface contract, and observation of architectural state or
equivalent externally visible behavior. It will compare results with explicit
expected values or an independent architectural model. Internal signals may be
used for diagnosis, but pass/fail criteria should be based on specified
behavior rather than undocumented implementation details.

Every test shall declare its setup, instruction sequence or stimulus,
expected result, timeout/termination condition when applicable, requirements
covered, and status. Avoid undefined behavior until the architecture and memory
contracts specify it. Tests depending on open decisions are not ready to run.

## Test categories and case inventory

| Test ID | Category | Definition and expected result | Requirement traceability | Status |
| --- | --- | --- | --- | --- |
| TC-ISA-001 | Instruction behavior | Run the individual instruction cases in the instruction coverage matrix. Each instruction has its own expected-behavior result; an aggregate suite result cannot replace per-instruction outcomes. | FR-001, FR-007, NFR-003 | Not Run |
| TC-ISA-002 | Instruction boundary | Present an encoding designated unsupported by the approved subset; observe the explicitly specified behavior and confirm no unintended state update. | FR-001 | Not Run |
| TC-ISA-003 | FENCE boundary | Confirm the approved subset documents whether FENCE is included; if included, check its required memory-ordering behavior, and if excluded, check the documented subset behavior. | FR-001 | Not Run |
| TC-ISA-004 | ECALL boundary | Confirm the approved subset documents whether ECALL is included and defines its EEI behavior; verify the specified behavior or documented subset handling. | FR-001 | Not Run |
| TC-ISA-005 | EBREAK boundary | Confirm the approved subset documents whether EBREAK is included and defines its EEI behavior; verify the specified behavior or documented subset handling. | FR-001 | Not Run |
| TC-REG-001 | Register file | Write and subsequently read representative writable registers; each read returns the most recently committed expected value. | FR-002 | Not Run |
| TC-REG-002 | Register file | Attempt to write a nonzero value to `x0`, then read `x0`; the observed value remains zero. | FR-002 | Not Run |
| TC-ALU-001 | Arithmetic | Exercise supported addition and subtraction forms with ordinary and boundary operands; results match 32-bit architectural arithmetic. | FR-003 | Not Run |
| TC-ALU-002 | Logic and shifts | Exercise supported bitwise and shift operations with patterns that distinguish operation and shift behavior; results match the ISA. | FR-004 | Not Run |
| TC-ALU-003 | Comparisons | Exercise signed and unsigned comparisons with values whose interpretations differ; branch/ALU comparison outcomes match the ISA. | FR-004 | Not Run |
| TC-CFLOW-001 | Conditional branches | Execute each approved branch condition in taken and not-taken cases; only the correct target or sequential path is observed. | FR-005 | Not Run |
| TC-CFLOW-002 | Jumps | Exercise each approved jump form; check the target and architecturally required link result. | FR-005 | Not Run |
| TC-MEM-001 | Loads | Read each approved load width using test data that distinguishes sign and zero extension; destination values match the approved memory contract. | FR-006 | Not Run |
| TC-MEM-002 | Stores | Execute each approved store width and verify the affected memory bytes and unaffected neighboring bytes. | FR-006 | Not Run |
| TC-INT-001 | Integration | Run a short mixed instruction sequence with dependent results and control flow; final architectural state matches the independent sequential expectation. | FR-007 | Not Run |
| TC-HAZ-001 | Data hazard | Place dependent ALU instructions close together so the consumer requires a forwarded result; the consumer uses the producer's value. | FR-008, FR-011 | Not Run |
| TC-HAZ-002 | Load-use hazard | Make an instruction consume a just-loaded value; the implementation waits or forwards as designed, and the consumer sees the loaded value exactly once. | FR-008, FR-011 | Not Run |
| TC-HAZ-003 | Control hazard | Arrange observable register or memory effects after a branch/jump on a wrong-path instruction; no wrong-path effect occurs. | FR-009, FR-011 | Not Run |
| TC-HAZ-004 | Stall and bubble | Cause a documented stall or bubble and monitor architectural side effects; no instruction is lost, duplicated, or spuriously committed. | FR-011 | Not Run |
| TC-RST-001 | Reset | Apply reset before execution; after the approved reset sequence, execution starts from the specified reset state and address. | FR-010 | Not Run |
| TC-RST-002 | Reset | Apply reset with instructions in flight; no pre-reset instruction causes a post-reset register or memory side effect. | FR-010, FR-011 | Not Run |
| TC-RTL-001 | Static/synthesis | Run lint/static checks and synthesis elaboration on synthesizable RTL; record diagnostics and confirm no unintended simulation-only logic is in the synthesis design. | NFR-001 | Not Run |
| TC-VER-001 | Determinism | Run a selected fixed-input test repeatedly from the same defined initial state; pass/fail outcome and architectural result are identical. | NFR-002 | Not Run |
| TC-VER-002 | Traceability | Review the inventory to confirm each test has a unique ID, explicit expected behavior, status, and valid requirement links. | NFR-003 | Not Run |
| TC-DOC-001 | Documentation | Review project documents against the repository and approved scope; implementation claims, target claims, and status labels are supported and consistent. | NFR-004, NFR-006 | Not Run |
| TC-MAINT-001 | Maintainability | Review RTL/test organization and test setup against approved project conventions once code exists; document review findings. | NFR-005 | Not Run |

## Individual instruction coverage matrix

Each planned instruction below has a distinct test-case ID and must receive an
independent result. The expected result will be derived from the approved ISA
semantics and test setup; no case has been executed. Category-level tests
listed above supplement, but do not replace, these individual cases.

| Instruction group | Instruction | Scope status | Test case | Verification focus | Requirement traceability | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Integer arithmetic | ADD | Planned | TC-INSN-001 | Register addition result and destination update | FR-003 | Not Run |
| Integer arithmetic | SUB | Planned | TC-INSN-002 | Register subtraction result and destination update | FR-003 | Not Run |
| Integer arithmetic | ADDI | Planned | TC-INSN-003 | Immediate addition and sign-extended operand behavior | FR-003 | Not Run |
| Logical operations | AND | Planned | TC-INSN-004 | Register bitwise AND | FR-004 | Not Run |
| Logical operations | OR | Planned | TC-INSN-005 | Register bitwise OR | FR-004 | Not Run |
| Logical operations | XOR | Planned | TC-INSN-006 | Register bitwise XOR | FR-004 | Not Run |
| Logical operations | ANDI | Planned | TC-INSN-007 | Immediate bitwise AND and immediate interpretation | FR-004 | Not Run |
| Logical operations | ORI | Planned | TC-INSN-008 | Immediate bitwise OR and immediate interpretation | FR-004 | Not Run |
| Logical operations | XORI | Planned | TC-INSN-009 | Immediate bitwise XOR and immediate interpretation | FR-004 | Not Run |
| Shifts | SLL | Planned | TC-INSN-010 | Register logical left shift | FR-004 | Not Run |
| Shifts | SRL | Planned | TC-INSN-011 | Register logical right shift | FR-004 | Not Run |
| Shifts | SRA | Planned | TC-INSN-012 | Register arithmetic right shift | FR-004 | Not Run |
| Shifts | SLLI | Planned | TC-INSN-013 | Immediate logical left shift | FR-004 | Not Run |
| Shifts | SRLI | Planned | TC-INSN-014 | Immediate logical right shift | FR-004 | Not Run |
| Shifts | SRAI | Planned | TC-INSN-015 | Immediate arithmetic right shift | FR-004 | Not Run |
| Comparisons | SLT | Planned | TC-INSN-016 | Register signed less-than result | FR-004 | Not Run |
| Comparisons | SLTU | Planned | TC-INSN-017 | Register unsigned less-than result | FR-004 | Not Run |
| Comparisons | SLTI | Planned | TC-INSN-018 | Immediate signed less-than result | FR-004 | Not Run |
| Comparisons | SLTIU | Planned | TC-INSN-019 | Immediate unsigned less-than result | FR-004 | Not Run |
| Loads | LB | Planned | TC-INSN-020 | Byte load with sign extension | FR-006 | Not Run |
| Loads | LH | Planned | TC-INSN-021 | Halfword load with sign extension | FR-006 | Not Run |
| Loads | LW | Planned | TC-INSN-022 | Word load | FR-006 | Not Run |
| Loads | LBU | Planned | TC-INSN-023 | Byte load with zero extension | FR-006 | Not Run |
| Loads | LHU | Planned | TC-INSN-024 | Halfword load with zero extension | FR-006 | Not Run |
| Stores | SB | Planned | TC-INSN-025 | Store byte and check unaffected neighboring bytes | FR-006 | Not Run |
| Stores | SH | Planned | TC-INSN-026 | Store halfword and check unaffected neighboring bytes | FR-006 | Not Run |
| Stores | SW | Planned | TC-INSN-027 | Store word and check the affected memory bytes | FR-006 | Not Run |
| Conditional branches | BEQ | Planned | TC-INSN-028 | Equal comparison, taken and not-taken outcomes | FR-005 | Not Run |
| Conditional branches | BNE | Planned | TC-INSN-029 | Not-equal comparison, taken and not-taken outcomes | FR-005 | Not Run |
| Conditional branches | BLT | Planned | TC-INSN-030 | Signed less-than branch outcomes | FR-005 | Not Run |
| Conditional branches | BGE | Planned | TC-INSN-031 | Signed greater-or-equal branch outcomes | FR-005 | Not Run |
| Conditional branches | BLTU | Planned | TC-INSN-032 | Unsigned less-than branch outcomes | FR-005 | Not Run |
| Conditional branches | BGEU | Planned | TC-INSN-033 | Unsigned greater-or-equal branch outcomes | FR-005 | Not Run |
| Jumps | JAL | Planned | TC-INSN-034 | Jump target and link result | FR-005 | Not Run |
| Jumps | JALR | Planned | TC-INSN-035 | Indirect jump target and link result | FR-005 | Not Run |
| Upper-immediate operations | LUI | Planned | TC-INSN-036 | Upper-immediate value formation | FR-003 | Not Run |
| Upper-immediate operations | AUIPC | Planned | TC-INSN-037 | PC-relative upper-immediate result | FR-003 | Not Run |
| Memory ordering | FENCE | Open | TC-ISA-003 | Resolve memory-ordering contract; verify if included or documented as outside the subset | FR-001 | Not Run |
| Environment call | ECALL | Open | TC-ISA-004 | Resolve EEI behavior; verify if included or documented as outside the subset | FR-001 | Not Run |
| Breakpoint | EBREAK | Open | TC-ISA-005 | Resolve EEI behavior; verify if included or documented as outside the subset | FR-001 | Not Run |

## Directed tests and integration coverage

Directed tests will cover the approved instruction forms, immediate formats,
register zero behavior, signed and unsigned operations, branch outcomes, jump
targets and link values, and load/store widths. Operand selection should
include values that distinguish common boundary behaviors without assuming
undefined cases.

Integration sequences will combine instruction classes and dependencies,
including a producer-consumer pair, load-use dependency, taken and
not-taken control flow, and memory operations. Expected results must be
calculated independently from the DUT. Exact programs and expected traces will
be added when an executable verification environment is designed.

Hazard tests shall check both correctness and absence of duplicate side
effects. Reset tests shall be finalized only after the reset contract is
approved. Tests for misaligned accesses, faults, or unsupported system
instructions must wait for the relevant architecture decisions.

## Pass/fail criteria and regression

A test passes only when all declared expected architectural results and
side-effect checks match, no unexpected error occurs, and its defined
completion condition is reached. A test fails on any mismatch, unexpected
side effect, timeout, or unexplained simulator/static-check error. Tool errors
must not be reported as successful tests.

Regression status is derived from individual case outcomes; skipped or
decision-blocked cases are not passes. Record the revision, selected tools and
configuration, test IDs and outcomes, and concise failure evidence with each
future run. Do not claim a regression passed unless its complete required case
set ran and passed.

## Traceability

Requirement-to-test links are listed in each requirement row in
[REQUIREMENTS.md](REQUIREMENTS.md) and in the test inventory above. The test
IDs are unique within the project. Every instruction marked Planned in
[ARCHITECTURE.md](ARCHITECTURE.md) maps to an individual TC-INSN case; the
Open FENCE, ECALL, and EBREAK decisions map individually to TC-ISA-003,
TC-ISA-004, and TC-ISA-005 pending resolution.
Any future requirement or case addition must update both sides of the
traceability relation.