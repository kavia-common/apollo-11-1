# Overview

## What the source tree represents

This repository is an archival transcription of Apollo 11 AGC program listings, split into many smaller files for manageability. Each program is still conceptually a monolithic build, and the “module split” is reassembled by inclusion in a `MAIN.agc` file.

For Luminary099 (LM), see the include ordering in [`Luminary099/MAIN.agc`](../Luminary099/MAIN.agc). For Comanche055 (CM), see the include ordering in [`Comanche055/MAIN.agc`](../Comanche055/MAIN.agc). Those files are the closest thing to a “build script” contained in this repository; they list the include deck in the same order used for assembly.

## Two programs, one repository

This repo contains two complete AGC program trees:

- The Command Module program: [`Comanche055/`](../Comanche055/), indexed by [`Comanche055/README.md`](../Comanche055/README.md).
- The Lunar Module program: [`Luminary099/`](../Luminary099/), indexed by [`Luminary099/README.md`](../Luminary099/README.md).

While the two codebases share many subsystem concepts (executive, waitlist, interrupts, interpreter), you should treat them as distinct assembled programs with their own build decks, constants, and mission logic.

## How to start reading (recommended path)

A practical way to approach the listings is to start from the “runtime skeleton” and then branch into the mission programs.

First, identify the include deck:

1. Open the relevant `MAIN.agc` file (`Comanche055/MAIN.agc` or `Luminary099/MAIN.agc`) to see the order in which modules are included.

Then, read the core runtime subsystems:

2. Interrupt entry and dispatch: `INTERRUPT_LEAD_INS.agc` (both trees) and `WAITLIST.agc` (contains `T3RUPT`).
3. Executive scheduler and job admission: `EXECUTIVE.agc` (both trees).
4. Waitlist / delayed task scheduling: `WAITLIST.agc` (both trees).
5. Restart and fresh start logic (especially for Luminary): `FRESH_START_AND_RESTART.agc`, `RESTARTS_ROUTINE.agc`, and `RESTART_TABLES.agc` under Luminary099.

This wiki provides guided reading for those subsystems in:

- [Execution Model](execution-model.md)
- [Interrupts & I/O](interrupts-io.md)
- [Subsystem deep dives](subsystems/index.md)

## Grounding policy used by this wiki

This wiki avoids inventing routine names, addresses, or behavior not explicitly present in the repository. When it describes behavior, it ties the description to concrete file paths and label names, such as:

- `Luminary099/EXECUTIVE.agc: NOVAC, FINDVAC, CHANJOB, ENDOFJOB`
- `Luminary099/WAITLIST.agc: WAITLIST, TWIDDLE, T3RUPT, TASKOVER`
- `Luminary099/INTERRUPT_LEAD_INS.agc: KEYRUPT1, UPRUPT, T3RUPT, T4RUPT`
- `Luminary099/RESTARTS_ROUTINE.agc: RESTARTS` and table entries in `Luminary099/RESTART_TABLES.agc`

If you spot discrepancies between the transcription and the original scans, follow the repo’s contribution guidance in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
