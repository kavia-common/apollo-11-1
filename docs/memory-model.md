# Memory Model

## Overview

The AGC listings in this repository describe memory and I/O in terms of named symbols that map onto erasable memory locations, fixed memory banks, and hardware channels. The most authoritative “map” for erasable symbols in Luminary099 is the erasable assignments listing:

- [`Luminary099/ERASABLE_ASSIGNMENTS.agc`](../Luminary099/ERASABLE_ASSIGNMENTS.agc)

Even if you are primarily reading Comanche055, this file is still valuable as an example of how the codebase documents register usage, scratch space conventions, and the naming of channels and flags.

## Erasable memory and naming conventions

`Luminary099/ERASABLE_ASSIGNMENTS.agc` begins by documenting conventions used throughout the deck, including how `EQUALS` is used either to chain consecutive allocations or to intentionally share registers across routines, and how comments encode mobility and permanence of an assignment.

These conventions matter when you read code that uses the same underlying location via multiple symbol names (for example, the interrupt temporary pool symbols in the “GENERAL ERASABLE ASSIGNMENTS” section).

## Special registers and interrupt save areas

The erasable assignments file defines the core “special registers” at low erasable locations:

- `A EQUALS 0`, `L EQUALS 1`, `Q EQUALS 2`
- `EBANK EQUALS 3`, `FBANK EQUALS 4`, `BBANK EQUALS 6`
- Interrupt save locations such as `ARUPT`, `LRUPT`, `QRUPT`, and `BANKRUPT`

These definitions provide direct grounding for why interrupt lead-in code repeatedly uses `DXCH ARUPT` and saves/loads bank state (see the interrupt lead-ins in `INTERRUPT_LEAD_INS.agc`, and the `BANKRUPT` usage in files like `KEYRUPT_UPRUPT.agc`).

## EBANK/FBANK/BBANK and bank-sensitive addressing

Bank registers are first-class data in the listings. For example, in `ERASABLE_ASSIGNMENTS.agc`:

- `EBANK` is defined as erasable location 3.
- `FBANK` is defined as erasable location 4.
- `BBANK` is defined as erasable location 6 and is adjacent to `Z` for `DXCH` convenience.

When you see code in the executive such as storing and restoring `FBANK`, or writing `SUPERBNK` via a `WRITE SUPERBNK` instruction, it is explicitly manipulating bank selection state to transfer control into “switched fixed” regions (see `EXECUTIVE.agc` in both trees, for example the `EXECBANK` constant and the entry to `FINDVAC2` / `NOVAC2`).

## I/O channels as memory-mapped registers

The same erasable assignments file defines symbolic names for hardware channels, such as:

- `SUPERBNK EQUALS 7`
- `DSALMOUT EQUALS 11`
- `MNKEYIN EQUALS 15`, `NAVKEYIN EQUALS 16`
- `CHAN30`..`CHAN33` (input channels), `DNTM1` and `DNTM2` (downlink serialization outputs)

The meanings of channels and many individual bits are documented in:

- [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc)

For example, `INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc` documents `DSALMOUT` (channel 11) bits used for lamps and engine control, and it documents `SUPERBNK` (channel 7) as “not reset by restart” and used to select appropriate fixed memory banks when `FBANK` is 30 octal or more.

## Where to go next

If you are trying to connect memory model concepts to runtime behavior, the next most relevant pages are:

- [Execution Model](execution-model.md), for how “core sets” and “VAC areas” are managed by the executive.
- [Interrupts & I/O](interrupts-io.md), for how interrupt entry uses the interrupt save areas and channel I/O.
