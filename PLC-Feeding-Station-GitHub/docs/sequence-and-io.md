# Sequence and I/O Reference

The simulation was built in Siemens TIA Portal V17 for the S7-1200 CPU 1214C DC/DC/DC and TP1200 Comfort. The [ladder logic](ladder-logic.pdf) uses English display names for the original symbols. The rung structure and numeric operands follow the program export.

## Automatic sequence

| `AutoStep` | Action and transition |
| --- | --- |
| `0` | Wait for the run condition, then enter step `1`. |
| `1` | Capture the simulated part selection on the load edge. A three-second timer drives the no-material indication while waiting. |
| `2` | Advance the push cylinder and part. Switch to step `3` at the push position threshold. |
| `3` to `5` | Move the gripper left, lower it and close the grip. One-second timers pace the pickup stages. |
| `6` to `8` | Raise the part, move right and rotate the gripper. The pusher retracts while the gripper rises. |
| `9` to `11` | Move right after rotation, lower the gripper and release the part. |
| `12` | Advance the conveyor and the part as the gripper returns. The selected part value and travel threshold determine the next step. |
| `13` | Advance the metal branch animation, then reset the part position and step. |
| `23` | Advance the white branch animation, then reset the part position and step. |
| `33` | Clear the black branch part position and reset the step. |

The material value cycles through `1`, `2` and `3` on clock edges and is captured when **Load Part** is pressed. Branch positions are animation units. The export sets the material text to `Black`, `White` and `Black` for values `1`, `2` and `3`, respectively. The first string differs from the corresponding branch heading in the ladder.

| Selected value | Conveyor threshold | Next step | Branch heading |
| --- | --- | --- | --- |
| `1` | `584` | `13` | Metal |
| `2` | `744` | `23` | White |
| `3` | `904` | `33` | Black |

## PLC addresses

These addresses come from the PLC tag table. The simulation runs its sequence with `FB2` data and HMI animation variables.

| Inputs | Function | Outputs | Function |
| --- | --- | --- | --- |
| `%I0.0` | Start pushbutton | `%Q0.0` | System run indicator |
| `%I0.1` | Stop pushbutton | `%Q0.1` | No-material indicator |
| `%I0.2` | Reset pushbutton | `%Q0.2` | Feed pusher command |
| `%I0.3` | Load pushbutton | `%Q0.3` | Slide cylinder command |
| `%I0.4` | Part presence sensor | `%Q0.4` | Lift cylinder command |
| `%I0.5` | Feed pusher extended limit | `%Q0.5` | Gripper open/close command |
| `%I0.6` | Feed pusher retracted limit | `%Q0.6` | Rotation command |
| `%I0.7` | Slide cylinder extended limit | `%Q0.7` | Conveyor drive command |
| `%I1.0` | Slide cylinder retracted limit | `%Q1.0` | Metal branch cylinder command |
| `%I1.1` | Lift cylinder upper limit | `%Q1.1` | White branch cylinder command |
| `%I1.2` | Gripper open limit | | |
| `%I1.3` | Gripper closed limit | | |
| `%I1.4` | Right rotation limit | | |
| `%I1.5` | Left rotation limit | | |
| `%I2.0` | Metal detection sensor | | |
| `%I2.1` | White detection sensor | | |
| `%I2.2` | Black detection sensor | | |

`%MB0` is the clock byte. In order, `%M0.0` through `%M0.7` carry 10, 5, 2.5, 2, 1.25, 1, 0.625 and 0.5 Hz clock signals. `%M1.0` is the first-scan bit and `%M1.2` is the always-true bit.
