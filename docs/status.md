# Development status

AMMS is in initial development. Keep this snapshot current by subsystem.
Use planned, partial or implemented for software and describe what actually
works when progress is partial. See [architecture](architecture.md) for design intent.

## Implementation and outstanding work

| Subsystem | Current state and limitations | Outstanding work |
| --- | --- | --- |
| Repository | Initial documentation and Git settings in place. CODEOWNERS is empty and no workflows exist. | Define ownership and automated checks when appropriate. |
| Robot | Planned. Six placeholder directories, no ROS packages or build manifests. | Establish the workspace and integrate sensing, motion, navigation, patrols and docking. |
| Simulation | Planned. No models or scenarios. | Define robot geometry and validate hardware-compatible interfaces in Gazebo. |
| Dock station | Planned. Six placeholder directories, no ROS packages or build manifests. | Implement scheduling, communication, detection, storage and dashboard integration. |
| Firmware | Planned. Arduino Mega directory contains only a placeholder. | Confirm hardware details and define motor control, feedback and fault behavior. |
| System integration | Planned. No agreed [interface contracts](interfaces.md). | Define communication, units, frames, failure handling and charging coordination. |
| Deployment | Planned. Both scripts and the example configuration are empty. | Define local transfer, build, verification, activation and rollback. |

## Validation

The baseline comes from repository inspection. No subsystem has recorded
validation results. Update each category with the subsystem, scope, outcome
and remaining gaps as evidence becomes available.

| Check | Current evidence |
| --- | --- |
| Build verification | No buildable ROS packages or firmware |
| Unit testing | No tests present |
| Simulation | No scenarios run in this repository inspection |
| Hardware testing | No results recorded |
| Integration testing | No results recorded |
