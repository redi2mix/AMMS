# AMMS
Autonomous Mobile Monitoring System — UTDesign Team 2429

AMMS is an indoor monitoring robot paired with a stationary docking station.
An operator will be able to record a route manually, select checkpoints and
schedule repeat patrols from a dashboard.

## Intended capabilities

- Map indoor spaces, localize the robot and avoid obstacles during patrols.
- Capture checkpoint images, detect people and send notifications.
- Return to the dock autonomously for wireless charging.

## Planned architecture

A Raspberry Pi 4 will run navigation on the robot using 2D LiDAR, wheel
encoders, an IMU and time-of-flight sensors. An Arduino Mega 2560 will
control the drivetrain. The robot will send camera images over an isolated
wireless network to a Raspberry Pi 5 at the dock for processing.

The proposed stack includes ROS 2, Nav2, SLAM Toolbox, Gazebo and RViz.
Custom nodes will primarily use Python, firmware will use Arduino C++,
and the dock will use SQLite for local storage.

## Repository layout

| Path | Purpose |
| --- | --- |
| `robot/` | Onboard ROS 2 workspace |
| `dock_station/` | Dock ROS 2 workspace |
| `firmware/` | Arduino drivetrain firmware |
| `deployment/` | Planned local network deployment tools |
| `docs/` | [Architecture](docs/architecture.md), [interfaces](docs/interfaces.md) and [status](docs/status.md) |

## Development status

AMMS is in initial development. The repository contains documentation and
directory placeholders. Neither workspace has buildable packages yet.
Firmware and deployment scripts are also pending.

## Acknowledgments

[OpenAI Codex](https://openai.com/codex/) assisted with development,
debugging and code refinement.
