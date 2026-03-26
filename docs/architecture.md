# Architecture

## Repository-level architecture

This repository is organized as two separate AGC program decks:

The Command Module program deck lives in [`Comanche055/`](../Comanche055/), and the Lunar Module program deck lives in [`Luminary099/`](../Luminary099/). Each directory contains a `README.md` that acts as an index into the program’s module files and the original listing page ranges (see [`Comanche055/README.md`](../Comanche055/README.md) and [`Luminary099/README.md`](../Luminary099/README.md)).

The top-level “composition point” for each program is `MAIN.agc`:

- Luminary: [`Luminary099/MAIN.agc`](../Luminary099/MAIN.agc)
- Comanche: [`Comanche055/MAIN.agc`](../Comanche055/MAIN.agc)

Those `MAIN.agc` files list the include ordering of all the modules, and are therefore the most direct way to understand what is “in the build” and in what order.

## Runtime subsystems you will see repeatedly

While mission logic differs, both decks contain an analogous runtime skeleton:

### Interrupt entry and dispatch

The interrupt entry logic starts at a fixed-fixed address (`SETLOC 4000`) and transfers control to specific handlers like `T3RUPT`, `T4RUPT`, `KEYRUPT1`, and `UPRUPT`. See:

- Luminary: [`Luminary099/INTERRUPT_LEAD_INS.agc`](../Luminary099/INTERRUPT_LEAD_INS.agc)
- Comanche: [`Comanche055/INTERRUPT_LEAD_INS.agc`](../Comanche055/INTERRUPT_LEAD_INS.agc)

The `T3RUPT` handler that dispatches WAITLIST tasks is implemented in `WAITLIST.agc` (see `T3RUPT` and `TASKOVER`).

### Executive (job admission and core-set scheduling)

The executive implements job admission (`NOVAC`, `FINDVAC`) and job control operations such as `JOBSLEEP`, `JOBWAKE`, `PRIOCHNG`, and `ENDOFJOB`. See:

- Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
- Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

The executive code makes explicit use of “core sets”, a per-job saved register set, and “VAC areas” used by interpretive jobs (see `FINDVAC2` and `VAC1USE`..`VAC5USE` scanning logic in the executive).

### WAITLIST (delayed task scheduling)

WAITLIST is the timed-task facility tied to `T3RUPT`. It defines the calling sequences for `WAITLIST` and `TWIDDLE`, and implements dispatch and resume logic via `T3RUPT` and `TASKOVER`.

- Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
- Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

### Restarts (fresh start, hardware restart, restart tables)

Luminary099 contains explicit restart pipeline code that shows how a restart reinitializes subsystems and restarts “groups” and “phases” using a restart engine and restart tables. The key files are:

- [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc) (labels such as `SLAP1`, `GOPROG`, `STARTSUB`)
- [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc) (label `RESTARTS`)
- [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc) (table entries such as `2.3SPOT`, `4.33SPOT` and the `PRDTTAB`/`CADRTAB` format)

This wiki has a deep dive in [Subsystems: Restarts](subsystems/restarts.md).

## Diagrams

For grounded diagrams that cross-reference these files and labels, see [docs/diagrams.md](diagrams.md).
