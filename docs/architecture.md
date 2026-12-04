# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `rental_kit_availability_solver/server.py` | RK-01 | Loopback entry point and static resource allowlist. |
| `rental_kit_availability_solver/contracts.py` | RK-01 | Define rental items, roles and time blocks. |
| `rental_kit_availability_solver/kits.py` | RK-02 | Enumerate complete item kits. |
| `rental_kit_availability_solver/search.py` | RK-03 | Optimize the full booking calendar. |
| `rental_kit_availability_solver/oracle.py` | RK-04 | Compare every small calendar outcome. |
| `rental_kit_availability_solver/browser.py` | RK-05 | Build the rental desk calendar. |
| `rental_kit_availability_solver/verification.py` | RK-06 | Connect offline calendar replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
