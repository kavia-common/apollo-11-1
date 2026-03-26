# Directory & File Index

## Top-level directories

The repository has three primary content directories:

The Command Module program deck is in [`Comanche055/`](../Comanche055/). The Lunar Module program deck is in [`Luminary099/`](../Luminary099/). Translated documentation lives in [`Translations/`](../Translations/).

For a broad project overview, see [`README.md`](../README.md).

## Program deck entry points

Each program deck is reassembled as a monolithic build via inclusion in `MAIN.agc`:

- Luminary include deck: [`Luminary099/MAIN.agc`](../Luminary099/MAIN.agc)
- Comanche include deck: [`Comanche055/MAIN.agc`](../Comanche055/MAIN.agc)

Each program deck has its own index listing with page ranges:

- Luminary index: [`Luminary099/README.md`](../Luminary099/README.md)
- Comanche index: [`Comanche055/README.md`](../Comanche055/README.md)

## Key runtime files (recommended reading order)

### Interrupt dispatch and scheduling

- `INTERRUPT_LEAD_INS.agc` (fixed-fixed entry at `SETLOC 4000`)
  - Luminary: [`Luminary099/INTERRUPT_LEAD_INS.agc`](../Luminary099/INTERRUPT_LEAD_INS.agc)
  - Comanche: [`Comanche055/INTERRUPT_LEAD_INS.agc`](../Comanche055/INTERRUPT_LEAD_INS.agc)

- `WAITLIST.agc` (task scheduling and `T3RUPT` dispatch)
  - Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
  - Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

### Executive scheduler

- `EXECUTIVE.agc` (job admission via `NOVAC`/`FINDVAC`, core-set swapping via `CHANJOB`)
  - Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
  - Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

### Restarts (Luminary emphasis)

- [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc) (labels like `SLAP1`, `GOPROG`, `STARTSUB`)
- [`Luminary099/RESTARTS_ROUTINE.agc`](../Luminary099/RESTARTS_ROUTINE.agc) (label `RESTARTS`)
- [`Luminary099/RESTART_TABLES.agc`](../Luminary099/RESTART_TABLES.agc) (restart table entries like `4.33SPOT`)

### Memory and I/O documentation files (Luminary emphasis)

- [`Luminary099/ERASABLE_ASSIGNMENTS.agc`](../Luminary099/ERASABLE_ASSIGNMENTS.agc) (symbol-to-erasable mapping and channel symbol definitions)
- [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc) (channel semantics and bit meanings)
- [`Luminary099/FLAGWORD_ASSIGNMENTS.agc`](../Luminary099/FLAGWORD_ASSIGNMENTS.agc) (flagword names and bit meanings)

## Wiki cross-links

This index page is complementary to the conceptual docs:

- [Architecture](architecture.md)
- [Memory Model](memory-model.md)
- [Execution Model](execution-model.md)
- [Interrupts & I/O](interrupts-io.md)
- [Subsystems](subsystems/index.md)
