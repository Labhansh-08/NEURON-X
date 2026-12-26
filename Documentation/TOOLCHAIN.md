# NEURON-X Toolchain Plan

**Status:** No tools or hardware are confirmed as selected or installed for
this project. The entries below describe required tool categories and
candidate options only.

## Planned tool categories

| Category | Planned use | Candidate options or notes |
| --- | --- | --- |
| SystemVerilog editor | Edit and navigate SystemVerilog and project documentation | Select an editor with usable SystemVerilog support; no editor is selected |
| Simulator | Run unit, directed, and integration simulations | Verilator and Icarus Verilog are candidate options, not confirmed installations or final selections |
| Waveform viewer | Inspect simulation traces during debug | GTKWave is a candidate option, not a confirmed installation or final selection |
| Lint/static checks | Detect syntax, style, and synthesizability issues early | Select a tool compatible with the chosen SystemVerilog subset and simulator/synthesis flow |
| Synthesis | Check synthesizable RTL and produce a mapped design | Select after the FPGA family and implementation flow are decided |
| FPGA implementation | Place, route, and program the eventual target | AMD Vivado is a candidate option for applicable AMD FPGA targets only; it is not selected and no board/device is claimed |
| Version control | Track source, documentation, requirements, and verification changes | Git is the planned version-control system |
| Optional automated regression | Run repeatable checks and retain outcomes | A local runner or CI workflow may be selected later; no project automation currently exists |

## Selection criteria

Tool selection should consider:

- Support for the SystemVerilog language features and coding style actually
  adopted.
- Compatibility between simulator, lint, synthesis, and FPGA implementation
  flows.
- Ability to reproduce test results and report actionable diagnostics.
- Availability, licensing, supported platforms, and suitability for the
  project's learning and demonstration goals.
- Ease of maintaining a documented, repeatable setup without assuming a
  particular machine.
- Support for useful waveform/debug output and automated regression where
  needed.

No version requirements should be added until a tool is selected and validated
against the design.

## Unresolved decisions

1. Which editor and SystemVerilog language subset will be used?
2. Which simulator and waveform viewer best fit the planned testbench?
3. Which lint/static checker will be used, and which findings are blocking?
4. Which FPGA board, device, and corresponding synthesis/implementation flow
   will be selected?
5. Will regression be run locally, in CI, or both, and how will tool versions
   and results be recorded?
6. What memory model and simulator features are required by the approved
   interface?

Until resolved, candidate names are suggestions only. This document does not
claim that any tool is installed, licensed, or selected, or that FPGA hardware
is owned.