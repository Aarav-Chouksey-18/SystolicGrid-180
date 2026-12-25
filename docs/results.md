# Results and limitations

These are aggregate metrics from the final Golden RTL core implementation, reviewed against the archived RTL regression, routed logic-equivalence report, final timing summaries and internal physical checks. Raw reports and implementation assets are not published.

| Measured or reported quantity | Value | Scope |
| --- | ---: | --- |
| RTL simulation checks | 474 | Lab simulator regression |
| Matrices verified | 463 | Lab simulator regression |
| RTL errors | 0 | Lab simulator regression |
| Parallel core signal bits | 170 | Logical interface, not package pins |
| Routed instances | 3,060 | Final core GDS, excluding via references |
| Target clock | 50 MHz | Configured target, not measured maximum frequency |
| Setup worst negative slack | +6.372 ns | Final lab timing view |
| Hold worst negative slack | +0.010 ns | Final lab timing view |
| Total negative slack (setup / hold) | 0 / 0 | Final lab timing view |
| Timing paths with violations (setup / hold) | 0 / 0 | Final lab timing view |
| Routed LEC equivalent points (stage 1 / stage 2) | 1,081 / 1,092 | Distinct comparison stages |
| Non-equivalent, aborted, uncompared points | 0 / 0 / 0 | Each reported LEC stage |
| Logic-equivalent primary output points | 131 | Both LEC stages |
| Internal connectivity, DRC and reported antenna violations | 0 each | Innovus checks, not foundry signoff |
| Electrical rule violations | 0 | Reported capacitance, transition, fanout and length |

## Interpretation

- A positive setup slack is encouraging for the configured clock. The 10 ps hold margin is very small, particularly with provisional interconnect models.
- Foundry-qualified capacitance and extraction data were unavailable in the lab flow; signal-integrity analysis was not enabled. Consequently, timing is preliminary and does not support a tapeout-ready or a maximum-frequency claim.
- Logic equivalence verifies the routed logical netlist chain under the tested model, not the physical GDS. The second LEC comparison included 11 equivalent sequential merges and classified 40 golden state points as unreachable.
- Internal physical checks are distinct from independent foundry DRC, LVS, antenna verification and density/metal fill. Those remain outstanding.
- This is a core-only layout, not a full-chip/padframe, fabricated die or packaged product. No area, energy, performance or power superiority over an exact multiplier is asserted.

## Visual scope

The conceptual architecture is non-implementational. The main physical overview is a cropped screenshot of the final routed core in Innovus. The alternative footprint is a flattened raster derived from the final Innovus-exported GDS top-level interconnect. Neither includes editable layout files, cell labels or precise geometric data. No raw design files or reproducible implementation flow are included.
