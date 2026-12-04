# Rental Kit Availability Solver

Small equipment rental kit booking and turnaround. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8854/ in Chrome.

    python -m rental_kit_availability_solver serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline kit assignment engine from exact interval packing and checked booking plans. Extend it to substitutions, multi-day inventory moves, locked orders and reproducible late-return replans.

**Score.** Count wrong accepted-booking totals, substitution costs and invalid kit assignments against independent exhaustive cases. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Assign complete rental kits and prove the calendar fits. Match exact accepted count and substitution cost on 270 exhaustive calendars. The worked case accepts two requests for cost one. | 81 | [#1](https://github.com/jortega0033/rental-kit-availability-solver/issues/1) |
| 2 | Richer substitutions. Sixty compatibility fixtures match exhaustive kit choices. | 88 | [#9](https://github.com/jortega0033/rental-kit-availability-solver/issues/9) |
| 3 | Late-return replanning. Eighty change histories reproduce all affected reservations. | 91 | [#10](https://github.com/jortega0033/rental-kit-availability-solver/issues/10) |
| 4 | Moves between storage sites. Fifty small movement calendars match reference capacity checks. | 87 | [#11](https://github.com/jortega0033/rental-kit-availability-solver/issues/11) |
| 5 | Locked and split orders. Seventy pinned cases preserve locked bookings and match optimum for remaining ones. | 89 | [#12](https://github.com/jortega0033/rental-kit-availability-solver/issues/12) |
| 6 | Batch audit exports. Thirty calendar snapshots replay all assigned item IDs and conflicts. | 91 | [#13](https://github.com/jortega0033/rental-kit-availability-solver/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 527 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/rental-kit-availability-solver/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
