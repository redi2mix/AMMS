# Development status

AMMS is in initial development. The repository defines the
[system architecture](architecture.md) and the layout of two ROS 2 workspaces.

## Implementation and outstanding work

| Subsystem | Current state and limitations | Outstanding work |
| --- | --- | --- |
| Repository | Initial documentation and Git settings in place. | Define ownership and automated checks when appropriate. |
| Robot | Six package directories with placeholders only. | Implement sensing, motion control, navigation, patrols and docking. |
| Simulation | Planned. No models or scenarios. | Define robot geometry and validate hardware-compatible interfaces in Gazebo. |
| Docking station | Six package directories with placeholders only. | Implement scheduling, communication, detection, storage and the dashboard. |
| Firmware | Arduino Mega 2560 directory contains only a placeholder. | Define motor control, feedback and fault handling. |
| System integration | Planned. The [interface register](interfaces.md) lists seven topics and the communication links. | Finalize contracts, units, frames, fault handling and charge confirmation. |
| Deployment | Planned. No deployment tools implemented yet. | Define local transfer, build, verification, activation and rollback. |

## Design targets awaiting verification

- Operate for at least 30 minutes and recharge in under one hour.
- Climb a 1.5 in threshold and operate on wood, vinyl, tile and carpet.
- Weigh no more than 20 lb and fit within a 1 ft × 1.5 ft × 1 ft envelope.

Battery sizing uses estimated power consumption. Actual runtime and recharge
time still require measurement.

## Validation

Planned Gazebo tests cover low voltage, overheating and docking retries.
Hardware tests must verify charging current and continuous power to the
Pi 4 during docking and undocking.

| Check | Current evidence |
| --- | --- |
| Build verification | No buildable ROS packages or firmware |
| Unit testing | No tests present |
| Simulation | No reproducible Gazebo scenario or simulation results in the repository |
| Hardware testing | No results recorded |
| Integration testing | No results recorded |
