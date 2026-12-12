# SeatCanvas — WordPress Seat Chart Builder

![SeatCanvas premium 3D logo mark](assets/seatcanvas-logo-mark-3d.png)

SeatCanvas is planned as a WordPress plugin for creating reusable seating charts, importing supported SeatLayer JSON exports, and presenting accessible 2D/3D seat pickers. LatePoint Events is the first booking integration target. The plugin source has not been implemented yet; this repository currently contains the product plan, identity assets and agent workflow.

## Start here

- [SeatCanvas WordPress plugin development plan](docs/seatcanvas-wordpress-plugin-development-plan-bn.md) — Bengali product scope, editor settings, data architecture, SeatLayer import, LatePoint integration, QA gates and roadmap.
- [Coding agent instructions](AGENTS.md) — implementation, testing, reporting and GitHub workflow.
- [Project manager agent instructions](PROJECT_MANAGER_AGENT.md) — planning, review, QA, evidence and next-task workflow.
- [Task board](docs/TASKS.md) — initial Phase 0 backlog.
- [Next coding task](docs/NEXT_CODING_TASK.md) — current implementation assignment.
- [Development and QA report conventions](reports/README.md).

## Brand assets

- `assets/seatcanvas-logo-mark-3d.png` — primary transparent 3D symbol.
- `assets/seatcanvas-logo-mark-compact.png` — compact transparent app/icon variant.

Both files are symbol marks without generated lettering. Render the exact `SeatCanvas` wordmark as normal text in product interfaces and documentation.

## Working agreement

Coding agents work on task-specific branches, run the available checks, write a dated development report, push their branch, and open a pull request. The project manager reviews the diff and evidence before merging. Do not commit credentials, WordPress configuration, private customer data, or vendor plugin archives.

The final plugin license has not been selected. No license file or distribution terms are implied by this planning repository.
