# Minimal Modular Execution Loop

## Goal

Validate that a minimal execution manager can receive an execution request, delegate execution to a fake adapter, publish status and telemetry, and record enough evidence to reconstruct the run.

## Hypothesis

The execution manager can coordinate a request through a fake robot adapter, publish telemetry, log events, and handle expected failure cases deterministically.

## Scope

Includes:

- execution manager
- fake robot adapter
- telemetry publisher
- scenario runner
- event logger
- tests for success, invalid request, cancellation, timeout, and adapter unavailable

Excludes:

- real robot hardware
- Doosan-specific APIs
- MoveIt2 integration
- production-grade planning

## Setup

ROS 2 distribution:

```bash
source /opt/ros/<distro>/setup.bash
```

Workspace setup:

```bash
colcon build
source install/setup.bash
```

## Command

```bash
colcon build
colcon test
colcon test-result --verbose
```

## Configuration

Relevant config files:

- Pending.

## Expected Result

- Valid requests complete successfully.
- Invalid requests are rejected.
- Cancellation stops execution cleanly.
- Timeout is reported deterministically.
- Adapter unavailable is handled without crashing.
- Events and telemetry are emitted.

## Planned Cases

- Successful execution.
- Invalid trajectory or request.
- Cancellation during execution.
- Timeout or no progress.
- Adapter unavailable.

## Observed Result

Pending.

## Logs Or Evidence

- Test command.
- Runtime configuration.
- Execution logs.
- Status transitions.
- Telemetry samples.
- Failure reports.
- Summary of pass/fail results.

## Known Limitations

Pending.

## Commit

Pending.
