# AMMS

Autonomous Mobile Monitoring System

AMMS pairs an indoor patrol robot with a stationary charging dock and an
operator dashboard. An operator will use a wired controller to teach the
robot a route on one floor and mark where to take photos.

## Intended capabilities

- Start patrols on a schedule or with a button on the dock.
- Map indoor spaces, track the robot's position and avoid obstacles.
- Send checkpoint photos to the dock for person detection. Only the user
  receives ntfy alerts. The design excludes live video and emergency dispatch.
- Return to the dock autonomously for wireless charging.

## Planned architecture

The Raspberry Pi 4 will run ROS 2, SLAM Toolbox and Nav2 using 2D LiDAR,
wheel encoders, an IMU and a front time-of-flight sensor. An Arduino Mega
2560 will control the drivetrain. The dock's Raspberry Pi 5 will manage
schedules and run YOLO11n on stills received over the isolated network.

## Repository layout

| Path | Purpose |
| --- | --- |
| `robot/` | Onboard ROS 2 workspace |
| `dock_station/` | Dock ROS 2 workspace |
| `firmware/` | Arduino drivetrain firmware |
| `docs/` | [Architecture](docs/architecture.md), [interfaces](docs/interfaces.md) and [status](docs/status.md) |

## Development status

AMMS is in initial development. The repository contains design documentation
and the workspace layout. ROS 2 packages, firmware and deployment tools are
still planned.

## Acknowledgments

[OpenAI Codex](https://openai.com/codex/) assisted with development,
debugging and code refinement.
