# Interface register

## Planned ROS 2 topics

| Topic | Data |
| --- | --- |
| `/cmd_vel` | Requested forward speed and turn rate from Nav2 during patrol |
| `/scan` | 2D LiDAR ranges |
| `/tof/front` | Front time-of-flight distance to nearby obstacles |
| `/odometry` | Position and velocity estimated from wheel encoders |
| `/imu` | Acceleration and orientation |
| `/cam` | Compressed checkpoint stills only |
| `/battery` | Pack temperature, current and voltage |

Prefer standard ROS 2 message types. Each topic still needs a message type,
publishers, subscribers, publication rate and quality of service settings.

## Planned communication links

- **Robot and dock.** ROS 2 uses DDS. The Pi 4 uses a fixed IP address and
  joins the isolated 2.4 GHz Wi-Fi network. The Pi 5 connects by Ethernet
  to the GL-MT3000 OpenWrt router. The router admits known MAC addresses
  and provides no internet gateway. Patrol commands and images stay local.
- **Alerts.** Only the Pi 5 connects to both networks. It sends ntfy alerts
  to the user's phone over home Wi-Fi.
- **Drivetrain.** The Pi 4 communicates with the Arduino Mega 2560 over
  USB serial. Packet format, feedback, timing and watchdog behavior remain open.

## Outstanding contracts

Patrol requests, charge confirmation and dashboard commands still need
explicit contracts. Specify endpoints, direction, transport, payload encoding,
timing, acknowledgments and behavior on disconnect or invalid data.
For services and actions, document requests or goals, responses or results,
feedback, timeouts and cancellation where applicable.

## Units and coordinate frames

For each physical quantity, specify the field, unit, sign convention and
reference frame. For each frame, record its origin, axis orientation,
parent frame and transform publisher. Include timestamp source and validity
where timing affects interpretation. Identify any simulation differences.
