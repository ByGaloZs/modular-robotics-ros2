# Experiments

This directory contains reproducible experiment definitions and concise run summaries for the implementation repository.

Use experiment files to record executable evidence, not long-form reasoning. Keep durable interpretation and synthesis outside this repository.

## Experiment Template

Each experiment should include:

- goal
- hypothesis
- scope
- setup
- command used
- configuration
- expected result
- observed result
- logs or summary files
- known limitations
- linkable commit hash

## Naming

- Use descriptive directory names in lowercase snake case.
- Keep experiment names stable once referenced from docs or external notes.
- Prefer adding a new experiment directory over rewriting evidence from a completed experiment.

## Generated Artifacts

- Do not commit large raw logs, bags, datasets, or binary artifacts by default.
- Keep committed evidence small, textual, and reproducible.
- Store local logs under `logs/` or another ignored location unless they are intentionally part of reviewed evidence.
