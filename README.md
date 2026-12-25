# Golden RTL — 2×2 Systolic Array

**Digital VLSI design · 180 nm · RTL-to-routed core**

![Golden RTL conceptual architecture](docs/assets/architecture.svg)

A compact 2×2 systolic matrix-compute core with an activity-aware clock-control subsystem. The project investigates functional correctness, coherent parallel outputs and physical-design closure. The original parallel interface is the baseline for a separate serialized-interface study.

## Highlights

| Metric | Recorded result |
| :--- | ---: |
| Technology | SCL180 (180 nm) |
| Target clock | 50 MHz |
| Core signal bits | 170 |
| Routed instances | 3,060 |
| RTL checks | 474 |
| Matrices verified | 463 |
| RTL errors | 0 |
| Routed setup WNS | +6.372 ns |
| Routed hold WNS | +0.010 ns |

The 170 signal bits describe the **core interface**, not physical package pins. The timing numbers are lab estimates at the configured target clock, not silicon measurements or frequency limits.

## Physical implementation

![Normalized placement-density view of the Golden RTL routed implementation](docs/assets/placement-density.svg)

The image is derived from the final routed core GDS as a coarse, quantized placement-density view. It intentionally excludes exact coordinates, cell identities, standard-cell geometry, routing geometry and physical scale. It is not a reconstructible layout or a screenshot of the detailed foundry implementation.

## Verification results

| Verification item | Recorded result |
| :--- | :--- |
| RTL regression | PASS — 463 matrices, 474 checks, zero errors |
| Routed LEC, stage 1 | PASS — 1,081 equivalent compare points |
| Routed LEC, stage 2 | PASS — 1,092 equivalent compare points |
| Both LEC stages | 0 non-equivalent, aborted or uncompared points |
| Setup / hold violating paths | 0 / 0 |
| Innovus internal connectivity / DRC / process-antenna checks | 0 reported violations |
| Electrical rule checks | 0 reported fanout, transition, capacitance or length violations |

The final equivalence run verified the chain from the RTL through the synthesis reference to the routed logical netlist; it does not prove the streamed GDS layout matches the RTL. The two LEC counts refer to distinct comparison stages and are not additive. See [results and limitations](docs/results.md) for context.

## Project status

**Completed:** behavioral verification, synthesis, routed core and preliminary implementation checks.
**Pending:** foundry-qualified extraction and timing, independent GDS DRC/LVS, density and metal fill, full-chip and package integration, tapeout and silicon measurements.

This repository is a project showcase, not a source, design-IP or reproduction release. It intentionally contains no RTL, testbench, netlist, constraints, process libraries, raw GDS, detailed implementation instructions or raw lab logs. Publication of any implementation material requires separate authorization.
