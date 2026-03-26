# DSKY, Uplink, and Downlink Touchpoints

## Scope and grounding

This page is intentionally scoped to touchpoints that are explicitly visible in the transcribed listings available in this repository. It does not attempt to provide a full DSKY user-interface manual. Instead, it shows where keyboard input, uplink activity, and downlink serialization appear in code and in channel/flag definitions.

## Keyboard input: KEYRUPT1 and MNKEYIN

The DSKY keyboard input path is visible in the `KEYRUPT1` interrupt handler:

- Luminary: [`Luminary099/KEYRUPT_UPRUPT.agc`](../Luminary099/KEYRUPT_UPRUPT.agc)
- Comanche: [`Comanche055/KEYRUPT_UPRUPT.agc`](../Comanche055/KEYRUPT_UPRUPT.agc)

In both decks, `KEYRUPT1` masks input from the `MNKEYIN` channel (`RAND MNKEYIN`) to capture the key code. The `MNKEYIN` channel is documented as “key code input from keyboard of DSKY” and uses bits 1–5 in the channel description listing:

- [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc), channel 15 (`MNKEYIN`)

## From interrupt to processing: enqueuing CHARIN via NOVAC

A key architectural pattern in these listings is that an interrupt handler captures minimal input and then schedules a job via the executive rather than doing full processing inside interrupt context.

In Luminary099 `KEYRUPT1`, after capturing the key code, the handler calls `NOVAC` with a priority and enqueues a 2CADR:

- It loads `CHRPRIO`, calls `NOVAC`, and enqueues `2CADR CHARIN`.

This grounds two important facts:

1. Keyboard processing is treated as “job work” admitted through the executive (see `NOVAC` in [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)).
2. The higher-level key processing entry point is a routine label named `CHARIN`, which is referenced as a 2CADR target.

The wiki does not claim where `CHARIN` is implemented beyond what is visible here, because this page is focused on the touchpoint itself: `KEYRUPT1` explicitly schedules it.

## Uplink activity: UPRUPT, DSALMOUT bit 3, and UPLOCKFL

The uplink interrupt handler `UPRUPT` also lives in `KEYRUPT_UPRUPT.agc`. In Luminary099 it turns on the uplink activity lamp by writing to `DSALMOUT` with bit 3 set:

- `CAF BIT3` followed by `WOR DSALMOUT`

The meaning of bit 3 in `DSALMOUT` is documented in:

- [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc), channel 11 (`DSALMOUT`), “BIT 3 LIGHT UPLINK ACTIVITY LAMP”.

Luminary099’s `UPRUPT` also contains logic to lock out further uplink activity on bad codes by setting a lock flag, and to clear that lock only when an “ERROR RESET” code arrives. The lock flag is `UPLOCKFL`, defined as bit 4 of flagword 7:

- [`Luminary099/FLAGWORD_ASSIGNMENTS.agc`](../Luminary099/FLAGWORD_ASSIGNMENTS.agc), `UPLOCKFL = 116D` and `UPLOCBIT = BIT4`

This provides a grounded connection between:

- a runtime behavior (lockout in `UPRUPT`)
- a named flag (`UPLOCKFL`)
- the flagword assignment documentation.

## Downlink serialization touchpoints: DNTM1/DNTM2 and downlink erasables

The downlink output channels are explicitly documented in the channel description listing:

- `CHANNEL 34 DNT M1; OUTPUT CHANNEL; DOWNLINK 1`
- `CHANNEL 35 DNT M2; OUTPUT CHANNEL; DOWNLINK 2`

See [`Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc`](../Luminary099/INPUT_OUTPUT_CHANNEL_BIT_DESCRIPTIONS.agc).

The erasable assignments listing shows downlink-related erasable storage, including symbols such as `DNLSTCOD` and `DNTMBUFF` in the “DOWNLINK STORAGE” section:

- [`Luminary099/ERASABLE_ASSIGNMENTS.agc`](../Luminary099/ERASABLE_ASSIGNMENTS.agc), “DOWNLINK STORAGE” region

Additionally, fresh start/restart initialization explicitly sets downlink-related state (for example, Luminary’s `FRESH_START_AND_RESTART.agc` sets `DNLSTCOD` during fresh start and during restart initialization):

- [`Luminary099/FRESH_START_AND_RESTART.agc`](../Luminary099/FRESH_START_AND_RESTART.agc)

## Where to go next

- For the interrupt-level context and how `KEYRUPT1` and `UPRUPT` are reached from the fixed-fixed lead-in, see [Interrupts & I/O](../interrupts-io.md).
- For the scheduling mechanism used by `KEYRUPT1` (`NOVAC`), see [Execution Model](../execution-model.md).
