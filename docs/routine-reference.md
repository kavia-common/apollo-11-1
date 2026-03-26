# Routine / Label Reference (Grounded)

## Purpose and scope

This page is a navigation aid. It lists a set of labels/routines that are explicitly present in the source listings inspected for this wiki, and it points you to the files where they appear. It is not a complete catalog of all labels in the decks.

## Executive (jobs)

The following labels appear in both program decks’ executive listings:

- `NOVAC`: executive entry for admitting a job that requires no VAC area.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

- `FINDVAC` / `FINDVAC2`: executive entry and helper for admitting a job that needs a VAC area and for locating a VAC area.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

- `JOBSLEEP` / `JOBWAKE`: suspend and wake jobs.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

- `PRIOCHNG`: change the priority of a running job and rescan.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

- `ENDOFJOB` / `EJSCAN`: release a core set/VAC area and rescan for the next job.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

- `CHANJOB`: swap core sets so a different job becomes active.
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

## WAITLIST (timed tasks and T3RUPT)

The following labels are present in WAITLIST listings:

- `WAITLIST`: insert a timed task.
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

- `TWIDDLE`: a variant of WAITLIST that avoids storing the BBCON half of the 2CADR in certain cases (as documented in the WAITLIST file comments).
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

- `T3RUPT` / `T3RUPT2`: T3 interrupt entry and task dispatch logic.
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

- `TASKOVER`: post-dispatch resume/dispatch-next logic for tasks.
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

- `LONGCALL`: a long-delay helper that ultimately uses WAITLIST in cycles.
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

## Interrupt lead-in dispatch labels

The interrupt lead-ins reference these handler entry labels:

- `T3RUPT` (WAITLIST)
- `T4RUPT` (T4RUPT program file in each deck)
- `KEYRUPT1` and `UPRUPT` (KEYRUPT/UPRUPT file)
- “RADAR RUPT” handler label names differ by deck (Luminary uses `RADAREAD`, Comanche uses `VHFREAD` in the lead-in)

See:

- Luminary: [`Luminary099/INTERRUPT_LEAD_INS.agc`](../Luminary099/INTERRUPT_LEAD_INS.agc)
- Comanche: [`Comanche055/INTERRUPT_LEAD_INS.agc`](../Comanche055/INTERRUPT_LEAD_INS.agc)

## KEYRUPT / UPRUPT

- `KEYRUPT1`: keyboard interrupt handler.
- `UPRUPT`: uplink interrupt handler.
- `ACCEPTUP` (Luminary and Comanche): label used as an acceptance path that schedules follow-on processing via `NOVAC` and `2CADR CHARIN`.

See:

- Luminary: [`Luminary099/KEYRUPT_UPRUPT.agc`](../Luminary099/KEYRUPT_UPRUPT.agc)
- Comanche: [`Comanche055/KEYRUPT_UPRUPT.agc`](../Comanche055/KEYRUPT_UPRUPT.agc)

## Luminary099 restarts and program selection

- `SLAP1`: fresh start entry (comment indicates it comes from PINBALL).
- `GOPROG`: restart entry (comment indicates it comes from GOJAM / location 4000).
- `STARTSUB`: initialization common to fresh start and restart.
  - [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc)

- `RESTARTS`: restart engine.
  - [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc)

- Restart table symbols and entries such as `PRDTTAB`, `CADRTAB`, `SIZETAB`, `2.3SPOT`, `4.33SPOT`.
  - [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc)
