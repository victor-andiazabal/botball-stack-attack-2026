# Botball 2026: Stack Attack (work in progress)

Strategy and code for Rochambotics' entry in the 2026 Botball "Stack Attack" competition, a warehouse-logistics game on an 8'×8' board: two fully autonomous robots sort crates, collect drums and poms, and deliver to scoring zones in 120 seconds, with end-of-match position multipliers.

## Design

Everything started from a **points-per-second analysis** of the rulebook. Sorted drums on storage posts came out around 53 pts/s, more than double the next task, which drove a two-robot split:

- **Robot A, "The Sorter":** cube sorting + pallet delivery to the loading dock
- **Robot B, "The Collector":** drum collection + pom management

Each robot runs two routines: one for unopposed seeding rounds, one for head-to-head double elimination. Both end every match parked in multiplier zones.

## Status

Season in progress. Code lands here as it stabilizes; results and a post-mortem after the competition, including what broke.
