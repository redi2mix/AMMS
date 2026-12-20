# System architecture

The robot will navigate and execute patrols locally. The dock will manage
schedules, analyze checkpoint images and provide the operator dashboard.
See [development status](status.md) for implementation and validation progress.

```mermaid
flowchart LR
    subgraph Robot
        Sensors[LiDAR, encoders, IMU and front ToF] --> Pi4[Raspberry Pi 4]
        Controller[Wired controller] --> Pi4
        Camera[Pan-tilt camera] --> Pi4
        Pi4 <-->|USB serial| Mega[Arduino Mega 2560]
        Mega --> Driver[Cytron MDD10A] --> Motors[Four motors]
        Battery[Robot battery] -->|Telemetry| Pi4
    end
    subgraph Dock
        Button[Start button] --> Pi5[Raspberry Pi 5]
        UI[Dashboard] <--> Pi5
        Charger[Charging pad]
    end
    Pi5 -->|Patrol requests| Pi4
    Pi4 -->|Checkpoint stills| Pi5
    Pi5 -->|Home Wi-Fi| Alerts[ntfy] --> Phone[User phone]
    Charger -.->|Wireless power| Battery
```

## Processing and control

- The Pi 4 will run mapping, localization, obstacle avoidance and navigation
  close to the sensors. Motion decisions should not require a round trip
  over the isolated wireless network.
- The Mega 2560 will handle low-level motor control so Linux scheduling and
  navigation workloads do not determine motor control timing.
- The Pi 5 will process checkpoint images to leave onboard compute capacity
  for navigation. The dock will store schedules and patrol records.

## Planned patrol sequence

1. **Teach the route.** The operator drives on one floor with a wired controller,
   marks photo checkpoints and saves the route. SLAM Toolbox builds the map.
2. **Start a patrol.** A schedule or dock button triggers a patrol request.
   The robot checks battery voltage before departure.
3. **Navigate.** Nav2 plans between checkpoints using LiDAR, wheel odometry
   and IMU data. A front time-of-flight sensor detects low obstacles.
   Four 12 V motors drive two tracks with one driver channel and one
   encoder per side.
4. **Monitor checkpoints.** The pan-tilt camera captures 1080p at 30 fps.
   The Pi 4 sends only compressed checkpoint stills to the dock.
   The Pi 5 runs YOLO11n at 640 × 640 and sends the user an ntfy alert
   when it detects a person. BME280 temperature and YAMNet sound
   classification are secondary inputs. Their alert rules remain open.

## Docking and charging requirements

After a patrol or on low voltage, Nav2 brings the robot to a staging pose
facing the dock. The robot aligns using LiDAR and drives straight onto the
pad. The receiver and LTC4162-F charge the 12 V, 10 Ah LiFePO₄ pack.
The dock verifies charging using battery current. If charging is needed
but no current flows, the robot backs away and repeats the sequence from
staging.

High pack temperature must trigger a protective override. Before hardware
trials, define voltage and temperature thresholds, override actions, docking
retry limits, timeouts and safe behavior on failure or network loss.

## Proposed ROS 2 workspaces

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
| `amms_dashboard` | Provide the operator dashboard. Proposed features include monitoring data, scheduling controls and detection alerts |
| `amms_detection` | Detect people in images. Keep algorithms independently testable without ROS and isolate ROS integration in an adapter |
| `amms_dock_bringup` | Launch and coordinate dock components |
| `amms_scheduling` | Request patrols on schedule or on a dock button press |
| `amms_storage` | Store schedules and patrol records locally. SQLite is a candidate |

## Proposed deployment

The development computer will run `deployment/deploy.sh` to transfer software
over the local network to the destination Raspberry Pi. The Pi will run
`deployment/update.sh` locally. The intended update process will build the
target workspace, verify it before activation and support rollback to a
previous working version. The robot should require no direct GitHub access.

The scripts are planned. Deployment protocols, verification criteria,
software versions and calibration remain open.
