# Restarts & Fresh Start (Luminary099-focused)

## Why Luminary099 is the best grounding for restarts

While both decks have restart concepts, Luminary099 contains an especially explicit and well-commented restart pipeline across multiple files. This page focuses on Luminary099 because it provides a clear grounded path from “restart entry” to “what gets restarted and how”.

The key files are:

- [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc)
- [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc)
- [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc)

## Fresh start entry (SLAP1)

In `FRESH_START_AND_RESTART.agc`, the label `SLAP1` is the fresh start entry point (the comment states that it “comes here from PINBALL”). `SLAP1` immediately calls `STARTSUB`, which performs common initialization used by both fresh start and restart.

After common initialization, the file performs additional fresh-start-specific steps such as initializing downlink-related erasables and display/engine-related state (for example writing to `DSALMOUT` to ensure the engine is off).

Grounding: See `SLAP1`, `STARTSUB`, and the fresh-start initialization sequence in [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc).

## Restart entry (GOPROG)

The same file contains the label `GOPROG`, which is described as the entry from location 4000 (“GOJAM”) to restart whatever programs may have been running. `GOPROG` increments the restart counter (`REDOCTR`) and performs validation and state restoration steps.

Notably, `GOPROG` calls `STARTSUB` again (“initialization common to both fresh start and restart”) after checking whether an erasable-memory restoration is needed (the `ERESTORE`/`ERASCHK` discussion in comments).

Grounding: See `GOPROG` and the `STARTSUB` call in [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc).

## The restart engine (RESTARTS)

After phase table validation and mode display steps, the restart pipeline transfers control to a restart engine via a CADR. The restart engine is implemented in:

- [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc), label `RESTARTS`

`RESTARTS` reads a group number, determines whether the restart is variable or table-driven, and then restarts work by choosing among several mechanisms:

- restarting a job via `FINDVAC` or `NOVAC` (executive admission)
- restarting a timed task via `WAITLIST`
- restarting a long delay via `LONGCALL`

You can see these decisions in the label-level logic such as `ITSAJOB` (job restart), `ITSAWAIT` (WAITLIST restart), and `ITSLNGCL` / `ITSLGCL*` (longcall-related logic).

Grounding: `RESTARTS_ROUTINE.agc` explicitly references `WAITLIST`, `LONGCALL`, `FINDVAC`, and `NOVAC` via constants like `WTLTCADR GENADR WAITLIST` and `FVACCADR GENADR FINDVAC`.

## Restart tables (RESTART_TABLES.agc)

The concrete mapping from “group and phase” to “what to restart” is encoded in `RESTART_TABLES.agc`, which describes the table formats and then provides table entries such as:

- `2.3SPOT` (example of a longcall-style entry using `GENADR` and `BBCON`)
- `4.33SPOT` (a job restart entry that points at `GOP00FIX`)
- `5.7SPOT` (an immediate restart entry via `OCT 77777` and `-2CADR ...`)

The file also defines the “table plumbing” symbols:

- `PRDTTAB` and `CADRTAB` (base pointers for priority/time and CADR entries)
- `SIZETAB` (used to locate group table sizes)

Grounding: See the format description at the top of [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc) and the concrete spot entries further down.

## Diagram

A restart pipeline diagram is in [docs/diagrams.md](../diagrams.md) under “Restart pipeline (hardware restart entry to RESTARTS to restart tables)”.

## Where to go next

To understand the targets invoked by restarts:

- Executive admission: see `NOVAC` / `FINDVAC` in [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
- Timed task scheduling: see `WAITLIST` / `LONGCALL` in [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
