# Changelog

All notable changes to the Ravenhelm Development Operations Methodology (RDOM) are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] — 2026-12-11

### Changed

- **Relicensed to Apache-2.0.** `LICENSE` is now the unmodified Apache License, Version 2.0. The prior RDOM Community License 1.0 reserved commercial redistribution, derivative publication, training, and certification; those restrictions are withdrawn. This resolves the conflict with the Apache-2.0 colophon printed in earlier PDFs.
- Added `NOTICE` and `TRADEMARK.md`. Apache-2.0 grants no trademark rights (§6); `TRADEMARK.md` states the permitted uses of the Ravenhelm, RDOM, and book-title marks and reserves certification, accreditation, and training programs to Ravenhelm LLC.
- Removed private infrastructure codenames and internal tracker identifiers from the reader-facing manuscript; operational receipts are now described by function rather than by internal system name.
- Rebuilt both PDF editions from the corrected text and stamped them 2026-12-11.

## [1.0.0] - 2026-11-17

### Added

- Rewrote and expanded all 18 core chapters and Appendix A as Book II of *The Ravenhelm Operations Methodology* (*The Sovereign Engineering Trilogy: RLOM · RDOM · RROM*) grounded in real production receipts (64,114 total words).
- Standardized operational terminology across all chapters: The Topological Work Hierarchy (Chapter 04), The Four Operational Contracts (Chapter 05), The Four-Dimensional Engineering Scorecard (Chapter 06), and Ceremonies of Truth: Quarterly Invariant Review, Monthly Architecture Review, and the Daily Fleet Sweep (Chapter 07).
- Built publication-grade PDF editions in both light (`RDOM-v1.0.0.pdf`) and dark (`RDOM-v1.0.0-dark.pdf`) modes using Typst and Pandoc.
- Added automated compilation script `scripts/build-pdf.py` conforming to Ravenhelm digest typography (Source Serif 4 + IBM Plex Mono).

### Fixed

- The license surface is consistent again: README and `CITATION.cff` now describe the RDOM Community License 1.0 that `LICENSE` actually grants, instead of claiming Apache-2.0.
- `CODEOWNERS` names RDOM and its real paths instead of RLOM's.
- Added the `docs/architecture/decisions/` ADR template that `AGENTS.md` and `docs/README.md` already referenced.
- The CI compile check writes and tests `build/rdom.md`, not `build/rlom.md`.
- README no longer inlines the twenty-four-principle table; the canon is linked from Chapter 3, and a start-here path was added.

## [v1.0.0-draft] - 2026-11-17

### Added

- Initial repository setup and complete 18-chapter document skeleton.
- Ratified the 24 Numbered Principles (`DP-1`..`DP-24`).
- Incorporated the Topological Work Hierarchy (Strategic Invariant to Atomic Commit).
- Incorporated the Four Operational Contracts (Repository Law, Cadence Ledger, Architecture Record, and Fleet Custody).
- Incorporated the Four-Dimensional Engineering Scorecard (Faster, Bigger, Cheaper, Effective).
- Incorporated the Ehwaz Doctrine (ᛖ) for topological wave scheduling and Critical Chain planning.
- Incorporated Six Sigma TDD wave boundaries and JIT progressive elaboration.
- Incorporated DRY planning-time hoisting and anti-snowflake protocols.
- Incorporated Workspace Custody (`.bare/` worktrees) and the EAT zero-waste context substrate.
- Added Appendix A: Presales, Solution Architecture & DemoOps Integration.
