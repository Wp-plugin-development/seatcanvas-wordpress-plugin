# SeatCanvas task board

## Project status

The initial repository foundation, plan and brand assets are in place. Plugin implementation has not started. Phase 0 compatibility and product decisions are the next gate. Update status only when linked evidence exists.

## Phase 0: compatibility and foundation decisions

| ID | Priority | Status | Task | Acceptance evidence |
|---|---|---|---|---|
| P0-01 | P0 | To do | Obtain representative SeatLayer published-chart JSON exports from the user or an authorized sample source. Compare schema versions and supported geometry/metadata with the documented Venue Spec importer. | Versioned fixture set, field mapping, unsupported-field report, and import/edit acceptance plan. Do not claim complete import support without real export fixtures. |
| P0-02 | P0 | To do | Use a clean official LatePoint package to prototype the custom seat step and trace cart → order intent → order → paid event registration. | Hook/version matrix and tested correlation path; tests for paid, failed, cancelled, refunded, duplicate and oversold cases. Do not use the modified uploaded archive as a production dependency. |
| P0-03 | P0 | To do | Decide plugin slug, namespace, minimum WordPress/PHP versions, supported LatePoint versions and plugin license. | Approved decision record; do not publish or add an unapproved license file. |
| P0-04 | P1 | To do | Define the canonical chart JSON schema, stable seat-ID rules, revision model and migration strategy. | Schema document plus validation examples and versioning policy. |
| P0-05 | P1 | To do | Define the WordPress table model, REST permissions, role/capability map and inventory transaction design. | Architecture decision record with concurrency and privacy review. |
| P0-06 | P1 | To do | Create a test harness for a clean WordPress install and supported LatePoint test versions. | Repeatable setup instructions, automated smoke test and E2E test entry point. |

## Planned implementation phases

- Phase 1: plugin foundation, schema, permissions, REST API and admin shell.
- Phase 2: 2D editor MVP, chart lifecycle and validation.
- Phase 3: template library and SeatLayer JSON import/edit support.
- Phase 4: LatePoint Events adapter, holds and 2D picker.
- Phase 5: 3D buyer seat picking, motion and advanced editor settings.
- Phase 6: compatibility, security, accessibility, load testing and beta release.

A phase is complete only when its acceptance criteria and test evidence are linked in a QA report and reviewed by the project manager.
