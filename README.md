# NEURON-X

**Verified 32-Bit RISC-V Processor**

NEURON-X is a computer architecture project to design, implement, verify, and
eventually demonstrate a 32-bit RISC-V processor. The intended progression is
from an architectural specification to synthesizable RTL, simulation and
verification, and then FPGA implementation.

“Verified” is part of the project identity and goal; it does not claim that a
processor or verification result already exists.

> **Current status: planning and documentation phase.** This repository does
> not yet contain an RTL implementation, implemented verification environment,
> or hardware implementation. All technical features below describe plans,
> not completed or verified behavior.

## Goals and planned features

- Define a clear and testable baseline processor specification.
- Use RV32I as the architectural target while approving and documenting the
  exact supported instruction subset and execution-environment boundary.
- Develop an in-order, five-stage pipeline: IF, ID, EX, MEM, and WB.
- Use SystemVerilog for synthesizable RTL.
- Address data and control hazards through forwarding, pipeline stalls, and
  control-hazard handling.
- Build directed, unit, and integration verification with architectural checks
  against expected instruction behavior.
- Eventually implement the design on an FPGA; the board and device are not yet
  selected.

The baseline is an integer processor. Caches, an MMU, branch prediction,
interrupts, privileged architecture, peripherals, and additional ISA extensions
are outside the initial scope. They must not be treated as baseline features;
any future addition requires an explicit scope decision.

## Architecture overview

The planned processor moves instructions through fetch (IF), decode/register
read (ID), execute/address calculation (EX), memory access (MEM), and
write-back (WB). The datapath will include a program counter, instruction
decode and immediate generation, a register file, an ALU, control logic, and a
load/store interface. Pipeline state and hazard handling will coordinate
instruction flow. Details and open design decisions are recorded in the
[architecture specification](Documentation/ARCHITECTURE.md).

## Repository structure

| Path | Purpose |
| --- | --- |
| `README.md` | Project overview and current status |
| `Documentation/` | Architecture, requirements, verification, toolchain, and change history |
| `RTL/` | Reserved for future RTL work; no implementation is currently present |
| `Verification/` | Reserved for future verification work; no implementation is currently present |
| `Simulation/` | Reserved for future simulation work; no implementation is currently present |
| `Constraints/` | Reserved for future implementation constraints; no constraints are currently present |
| `FPGA/` | Reserved for future FPGA work; no hardware implementation is currently present |
| `Scripts/` | Reserved for future project scripts; no project scripts are currently present |

## Development phases

1. **Planning and specification (current):** establish scope, requirements,
   architecture decisions, verification approach, and tool selection criteria.
2. **RTL design and implementation (planned):** resolve specification
   questions and develop synthesizable SystemVerilog.
3. **Unit and integration verification (planned):** implement tests, compare
   behavior with architectural expectations, and maintain a regression.
4. **Synthesis and FPGA implementation (planned):** select a board/device and
   toolchain, then evaluate implementation results without assuming targets in
   advance.
5. **Demonstration and refinement (planned):** demonstrate verified behavior
   and document any approved extensions.

No later phase is currently reported as implemented or verified.

## Verification objective

Planned verification will be layered: directed instruction tests and unit
tests will check individual behavior; integration tests will exercise
instruction sequences and pipeline interactions; architectural checks will
compare observed results with independently specified expected behavior.
Hazard, reset, and regression coverage are planned. Tests must have explicit
pass/fail criteria and requirement traceability. The initial test inventory is
entirely **Not Run**; see the [verification plan](Documentation/TESTING.md).

## Documentation

- [Planned architecture](Documentation/ARCHITECTURE.md)
- [Functional and non-functional requirements](Documentation/REQUIREMENTS.md)
- [Verification strategy and test case inventory](Documentation/TESTING.md)
- [Toolchain categories, options, and open selections](Documentation/TOOLCHAIN.md)
- [Project change history](Documentation/CHANGELOG.md)

## Current status and decisions

The repository is in the planning/documentation phase. The exact reset address
and reset policy, memory interface and alignment behavior, instruction encoding
and unsupported-instruction behavior at the system boundary, RV32I compliance
boundary (including FENCE, ECALL, EBREAK, and their execution-environment
semantics), microarchitectural timing details, FPGA board/device, and final
toolchain remain to be decided.
See [ARCHITECTURE.md](Documentation/ARCHITECTURE.md) and
[TOOLCHAIN.md](Documentation/TOOLCHAIN.md) for the decision records.