# Modular Robotics ROS 2 Agent Guide

This repository is the implementation and validation layer for the modular robotics TFM.

## Repository Purpose

- Implement the modular ROS 2 architecture.
- Run reproducible experiments.
- Store executable tests, launch files, configs, and scripts.
- Capture concise experiment evidence.

## Folder Map

- `src/` - ROS 2 packages and source code.
- `launch/` - Top-level launch files.
- `config/` - YAML configuration and parameters.
- `tests/` - Unit and integration tests.
- `experiments/` - Reproducible experiment definitions and run summaries.
- `logs/` - Local logs only; do not commit large or generated logs by default.
- `docs/` - Repository-facing implementation notes.
- `scripts/` - Setup, experiment, and maintenance helper scripts.

## Development Rules

- Keep implementation changes minimal and testable.
- Prefer small ROS 2 packages with clear responsibilities.
- Keep robot-specific logic behind adapter boundaries.
- Do not couple core execution logic directly to Doosan APIs.
- Do not introduce MoveIt2 or hardware dependencies before the minimal fake/simulator loop works.
- Do not commit generated ROS 2 build artifacts: `build/`, `install/`, `log/`.
- Do not commit secrets, machine-specific paths, credentials, SSH keys, or tokens.
- Do not commit large generated logs, bags, datasets, or binary artifacts unless explicitly needed for a reviewed experiment.
- Do not turn this implementation repository into a long-form notes repository.

## ROS 2 Workflow

- Source the required ROS 2 distribution before building or testing.
- Prefer `colcon build` from the repository root.
- Keep package manifests, dependencies, launch files, config files, and tests consistent with the package responsibility.
- Use fake or simulator adapters first; hardware-specific integration must remain isolated.
- Keep generated files outside version control unless they are small, deterministic, and intentionally part of the implementation.

## Package Conventions

- Place ROS 2 packages under `src/`.
- Use package names that describe responsibility rather than robot vendor or hardware when possible.
- Keep package APIs narrow and documented where other packages consume them.
- Put reusable package launch files inside the package when they belong to one package.
- Put orchestration or top-level launch files in root `launch/`.
- Put shared YAML parameters and experiment configs in root `config/` unless they are package-private.
- Put unit and integration tests in `tests/` or package-local test directories when that matches ROS 2 conventions.

## Testing

Before committing implementation changes, run the relevant tests.

Expected future commands:

```bash
colcon build
colcon test
colcon test-result --verbose
```

If ROS 2 packages do not exist yet, document what was manually checked.

## Change Handoff

- After a coherent implementation or documentation change, summarize what changed and what was verified.
- If the working tree has uncommitted changes, suggest a concise commit message.
- Do not commit automatically unless explicitly requested.

## Experiment Evidence

Each experiment should include:

- goal
- hypothesis
- setup
- command used
- configuration
- expected result
- observed result
- logs or summary files
- known limitations
- linkable commit hash

Do not commit large raw logs or bags unless explicitly needed.
