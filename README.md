# TFM Modular Robotics

Implementation repository for the modular ROS 2 robotics architecture.

## Purpose

This repository will contain executable code, launch files, configuration, tests, experiment scripts, and reproducible logs for the TFM implementation.

The Obsidian Vault remains the knowledge and reasoning layer. This repository is the implementation and validation layer.

## Initial Structure

- `src/` - ROS 2 packages and source code.
- `launch/` - ROS 2 launch files.
- `config/` - YAML configuration files and runtime parameters.
- `tests/` - Unit, integration, and experiment tests.
- `experiments/` - Reproducible experiment definitions and run folders.
- `logs/` - Local execution logs and captured outputs.
- `docs/` - Repository-facing implementation notes.
- `scripts/` - Helper scripts for setup, experiments, and maintenance.

## First Milestone

Minimal Modular Execution Loop:

- execution manager
- fake robot adapter
- telemetry publisher
- scenario runner
- event logger
- success, invalid request, cancellation, timeout, and adapter unavailable cases

See `docs/roadmap.md` for the implementation roadmap.
