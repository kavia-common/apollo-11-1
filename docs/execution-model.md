# Execution Model

## Overview

Both Luminary099 and Comanche055 implement an “executive” that admits work as jobs, assigns it a priority, and switches execution between jobs by swapping a saved register set (a “core set”) into and out of the active registers. This model is implemented in:

- Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
- Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

The label names and control entry points are highly similar between the two, which makes the executive an ideal starting point for understanding “how the program runs” in both decks.

## Jobs and priorities

In both `EXECUTIVE.agc` listings, job admission is centered around the entry points:

- `NOVAC`: job entry that requires no “VAC area”
- `FINDVAC`: job entry that requires a VAC area (the comment in Luminary explicitly calls out “all (partially) interpretive jobs” as an example)

You can see these in Luminary099 at the top of the file (`NOVAC`, `FINDVAC`, and `SPVAC`), and similarly in Comanche055.

The executive stores the priority of the newly admitted job in `NEWPRIO`, and it stores the target job address as a 2CADR in `NEWLOC` (see the `DCA 0` / `DXCH NEWLOC` sequences under `NOVAC` and `FINDVAC`).

## Core sets (saved register sets)

The executive scans for an available core set by examining per-core-set `PRIORITY` registers. In Luminary099 this scanning logic appears in `NOVAC2` / `NOVAC3`, and in Comanche055 it appears similarly as `NOVAC2` / `NOVAC3`.

Once a core set is found (`CORFOUND`), the executive stores the job priority into that core set’s `PRIORITY` register, sets the job’s “push-down pointer” (`PUSHLOC`), and prepares location registers (`LOC`, `NEWLOC`) via `SETLOC`.

The actual “context switch” is performed in the core-set swap routine `CHANJOB`, which explicitly swaps:

- location and bank state (`LOC`, `BANKSET`, and `SUPERBNK` writes)
- multi-purpose accumulator areas (`MPAC` region)
- the push-down pointer / priority metadata (`PUSHLOC`, `PRIORITY`, `FIXLOC`)

See `CHANJOB` in Luminary099 and Comanche055 for the explicit swapping sequences.

## VAC areas

Both executives include logic to locate and reserve a VAC area (`FINDVAC2` scans `VAC1USE`..`VAC5USE`). The intent is that some jobs need a chunk of interpretive scratch/work area, and VAC areas provide that shared interpretive workspace.

The executive reserves a VAC area by writing into the VAC use register, and it stores the base of the VAC area into the “low nine bits” portion of the priority word (see `VACFOUND` under `FINDVAC2` in `Luminary099/EXECUTIVE.agc`).

## Sleeping and waking jobs

The executive supports voluntarily sleeping a job and later waking it by matching on a stored address:

- `JOBSLEEP` prepares the job to be dormant (see `JOBSLP1` and the subsequent scan logic that resembles `ENDOFJOB` scanning).
- `JOBWAKE` scans all core sets, finds sleeping jobs, compares their stored CADR against `NEWLOC`, and reactivates the job when it matches (see `JOBWAKE2` and `WAKETEST`).

These entry points are useful for reasoning about I/O-driven jobs and “wait until event” behavior, because a job can suspend itself until some anticipated event completes (the Luminary executive comment at `JOBSLEEP` explicitly cites “I/O event etc.”).

## Basic vs interpretive jobs

The executive uses the sign or form of `LOC` to distinguish interpretive jobs from basic jobs (see comment “NEGATIVE LOC SHOWS JOB = INTERPRETIVE” near `CHANG2` in both decks). Dispatch paths then differ:

- Basic jobs use `DTCB` dispatch.
- Interpretive jobs resume via an interpretive resume path (see the Luminary file around `ENDPRCHG` and `INTRSM`).

This wiki does not attempt to fully document the interpreter instruction set, but the executive’s branching makes it clear where the boundary lies.

## Diagrams and deeper dive

For a diagrammatic view, see the “Executive job lifecycle” diagram in [docs/diagrams.md](diagrams.md).

For a deeper, subsystem-focused discussion that connects executive job admission to WAITLIST task scheduling, see [Subsystems: Executive & Waitlist](subsystems/executive-waitlist.md).
