# Quality sweeps

This branch keeps every quality sweep of this project for good.
A sweep is a regular scan of the code for things to clean up.
GitHub deletes each sweep's own files (its artifacts) after 90 days at most, so the Neev runner copies them here (docs/decisions 1253, 2751 and 3658).
Each sweep is `sweeps/<date>-<commit>.sarif` (its SARIF log, the standard file format for analysis findings) or, from before the sweep wrote one, `sweeps/<date>-<commit>.md`.
The tables below are the Markdown sweeps'; `neev-dashboard`'s Sweeps page shows every sweep.
The runner writes this file again at each sweep, so don't edit it by hand.

## Trend

How many findings each sweep had, oldest first.
A signal is one kind of finding, numbered S1, S2 and so on; each column is one signal in one language.
The last column is graph verify's count.
Graph verify checks the code graph (the map of which file uses which) against the code itself: how many links agree and how many differ.

| Sweep | S3 markdown | S3 yaml | S12 markdown | S19 json | Total | Verify |
|---|---|---|---|---|---|---|
| [2026-11-23, 72f1f04](sweeps/2026-11-23-72f1f04.md) | 26 | 9 | 1 | 1 | 37 | 0 agree, 0 differ |

## Outcomes

What was done about each sweep's findings, per signal, oldest first.
Proposed is how many findings have an issue.
Of those, Fixed were fixed, Kept were left on purpose (closed as not planned) and Open still wait (for approval, or for the work).
Each sweep's page lists its findings' issues.
`gh-board smells` shows how often each signal's issues are approved.

| Sweep | Signal | Findings | Proposed | Fixed | Kept | Open |
|---|---|---|---|---|---|---|
| [2026-11-23, 72f1f04](sweeps/2026-11-23-72f1f04.md) | S3 | 35 | 0 | 0 | 0 | 0 |
| [2026-11-23, 72f1f04](sweeps/2026-11-23-72f1f04.md) | S12 | 1 | 0 | 0 | 0 | 0 |
| [2026-11-23, 72f1f04](sweeps/2026-11-23-72f1f04.md) | S19 | 1 | 0 | 0 | 0 | 0 |

## Sweeps

- [Quality sweep, 2026-11-23, 72f1f04](sweeps/2026-11-23-72f1f04.md): 37 finding(s)
