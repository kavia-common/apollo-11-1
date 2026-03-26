# Apollo 11 AGC Docs Wiki

## What this is

This wiki documents the contents of this repository as an archive of transcribed Apollo 11 Apollo Guidance Computer (AGC) source listings for the Command Module (Comanche055 / Colossus 2A) and the Lunar Module (Luminary099 / Luminary 1A). It focuses on how the repository is structured, how to navigate the listings, and how the major runtime subsystems work (executive, waitlist, interrupts, restarts), with every significant claim grounded in specific files and routine/label names that exist in the tree.

If you are looking for background and attribution, start with the repository landing page at [`README.md`](../README.md), and the per-program indices at [`Comanche055/README.md`](../Comanche055/README.md) and [`Luminary099/README.md`](../Luminary099/README.md).

## Table of contents

## Overview

The overview explains how the monolithic builds are represented as include-based modules, and how to start reading.

- [Overview](overview.md)
- [Directory & File Index](directory-file-index.md)

## Architecture

These pages describe the “shape” of the software as represented in the listings: the two program trees, the include ordering, and the key runtime subsystems you will see repeatedly.

- [Architecture](architecture.md)
- [Program Flow Maps](program-flow-maps.md)
- [Mermaid diagrams (collected)](diagrams.md)

## Build & Tooling

This repo is primarily a transcription/archive; compilation is typically performed using the external Virtual AGC toolchain (yaYUL). This section documents what is (and is not) in this repo regarding building.

- [Build & Tooling](build-tooling.md)

## Runtime model (how it “runs”)

These pages explain how execution, scheduling, interrupts, I/O, and restarts are implemented in the listings.

- [Memory Model](memory-model.md)
- [Execution Model](execution-model.md)
- [Interrupts & I/O](interrupts-io.md)

## Key subsystem deep dives

These pages go deeper into specific subsystems, with links to the key files and labels.

- [Subsystems index](subsystems/index.md)
- [Executive & core-set scheduling](subsystems/executive-waitlist.md)
- [Restarts & fresh start](subsystems/restarts.md)
- [DSKY, uplink, and downlink touchpoints](subsystems/dsky-uplink-downlink.md)

## Reference

These pages provide a reference-oriented view of routines/labels and terminology used throughout the wiki.

- [Routine / label reference](routine-reference.md)
- [Glossary](glossary.md)

## Contributing / extending

This section explains how to extend the documentation or add new analysis without breaking the archival/transcription goals of the repository.

- [How to extend](extending.md)
