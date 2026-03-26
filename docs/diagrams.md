# Mermaid Diagrams (Apollo 11 AGC)

## How to read these diagrams

These diagrams are intentionally “repository-grounded”: nodes reference real files and real label/routine names as they appear in the transcribed listings. They are not intended to be cycle-accurate hardware models; they are navigational aids that help you jump into the correct listing sections.

## Repository structure at a glance

```mermaid
flowchart TD
  A["Repository root"] --> B["Comanche055/ (CM program)"]
  A --> C["Luminary099/ (LM program)"]
  A --> D["Translations/ (localized README/CONTRIBUTING)"]

  B --> B1["Comanche055/MAIN.agc (include order)"]
  B --> B2["Comanche055/EXECUTIVE.agc (job scheduling)"]
  B --> B3["Comanche055/WAITLIST.agc (task scheduling via T3RUPT)"]
  B --> B4["Comanche055/INTERRUPT_LEAD_INS.agc (fixed-fixed interrupt entry)"]

  C --> C1["Luminary099/MAIN.agc (include order)"]
  C --> C2["Luminary099/EXECUTIVE.agc (job scheduling)"]
  C --> C3["Luminary099/WAITLIST.agc (task scheduling via T3RUPT)"]
  C --> C4["Luminary099/INTERRUPT_LEAD_INS.agc (fixed-fixed interrupt entry)"]
  C --> C5["Luminary099/FRESH_START_AND_RESTART.agc (SLAP1, GOPROG, STARTSUB)"]
  C --> C6["Luminary099/RESTARTS_ROUTINE.agc (RESTARTS)"]
  C --> C7["Luminary099/RESTART_TABLES.agc (restart group/phase tables)"]
```

## Interrupt dispatch (fixed-fixed lead-in at 4000)

Both programs contain an interrupt lead-in that begins at fixed-fixed address 4000 (see `SETLOC 4000`), saves interrupt state (for example `DXCH ARUPT`), switches banks as needed (`BBCON` entries such as `T3RPTBB`), and transfers control to the appropriate interrupt handler label.

```mermaid
flowchart TD
  I0["INTERRUPT_LEAD_INS.agc: SETLOC 4000"] --> I1["Save state: DXCH ARUPT"]
  I1 --> I2["Select handler via bank setup (BBCON)"]
  I2 --> T3["T3RUPT (in WAITLIST.agc)"]
  I2 --> T4["T4RUPT (in T4RUPT_PROGRAM.agc)"]
  I2 --> K1["KEYRUPT1 (in KEYRUPT_UPRUPT.agc)"]
  I2 --> UP["UPRUPT (in KEYRUPT_UPRUPT.agc)"]
  I2 --> DNR["DOWNRUPT (handler label differs by program)"]
  I2 --> RDR["RADAR RUPT (Luminary099: RADAREAD; Comanche055: VHFREAD)"]
  I2 --> T6["T6RUPT (Luminary099 uses 2CADR DOT6RUPT; Comanche055 uses 2CADR T6LOC)"]
```

Grounding notes:
- Luminary099 interrupt dispatch labels and BBCON definitions are in `Luminary099/INTERRUPT_LEAD_INS.agc` (for example `T3RPTBB BBCON T3RUPT`, `KEYRUPT1`, `UPRUPT`).
- Comanche055 interrupt dispatch labels and BBCON definitions are in `Comanche055/INTERRUPT_LEAD_INS.agc`.

## Executive job lifecycle (NOVAC / FINDVAC and core-set swapping)

The executive is responsible for admitting jobs and switching between “core sets” based on priority. The top-level entry points for job admission (`NOVAC`, `FINDVAC`) and job control (`JOBSLEEP`, `JOBWAKE`, `PRIOCHNG`, `ENDOFJOB`) are implemented in `EXECUTIVE.agc` for each program.

```mermaid
flowchart TD
  E0["EXECUTIVE.agc"] --> E1["Job admission: NOVAC / FINDVAC"]
  E1 --> E2["FINDVAC2: locate VAC area (VAC1USE..VAC5USE)"]
  E1 --> E3["NOVAC2: locate available core set (PRIORITY registers)"]
  E2 --> E4["SETLOC: set NEWLOC/LOC and compare NEWPRIO vs active jobs"]
  E3 --> E4
  E4 --> E5["If new job should run: set NEWJOB and enter CHANJOB"]
  E5 --> E6["CHANJOB: swap core set 0 with NEWJOB core set"]
  E6 --> E7["Dispatch via DTCB (basic) or INTRSM (interpretive resume)"]

  E0 --> S1["JOBSLEEP: mark job dormant via PRIORITY complementing"]
  E0 --> S2["JOBWAKE: scan PRIORITY registers, match NEWLOC, re-activate"]
  E0 --> S3["PRIOCHNG: update PRIORITY and rescan for highest priority"]
  E0 --> S4["ENDOFJOB: release core set / VAC area and rescan (EJSCAN)"]
```

Grounding notes:
- Luminary099 executive labels appear in `Luminary099/EXECUTIVE.agc` (for example `NOVAC`, `FINDVAC`, `FINDVAC2`, `CHANJOB`, `JOBSLEEP`, `JOBWAKE`, `PRIOCHNG`, `ENDOFJOB`, `EJSCAN`).
- Comanche055 has corresponding labels in `Comanche055/EXECUTIVE.agc`.

## WAITLIST and T3RUPT task dispatch

WAITLIST maintains time-ordered task lists (LST1/LST2/TIME3) and dispatches due tasks from the `T3RUPT` interrupt handler.

```mermaid
flowchart TD
  W0["WAITLIST.agc"] --> W1["WAITLIST / TWIDDLE called by code"]
  W1 --> W2["Insert task: update TIME3, LST1, LST2"]
  W2 --> W3["Return to caller (LVWTLIST / DTCB)"]

  W0 --> W4["T3RUPT: enter on T3 interrupt"]
  W4 --> W5["T3RUPT2: shift lists and compute next TIME3"]
  W5 --> W6["Dispatch due task: DTCB to task 2CADR from LST2"]
  W6 --> W7["TASKOVER: resume and/or dispatch next due task"]
```

Grounding notes:
- Luminary099 WAITLIST includes detailed calling sequence and list semantics in `Luminary099/WAITLIST.agc` (see labels `WAITLIST`, `TWIDDLE`, `T3RUPT`, `TASKOVER`, `LONGCALL`).
- Comanche055 equivalent implementation is in `Comanche055/WAITLIST.agc` (labels match closely; Comanche additionally has an explicit “bad delta-time” branch near `WATLST0-`).

## Restart pipeline (hardware restart entry to RESTARTS to restart tables)

The “fresh start and restart” lead-in (`GOPROG`) prepares state and then uses a restart routine plus restart tables to restart whatever groups/phases were active. The Luminary099 listings show this pipeline clearly across multiple files.

```mermaid
flowchart TD
  R0["FRESH_START_AND_RESTART.agc: GOPROG (restart entry)"] --> R1["STARTSUB: common init for fresh start and restart"]
  R1 --> R2["GOPROG3: verify phase table agreements (PHASE*)"]
  R2 --> R3["Call restart engine: CADR RESTARTS"]
  R3 --> R4["RESTARTS_ROUTINE.agc: RESTARTS"]
  R4 --> R5["RESTART_TABLES.agc: PRDTTAB / CADRTAB / group.phase SPOT entries"]
  R5 --> R6["Restart actions: job admission (FINDVAC/NOVAC), WAITLIST, or LONGCALL"]
```

Grounding notes:
- Entry and initialization logic is in `Luminary099/FRESH_START_AND_RESTART.agc` (labels such as `SLAP1`, `GOPROG`, `STARTSUB`).
- The restart engine is in `Luminary099/RESTARTS_ROUTINE.agc` (label `RESTARTS`).
- Restart table formats and concrete entries such as `2.3SPOT`, `4.33SPOT`, etc. are in `Luminary099/RESTART_TABLES.agc`.
