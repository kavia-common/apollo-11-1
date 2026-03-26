# Glossary

## Banks (EBANK, FBANK, BBANK, SUPERBNK)

The listings treat bank selection as explicit state manipulated by code. `EBANK`, `FBANK`, and `BBANK` are defined as erasable locations in `ERASABLE_ASSIGNMENTS.agc` and are used to select erasable banks and fixed banks. `SUPERBNK` is a channel used to extend fixed bank selection beyond what `FBANK` alone can represent (see channel 7 description in `INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`).

## Core set

The executive maintains multiple “core sets”, each representing a saved set of key registers for a job. In `EXECUTIVE.agc`, scanning for available core sets uses `PRIORITY` registers spaced by a constant increment (see `COREINC DEC 12` in both Luminary and Comanche executives).

## VAC area

A VAC area is a workspace area allocated for certain jobs (for example, interpretive jobs), managed by the executive’s `FINDVAC`/`FINDVAC2` logic. VAC use registers such as `VAC1USE`..`VAC5USE` are tested to locate a free area.

## Job

A “job” is a unit of work admitted through the executive (`NOVAC` or `FINDVAC`) with an assigned priority. Jobs can be suspended (`JOBSLEEP`) and awakened (`JOBWAKE`), and they end via `ENDOFJOB`.

## Task (WAITLIST)

In WAITLIST terminology, a “task” is a program entry point scheduled to begin after a delay measured in centiseconds, maintained in lists `LST1` and `LST2`, and dispatched from the `T3RUPT` interrupt handler (`T3RUPT` / `TASKOVER` in `WAITLIST.agc`).

## 2CADR, CADR, GENADR, BBCON

These are address encodings used in the listings and tables:

- A 2CADR is a two-word encoded address used to transfer control across bank boundaries.
- `GENADR` and `BBCON` appear in restart table formats and in bank-setup constants (see `RESTART_TABLES.agc` format description).
- The executive and restart logic often manipulate these encodings explicitly (for example by saving the 2CADR in `NEWLOC` or in `LST2`).

This glossary intentionally does not redefine their binary layout; it points you to the places where the listing itself explains usage (notably `RESTART_TABLES.agc`).

## FLAGWORD / FLAGWRD

Flagwords are bitfields representing system and mission state. Luminary’s `FLAGWORD_ASSIGNMENTS.agc` documents the names, bit positions, and meanings for many flags and indicates that flagwords 0–11 can be set/cleared via interpreter instructions (see the top of `FLAGWORD_ASSIGNMENTS.agc`).

## Channels

“Channels” are memory-mapped I/O registers. Luminary’s `INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc` documents many channels and bit-level meanings, such as `DSALMOUT` (channel 11) and `MNKEYIN` (channel 15).
