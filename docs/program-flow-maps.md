# Program Flow Maps

## Purpose

This page provides “flow maps” in the sense of navigational entry points: where control enters a subsystem, what labels are central, and which files you should open next. The actual Mermaid diagrams are collected in [docs/diagrams.md](diagrams.md).

## Interrupt dispatch flow

The main interrupt dispatch entry point is the fixed-fixed lead-in at `SETLOC 4000` in `INTERRUPT_LEAD_INS.agc`. That lead-in saves state (`DXCH ARUPT`) and transfers to handler labels like `T3RUPT`, `T4RUPT`, `KEYRUPT1`, and `UPRUPT`.

- Start reading: [`Luminary099/INTERRUPT_LEAD_INS.agc`](../Luminary099/INTERRUPT_LEAD_INS.agc)
- Then jump to:
  - `T3RUPT` in [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - `KEYRUPT1` / `UPRUPT` in [`Luminary099/KEYRUPT_UPRUPT.agc`](../Luminary099/KEYRUPT_UPRUPT.agc)

Diagram: see “Interrupt dispatch (fixed-fixed lead-in at 4000)” in [docs/diagrams.md](diagrams.md).

## Executive scheduling flow

Job admission flows through `NOVAC` and `FINDVAC` in `EXECUTIVE.agc`. The executive then either returns immediately to the caller after admission, or triggers a job switch via `CHANJOB` when a higher-priority job should run.

- Start reading: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
- Key labels to follow: `NOVAC`, `FINDVAC`, `FINDVAC2`, `NOVAC2`, `CHANJOB`, `ENDOFJOB`

Diagram: see “Executive job lifecycle (NOVAC / FINDVAC and core-set swapping)” in [docs/diagrams.md](diagrams.md).

## WAITLIST scheduling and dispatch flow

WAITLIST is called by code (via `WAITLIST` or `TWIDDLE`) to schedule tasks. Dispatch occurs under `T3RUPT`, which calls the due task via a `DTCB` transfer.

- Start reading: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
- Key labels to follow: `WAITLIST`, `TWIDDLE`, `T3RUPT`, `TASKOVER`, `LONGCALL`

Diagram: see “WAITLIST and T3RUPT task dispatch” in [docs/diagrams.md](diagrams.md).

## Restart flow (Luminary099)

The restart pipeline is visible across three files:

1. Restart entry and common initialization in [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc) (`GOPROG`, `STARTSUB`)
2. Restart engine in [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc) (`RESTARTS`)
3. Restart tables and concrete entries in [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc)

Diagram: see “Restart pipeline (hardware restart entry to RESTARTS to restart tables)” in [docs/diagrams.md](diagrams.md).
