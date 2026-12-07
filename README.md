# PLC Feeding and Sorting Station

A Siemens TIA Portal V17 simulation of a PLC-controlled feeding station. A Siemens S7-1200 CPU 1214C DC/DC/DC runs the ladder logic, and a TP1200 Comfort HMI shows the workpiece, pneumatic actuators and conveyor as the cycle advances.

![TP1200 Comfort simulation screen with English labels](assets/hmi-simulation.png)

*The HMI has start, stop, reset and load controls, plus manual controls for slide, lift, grip and rotation.*

## Design background

The design comes from an Industry 4.0 training station that supplies workpieces to a downstream process. An operator places a part on the infeed belt. Photoelectric and color sensors detect the part, and a pneumatic gripper places it in the matching bin. When an order calls for a part, a pusher releases it to the discharge conveyor. The physical-station concept uses RFID to write order and transfer data before handing the part to the next station.

![Material flow from infeed to the downstream station](assets/feeding-station-flow.png)

<img src="assets/reference-feeding-station.jpg" width="466" alt="Reference photo of the physical training station with conveyors and pneumatic actuators">

*Physical training station shown in the project brief.*

## Simulated operating cycle

1. **Start and load.** Start enables automatic operation. Pressing **Load Part** captures the current simulated material value. If the cycle waits for a part, a three-second timer sets the no-material lamp.
2. **Push and pick.** The pusher advances the part to the pickup position. The gripper moves left, lowers, closes and raises the part.
3. **Place on the conveyor.** The gripper moves right, rotates, lowers and releases the part. The conveyor animation advances while the gripper returns.
4. **Sort and repeat.** The selected material value sends the sequence to one of three branches. The ladder export identifies them as metal, white and black. The HMI view shows the black and white bins. Each branch clears the part position and returns the sequence to its starting step.

The simulation advances positions with PLC clock pulses, step comparisons and IEC timers.

## PLC program

| Block | Role |
| --- | --- |
| `OB1` | Calls the clock block and the sorting block on each scan. |
| `FB1` and `DB1` | Detect rising edges of PLC clock bits and convert the clock byte to `REAL`. |
| `FB2` and `DB2` | Initialize the sequence, handle automatic and manual operation, and update HMI animation values. |

- [Ladder logic PDF](docs/ladder-logic.pdf) — OB1, FB1 and all 21 FB2 networks with English labels.
- [Sequence and I/O reference](docs/sequence-and-io.md) — step transitions, material branch mapping and the PLC address table.
