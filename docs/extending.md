# How to Extend

## Extending this wiki (docs)

The `/docs` wiki is plain Markdown and is meant to be extended incrementally. The safest way to add new material is to add a new page and link it from [`docs/index.md`](index.md), and to ensure that every major claim is grounded in a specific file and label name.

A useful pattern for grounded additions is:

1. Name the subsystem and the exact labels you are describing.
2. Link to the source file(s) where those labels appear.
3. If you add a diagram, place it in [`docs/diagrams.md`](diagrams.md) and link to it from your new page.

## Extending the transcribed source (code changes)

This repository’s stated goal is fidelity to the original scans, and contributions are primarily expected to correct discrepancies between the transcription and the scans. The authoritative guidelines are in [`CONTRIBUTING.md`](../CONTRIBUTING.md).

That file emphasizes that comments must match scans exactly, that formatting matters (tab indentation, tab width 8), and that proofing should be done against the scanned listings referenced by the project.

## Adding a new module file (archive hygiene)

If you need to add a missing listing file (for example, a scan page that was not transcribed), the repo’s organizational model is “split into manageable chunks and rejoin via includes”. In practical terms, that means:

- Place the file under the correct program directory (`Comanche055/` or `Luminary099/`).
- Ensure it is included in the correct place in the deck by editing the program’s `MAIN.agc` include list:
  - Luminary: [`Luminary099/MAIN.agc`](../Luminary099/MAIN.agc)
  - Comanche: [`Comanche055/MAIN.agc`](../Comanche055/MAIN.agc)

If the new file should appear in the program index, update the program’s `README.md` index table accordingly (see [`Luminary099/README.md`](../Luminary099/README.md) and [`Comanche055/README.md`](../Comanche055/README.md)).

## What this wiki does not do

This wiki does not define a canonical local build process for the decks, because compilation is intended to be done using the external Virtual AGC toolchain (as described in the repo’s top-level `README.md`). If you want to add build automation, treat it as a separate effort and keep archival fidelity as the primary constraint.
