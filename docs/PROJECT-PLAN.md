# Rental Kit Availability Solver

Phase 1 of [the program](https://github.com/jortega0033/rental-kit-availability-solver/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Promise a complete kit | Assign one distinct item to every role | The worked case accepts both complete bookings |
| Explain a missing item | Show service or turnaround conflicts in the calendar | The blocked camera moves the second booking to C2 |
| Share the booked plan | Save the checked calendar and its inputs | Reopen and export the same unit assignments |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses up to 12 requests, 24 items, four roles per kit and integer minutes. Requests have fixed start and end times. Search caps report a bound.

### Core method

1. Each item has an identity, compatible roles, substitution costs, a turnaround duration and pinned service or rental blocks. Extend a requested item interval from start through end plus turnaround. Use half-open intervals so touching blocks are allowed.
2. Enumerate complete item assignments for each request by backtracking over its roles. A kit cannot reuse one item in two roles. Search over such kits or skip a request, updating per-item calendars. Optimize accepted requests first and substitution cost second. Retain the lexicographically first valid witness on a tie.
3. Prune using the count of remaining requests and accrued nonnegative cost. When capped report the best feasible calendar and the upper count bound. A separate enumerator and interval check verify each picked item and complete accepted kit.

### Data contracts

- Unit holds ID, role costs, blocked ranges and turnaround. Request holds start, end and ordered role IDs.
- Calendar result has accepted requests, role assignments, substitution totals, proof status and revision.

### Local workflow and failure boundaries

Open the two-booking case, see why C2 is used, change the service block, and export the revised calendar. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Two bookings [0,4) and [5,8) each need camera and stand. Camera C1 is the primary, C2 costs one as a substitute, and C1 is in service [5,9). Turnaround is one minute. Both bookings fit with C2 in the second and total substitution cost one.
2. Stand S1 can serve both requests because its first effective interval ends at minute five. Starting the second request at minute four forces another stand or rejects it.
3. An order that has a camera but no available stand remains open and reserves no items.

Match exact accepted count and substitution cost on 270 exhaustive calendars. The worked case accepts two requests for cost one.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/rental-kit-availability-solver/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact accepted count and substitution cost on 270 exhaustive calendars. The worked case accepts two requests for cost one.
2. Verify every kit, interval and shared item independently. A missing stand or overlapping turnaround invalidates the plan.
3. In offline Chrome, open both bookings, edit the service window and reopen and export the same verified calendar.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 RK-01 Define rental items, roles and time blocks | The current scaffold | 13 |
| 2 | #3 RK-02 Enumerate complete item kits | #2 RK-01 | 13 |
| 3 | #4 RK-03 Optimize the full booking calendar | #3 RK-02 | 16 |
| 4 | #5 RK-04 Compare every small calendar outcome | #2 RK-01 | 13 |
| 5 | #6 RK-05 Build the rental desk calendar | #4 RK-03 | 13 |
| 6 | #7 RK-06 Connect offline calendar replay and export | #5 RK-04, #6 RK-05 | 13 |

Freeze inputs in RK-01. The engine follows RK-02 and RK-03. Reference work in RK-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
