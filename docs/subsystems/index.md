# Key Subsystems (Deep Dives)

## Purpose

These pages focus on a small number of runtime subsystems that appear repeatedly across the Luminary099 and Comanche055 decks. Each deep dive is grounded in specific files and label names so you can jump directly into the listing.

## Subsystems covered

### Executive and WAITLIST scheduling

The executive (`EXECUTIVE.agc`) admits and switches jobs; WAITLIST (`WAITLIST.agc`) schedules delayed tasks and dispatches them from the `T3RUPT` interrupt.

- [Executive & Waitlist](executive-waitlist.md)

### Restarts and fresh start

Luminary099 provides a clear view into the restart pipeline: initialization (`STARTSUB`), restart entry (`GOPROG`), restart engine (`RESTARTS`), and restart tables (`RESTART_TABLES.agc`).

- [Restarts & Fresh Start](restarts.md)

### DSKY, uplink, and downlink touchpoints

The keyboard and uplink interrupts (`KEYRUPT1`, `UPRUPT`) connect input events to executive-scheduled processing (for example `CHARIN`). Downlink is represented via channel definitions and downlink-related erasables.

- [DSKY, uplink, and downlink](dsky-uplink-downlink.md)

## Diagrams

Subsystem diagrams are collected in [docs/diagrams.md](../diagrams.md).
