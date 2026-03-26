# Interrupts & I/O

## Interrupt entry (fixed-fixed lead-ins)

Both Luminary099 and Comanche055 contain an interrupt lead-in listing that begins at a fixed-fixed location (`SETLOC 4000`) and performs common entry actions, including saving interrupt state to `ARUPT` and selecting the correct bank context before transferring control to the handler.

See:

- Luminary: [`Luminary099/INTERRUPT_LEAD_INS.agc`](../Luminary099/INTERRUPT_LEAD_INS.agc)
- Comanche: [`Comanche055/INTERRUPT_LEAD_INS.agc`](../Comanche055/INTERRUPT_LEAD_INS.agc)

The Luminary file, for example, shows separate entries for `T3RUPT`, `T4RUPT`, `KEYRUPT1`, `UPRUPT`, `DOWNRUPT`, and `RADAR RUPT`, with `BBCON` values such as `T3RPTBB BBCON T3RUPT` and `KEYRPTBB BBCON KEYRUPT1`.

A diagram of this dispatch structure is provided in [docs/diagrams.md](diagrams.md) under “Interrupt dispatch (fixed-fixed lead-in at 4000)”.

## T3RUPT as a scheduling interrupt

A particularly important interrupt handler is `T3RUPT`, which is implemented inside `WAITLIST.agc` and is responsible for dispatching WAITLIST-managed tasks. This ties the interrupt system to the timed task system.

- Luminary: `T3RUPT` and `TASKOVER` are in [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc).
- Comanche: `T3RUPT` and `TASKOVER` are in [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc).

## Keyboard and uplink interrupts (KEYRUPT1 and UPRUPT)

Both program trees include a combined listing for keyboard and uplink interrupts:

- Luminary: [`Luminary099/KEYRUPT_UPRUPT.agc`](../Luminary099/KEYRUPT_UPRUPT.agc)
- Comanche: [`Comanche055/KEYRUPT_UPRUPT.agc`](../Comanche055/KEYRUPT_UPRUPT.agc)

### KEYRUPT1

In both decks, `KEYRUPT1` begins by saving `BANKRUPT`, saving `Q` into `QRUPT`, and sampling time (`TC LODSAMPT`). It then reads key input via the `MNKEYIN` channel using a bitmask (see `RAND MNKEYIN`).

After capturing a key code, it schedules a higher-level job to process the input via the executive, using `NOVAC` and a 2CADR (for example, Luminary099 uses `CAF CHRPRIO` then `TC NOVAC` and enqueues `2CADR CHARIN`).

This makes the interrupt handler itself a thin “front end” that captures the event and then uses the executive to do more expensive processing outside of the interrupt context.

### UPRUPT

In Luminary099, `UPRUPT` explicitly turns on the uplink activity lamp using channel `DSALMOUT` bit 3 (`BIT 3 OF CHANNEL 11` is described in the I/O channel bit descriptions). It also performs “triple char redundancy” checks and uses a lockout flag (`UPLOCKFL`, which is `BIT4` of `FLAGWRD7` per `FLAGWORD_ASSIGNMENTS.agc`) to prevent further uplink activity after a bad code until an “ERROR RESET” code is received.

The high-level behavior is documented in the comments in `KEYRUPT_UPRUPT.agc` itself, and the channel/bit semantics are grounded in `INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`.

## I/O channels and bit meanings

The most directly readable channel-level documentation in this repo is:

- [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc)

This file documents, among other things:

- `SUPERBNK` (channel 7) and how it selects fixed memory bank extensions.
- `DSALMOUT` (channel 11) and specific bit meanings, such as bit 2 for the “computer activity lamp” and bit 3 for the “uplink activity lamp”.
- `MNKEYIN` (channel 15) for DSKY keyboard key code input.
- `DNTM1` and `DNTM2` (channels 34 and 35) as downlink serialization outputs.

Symbolic channel names used throughout the code are grounded in erasable assignments in `Luminary099/ERASABLE_ASSIGNMENTS.agc` (see the “INPUT/OUTPUT CHANNELS” section).

## Where to go next

To connect interrupts and I/O to higher-level control flow, see:

- [Execution Model](execution-model.md) for executive job admission (`NOVAC`, `FINDVAC`) used by interrupt handlers.
- [Subsystems: DSKY, uplink, and downlink touchpoints](subsystems/dsky-uplink-downlink.md) for how these signals map into display/uplink processing.
