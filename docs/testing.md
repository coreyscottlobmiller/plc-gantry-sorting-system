# Testing, troubleshooting and limitations

## Test approach

During development the team did not have access to the full gantry. Toggle switches and push buttons represented inputs, while LEDs represented outputs on the PLC hardware. This enabled testing of logic and sequencing without moving the actual gantry.

![Original PLC test rig](../images/plc-test-rig.png)

## Reported evidence

| Test area | Outcome described in the report |
| --- | --- |
| Dormant and start sequence | Waited for START and activated initialisation warning |
| Horizontal and vertical I/O | Simulated sensor inputs and movement outputs |
| Raise before horizontal travel | Implemented and demonstrated in simulation |
| Sorting sequence | Operating states and sorting logic demonstrated on the test setup |
| Initial conditions | Multiple disk-stack and suction-cup starting positions exercised |
| Stop and re-initialisation | Included in the program and state-machine test scope |

These are the team's qualitative reported results, not independently replicated tests. No measured cycle time, throughput, accuracy or physical collision-test data were supplied.

## Engineering challenges and responses

| Challenge | Team response |
| --- | --- |
| Repeated physical output addressing and incorrect state transitions | Rebuilt the program with internal memory aliases and dedicated physical-output mapping. |
| Unexpected LED behaviour | Used cross-references and output mapping to trace which logic requested outputs. |
| Height-sensor input remained high | Changed the checking logic from positive-edge detection to level-based inputs for the relevant vertical sensors. |
| Uncertainty about whether V0 represented the highest possible point | Revised the raising exit condition to a six-second timer in the final documented iteration. This is a design decision tested in simulation, not proof of safe physical travel. |
| Limited apparatus access | Used a PLC hardware I/O simulation and exercised different initial conditions. |

## Next steps for a future version

- Validate on the actual gantry using a supervised commissioning plan.
- Measure repeatability, cycle time and sorting accuracy.
- Verify the actual sensor arrangement and movement interlocks; a timer alone cannot establish a safe physical position.
- Assess fault cases and machine safety using the appropriate safety-rated architecture before any real deployment.
- Add an operator interface and diagnostic status display.

[Return to project overview](../README.md)
