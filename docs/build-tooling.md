# Build & Tooling

## What is (and is not) in this repository

This repository is primarily a historical archive and transcription of Apollo 11 AGC source listings for Comanche055 and Luminary099. It contains the program decks and the include ordering (`MAIN.agc` files), but it does not attempt to provide a self-contained build system.

The top-level repository `README.md` explicitly directs compilation-related questions to the external Virtual AGC project, and identifies the assembler as yaYUL (see [`README.md`](../README.md), sections “Compiling” and “Attribution”).

## External toolchain (Virtual AGC / yaYUL)

If you want to assemble these decks, the intended toolchain is the Virtual AGC project and its yaYUL assembler. This repo’s sources were adapted to assemble with yaYUL, because the original assemblers (YUL and GAP) are not available in this repository (see the “Background” sections in [`Comanche055/README.md`](../Comanche055/README.md) and [`Luminary099/README.md`](../Luminary099/README.md)).

This wiki does not provide build commands, because the authoritative instructions and evolving tooling live in Virtual AGC, not in this repo. Use this repo as an input deck and consult Virtual AGC documentation for assembly steps.

## Editor and formatting expectations (for contributors)

Because the transcription emphasizes fidelity to scanned listings, formatting matters. The repository contribution guide recommends tab indentation, a tab width of 8, and trimming trailing whitespace (see [`CONTRIBUTING.md`](../CONTRIBUTING.md), section “Formatting”). If you are editing `.agc` sources, those conventions help keep the deck consistent and reduce diff noise.
