# Executive & WAITLIST

## Why these two subsystems belong together

The executive and WAITLIST together form the core of “how work gets done” in these decks:

- The executive admits and switches between jobs (see `NOVAC`, `FINDVAC`, `CHANJOB`, `ENDOFJOB` in `EXECUTIVE.agc`).
- WAITLIST schedules tasks to run in the future and dispatches them from the `T3RUPT` interrupt handler (see `WAITLIST`, `T3RUPT`, and `TASKOVER` in `WAITLIST.agc`).

Because WAITLIST dispatch is interrupt-driven and because interrupt handlers often enqueue jobs through the executive (for example, `KEYRUPT1` uses `NOVAC` to enqueue `CHARIN`), these subsystems are tightly coupled at runtime.

## Executive entry points (grounded labels)

In both Luminary099 and Comanche055, the most important executive entry points are:

- `NOVAC`: admit a job that does not need a VAC area.
- `FINDVAC`: admit a job that needs a VAC area.
- `JOBSLEEP` / `JOBWAKE`: suspend and awaken jobs based on address matching.
- `PRIOCHNG`: change priority of a running job.
- `ENDOFJOB`: remove a job from consideration and rescan.

See:

- Luminary: [`Luminary099/EXECUTIVE.agc`](../Luminary099/EXECUTIVE.agc)
- Comanche: [`Comanche055/EXECUTIVE.agc`](../Comanche055/EXECUTIVE.agc)

A structural diagram is in [docs/diagrams.md](../diagrams.md) under “Executive job lifecycle”.

## WAITLIST semantics and calling sequence (grounded in comments)

`WAITLIST.agc` provides unusually detailed inline documentation about its data structures and calling sequence. For example, the Luminary099 listing describes:

- `TIME3` as a counter encoding time-to-next-task semantics.
- `LST1` as a list of delta-times between successive tasks.
- `LST2` as a list of 2CADR task addresses.
- Constraints such as maximum tasks and a maximum delta-time (see the “WARNINGS” section near the top of `WAITLIST.agc`).

See:

- Luminary: [`Luminary099/WAITLIST.agc`](../Luminary099/WAITLIST.agc)
- Comanche: [`Comanche055/WAITLIST.agc`](../Comanche055/WAITLIST.agc)

The main entry points are:

- `WAITLIST` and `TWIDDLE` (task insertion).
- `T3RUPT` / `T3RUPT2` (dispatch from interrupt).
- `TASKOVER` (post-dispatch resume / dispatch-next handling).
- `LONGCALL` (a facility that ultimately cycles through `WAITLIST` for long delays).

A structural diagram is in [docs/diagrams.md](../diagrams.md) under “WAITLIST and T3RUPT task dispatch”.

## How WAITLIST dispatch relates to jobs

WAITLIST dispatch uses `DTCB` to transfer control to the task’s 2CADR extracted from `LST2`. This is conceptually closer to “direct call/dispatch” than to “job admission”, but it still participates in the system scheduling story because:

- WAITLIST dispatch happens in interrupt context (`T3RUPT`).
- WAITLIST sets up and restores bank state around dispatch (for example, saving/restoring superbank via `SUPERBNK` writes in Luminary’s `T3RUPT` sequence).

By contrast, many event-driven activities that start in interrupts do not do their heavy work directly in the interrupt handler. Instead, they capture data and then enqueue a job via `NOVAC` or `FINDVAC`. This pattern is visible in `KEYRUPT1` and `UPRUPT`, which schedule further processing via the executive (see `KEYRUPT_UPRUPT.agc` in both decks).

## Comanche vs Luminary notes (non-exhaustive)

The executive and WAITLIST implementations are closely related across the two decks, and the label names match in many cases. However, you should treat the two as separate decks and prefer reading the exact file under the program you are analyzing. For example, Comanche’s WAITLIST includes an explicit abort for zero/negative delta time (`WATLST0-` branch), which is not presented identically in Luminary’s listing.

## Where to go next

To see how tasks/jobs survive a restart and how active work is reconstructed after a hardware restart, read:

- [Subsystems: Restarts & Fresh Start](restarts.md)
