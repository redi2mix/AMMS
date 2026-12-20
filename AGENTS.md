# AMMS

## Project Context

AMMS pairs an indoor patrol robot with a stationary dock.
The robot handles navigation and motion. The dock handles scheduling,
image processing and monitoring. The Arduino controls the drivetrain.

- Read docs/status.md and inspect Git status and relevant diffs before development.
- Consult docs/architecture.md and docs/interfaces.md for affected subsystems.
- Trace existing behavior and its callers before modifying an implementation.

## Development Guidelines

- Scope edits to the request. Preserve unrelated work and existing functionality.
- Check effects on dependent packages, firmware and the other workspace.
- Prefer existing ROS 2 capabilities, standard interfaces and project dependencies.
- Add packages, abstractions or infrastructure only for a concrete need.
- Never invent hardware specifications or calibration values.
- Keep hardware settings configurable within the responsible package.
- Keep simulation and hardware interfaces compatible.
- Preserve safety interlocks, fault handling and safe stopping behavior.
- Account for Raspberry Pi CPU, memory and I/O limits.
- Keep credentials and private runtime data out of Git.
- Never commit, push, merge, deploy or discard work unless explicitly requested.

## Project Maintenance

- Update relevant documentation alongside meaningful implementation changes
  without waiting for a separate request.
- Keep docs/status.md focused on current subsystem readiness, limitations
  and outstanding work. Avoid development diaries and duplicate Git history.
- Distinguish planned, partially implemented and implemented behavior.
- Report build verification, unit tests, simulation, hardware tests and
  integration tests separately. Identify what remains unverified.
- Update architecture decisions and interface contracts when they change.

## Code Review

- Prioritize correctness and hardware safety, especially on failure paths.
- Check timing, blocking callbacks and resource contention.
- Assess interface compatibility and downstream effects across both workspaces.
- Give actionable findings with file and line references, impact and a suggested fix.
