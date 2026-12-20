# Proposed system architecture

AMMS will divide work between the mobile robot and its stationary dock.
The diagram shows intended responsibilities and data flow. The package
directories are placeholders. See [current status](status.md) for progress.

```mermaid
flowchart LR
    subgraph Robot
        Sensors[LiDAR, encoders, IMU and ToF] --> Pi4[Raspberry Pi 4]
        Camera --> Pi4
        Pi4 <-->|Motion commands and feedback| Mega[Arduino Mega 2560]
        Mega --> Motors
    end
    subgraph Dock
        Pi5[Raspberry Pi 5] --> DB[(SQLite)]
        UI[Dashboard] <--> Pi5
        Pi5 --> Alerts[Notifications]
        Charger[Wireless charger]
    end
    Pi5 -->|Scheduled patrol requests| Pi4
    Pi4 -->|Checkpoint images and patrol status| Pi5
    Charger -.->|Power when docked| RobotPower[Robot battery]
```

## Responsibility boundaries

- The Pi 4 will run mapping, localization, obstacle avoidance and navigation
  close to the sensors. Motion decisions should not require a round trip
  over the isolated wireless network.
- The Mega 2560 will handle low-level motor control so Linux scheduling and
  navigation workloads do not determine motor control timing.
- The Pi 5 will process checkpoint images to leave onboard compute capacity
  for navigation. The dock will own schedules and persistent records.
  The robot will manage execution of each patrol, including docking.

An operator will manually record a route and mark checkpoints. When a patrol
is due, the dock will request execution. The robot will follow the route,
capture checkpoint images and return to charge. The dock will evaluate
images for people and make results available for notifications and review.
Network loss behavior and charging coordination remain open design questions.

## Planned ROS 2 workspaces

Build each workspace independently with colcon. Keep configuration in the
package that consumes it. Custom nodes will primarily use Python. Prefer
standard ROS interfaces and defer a shared interfaces package until a
custom contract is necessary. Record agreed contracts in [interfaces.md](interfaces.md).

### Robot packages under `robot/src/`

| Directory | Responsibility |
| --- | --- |
| `amms_description` | Robot geometry, links, joints and sensor placement |
| `amms_drivetrain` | Bridge ROS motion commands and drivetrain feedback to Arduino C++ firmware |
| `amms_navigation` | Integrate Nav2 and SLAM Toolbox for mapping, localization and obstacle avoidance. Own route recording, checkpoint selection, patrol management and docking |
| `amms_robot_bringup` | Launch and coordinate onboard components |
| `amms_sensors` | Integrate sensor drivers and camera capture |
| `amms_simulation` | Provide Gazebo scenarios with hardware-compatible ROS interfaces and RViz visualization |

### Dock packages under `dock_station/src/`

| Directory | Responsibility |
| --- | --- |
| `amms_communication` | Exchange patrol requests, status and images with the robot |
| `amms_dashboard` | Present monitoring data, scheduling controls and detection alerts |
| `amms_detection` | Detect people in images. Keep algorithms independently testable without ROS and isolate ROS integration in an adapter |
| `amms_dock_bringup` | Launch and coordinate dock components |
| `amms_scheduling` | Manage schedules and request patrols when due |
| `amms_storage` | Manage local SQLite persistence for schedules and patrol records |

## Proposed deployment

The development computer will run `deployment/deploy.sh` to transfer software
over the local network to the destination Raspberry Pi. The Pi will run
`deployment/update.sh` locally. The intended update process will build the
target workspace, verify it before activation and support rollback to a
previous working version. The robot should require no direct GitHub access.

The scripts are planned. Transfer protocols, verification criteria, software
versions, detailed hardware specifications and calibration remain undecided.
