# Interface register

No interface names, message types or communication protocols have been agreed.
Use the fields below as contracts emerge. Mark proposals as proposed and
identify unresolved details explicitly.

## ROS 2 interfaces

Prefer existing ROS types. Add a row for each topic, service or action once
there is a concrete need.

| Status | Kind and name | ROS type | Publisher, server or provider | Subscriber or client | Purpose and behavior |
| --- | --- | --- | --- | --- | --- |

For topics, record rate and quality of service where relevant. For services
and actions, describe requests or goals, responses or results, feedback,
timeouts and cancellation as applicable.

## Communication protocols

Document the robot–dock and robot–controller links separately as decisions
are made. Record endpoints, direction, transport, payload encoding, timing,
acknowledgments and behavior on disconnect or invalid data.

## Units and coordinate frames

For each physical quantity, specify the field, unit, sign convention and
reference frame. For each frame, record its origin, axis orientation,
parent frame and transform publisher. Include timestamp source and validity
where timing affects interpretation. Identify any simulation differences.
