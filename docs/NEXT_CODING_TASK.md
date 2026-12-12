# Next coding task: Phase 0 compatibility spike

**Task ID:** P0-01 / P0-02
**Status:** Ready for planning; external sample dependencies may block execution.

## Objective

Produce evidence that SeatCanvas can import the requested SeatLayer published-chart export and correlate a seat hold through LatePoint Events without replacing LatePoint checkout or modifying LatePoint core files. This is a compatibility spike, not production plugin implementation.

## Scope

1. Read the approved development plan and current task board.
2. Identify the exact SeatLayer JSON sample files available to the project. If no real published-chart export is present, record the required sample as a blocker; do not fabricate a fixture and call it compatible.
3. Draft a field-mapping matrix for supported chart objects and unsupported properties. Separate full chart export from Venue Spec JSON.
4. With a clean official, licensed LatePoint package, prototype the custom seat-step insertion and the cart/order-intent/order/paid-registration correlation. Keep all SeatCanvas data in a sidecar; do not patch LatePoint files or store credentials.
5. Write a concise Phase 0 decision report with the hook/version matrix, diagrams or sequence notes, test cases and remaining risks. Update `docs/TASKS.md` with evidence-based statuses.

## Acceptance criteria

- The report distinguishes observed behavior from assumptions and links exact source or test evidence.
- A real SeatLayer published JSON export has either been validated against the proposed import mapping or is clearly marked **Blocked pending sample**.
- LatePoint flow is traced through event ID, selected ticket quantity, server hold reference, order, paid registration and cancellation/refund. `latepoint_booking_created` is not used as proof of payment.
- The modified uploaded LatePoint archive is not executed, committed or used as the clean integration dependency.
- No production data, credentials, license keys or customer data are added to the repository.
- A development report is saved under `reports/development/` and the work is pushed on a task branch with a pull request.

## Out of scope

Do not build the full chart editor, templates, importer UI, payment system, ticketing system, 3D renderer or future Booknetic/Amelia/Jet Appointment/form adapters in this spike. Do not change the product plan or plugin license without manager/user approval.
