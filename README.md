# Automated Gantry Sorting System

**Industrial PLC programming · Siemens S7-1500 · TIA Portal · Ladder Logic**

ENG251 — Semester 1, 2026 | Murdoch University | Group 14

A state-based PLC control program for a pneumatic gantry designed to locate, lift, classify and sort six disks of three different heights. The team developed and tested the program using a switch-and-LED representation of the apparatus connected to PLC hardware. The group report received **19/20 (95%)**.

![Representative 3D gantry model](images/gantry-model.png)

*Representative 3D model by J. L. Jones, from the group report. This is an illustration, not a photograph of the completed machine.*

## Project objectives

- Locate a disk stack from an unknown horizontal starting location.
- Control horizontal motor movement, vertical pneumatic movement and suction pickup/release.
- Classify disks using vertical position sensors and place them at the required destinations.
- Sequence vertical raising before horizontal travel to reduce collision risk.
- Implement startup warnings, stop handling and re-initialisation.

| Disk type | Quantity | Destination |
| --- | ---: | --- |
| Triple-height | 1 | H0 |
| Double-height | 2 | H1 |
| Single-height | 3 | H2 |

## System architecture

| Component | Function |
| --- | --- |
| Siemens S7-1500 PLC | Executes the control sequence |
| Siemens TIA Portal / LAD | PLC development and troubleshooting |
| H0–H4 | Five horizontal position inputs |
| V0–V4 | Five vertical position inputs |
| Suction contact switch | Detects contact with a disk |
| Motor | Left/right movement |
| Pneumatic cylinders | Up/down movement |
| Suction device | Picks up and releases disks |
| Red, amber, green indicators and buzzer | Operating-state indication |
| START and STOP | Operator inputs |

The documented I/O map contains 13 digital inputs and nine digital outputs. See the [PLC I/O map](docs/plc-io.md).

## State-machine design

The control program is divided into states and substates rather than one long sequence. It initialises the apparatus, searches for the stack, transfers disks to a working stack, checks heights, sorts disks to the target locations and handles abnormal conditions.

![Original overall final state diagram](images/states/overall-final.png)

*Original final state diagram, report Figure 40. Open the image for full resolution.*

[View state-machine documentation and design iterations](docs/control-design.md).

## Ladder Logic: engineering problem and solution

The team encountered duplicate physical-output addressing, incorrect state transitions and unexpected LED behaviour. The program was rebuilt using output aliases: internal memory bits represent requests for an actuator, and a dedicated network combines those requests into the physical output. This made cross-referencing and troubleshooting easier.

![Down output aliasing network](images/ladder/39-output-aliasing.png)

*Report Figure 39 — example output-aliasing network for downward movement.*

Other improvements included revising height-sensor edge detection to handle inputs that remained high and changing the raising sequence after reviewing the required travel height.

[View the Ladder Logic gallery](docs/ladder-logic.md) for the original networks, including search, restack, height checking, sorting and stop handling.

## Testing and results

![PLC hardware test rig](images/plc-test-rig.png)

*Original report Figure 45: PLC test setup with switches, push buttons and LEDs representing gantry I/O.*

The report records successful simulation of the operating states, initialisation, multiple starting positions, sorting sequences and the raise-before-horizontal-movement rule. The physical gantry was not available during development; successful operation on the complete apparatus is not independently established by the supplied evidence.

[View testing, troubleshooting and limitations](docs/testing.md).

## Team and contribution

This was a four-person university engineering project: Corey Scott-Lobmiller, Thomas Arentz, Nikhilesh Krishnamoorthi and James Liam Jones. The program, diagrams and reported outcomes are collaborative work. Individual responsibility for particular PLC networks has not been established by the supplied documentation.

## Repository contents

- [Control design](docs/control-design.md) — state diagrams and flowchart iterations
- [PLC I/O map](docs/plc-io.md) — documented input/output allocation
- [Ladder Logic gallery](docs/ladder-logic.md) — original screenshots
- [Testing and limitations](docs/testing.md) — bench simulation and engineering lessons

## Scope

Educational control-system case study, not a certified machine-safety design or a commissioning-ready program. The native TIA Portal project is not included in this documentation package; its identity and functionality need to be verified separately. The original group report and marked assessment are not reproduced. Publish shared material only with appropriate permission.
