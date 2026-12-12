# Reports

Every implementation task must include a dated report in `development/`. QA reviews belong in `qa/`. Optional milestone summaries belong in `progress/`.

## Development report template

```markdown
# Development report: <task ID and title>

- Date:
- Branch / commit / pull request:
- Task ID:
- Environment: WordPress, PHP, database, LatePoint and browser versions as applicable.

## Acceptance criteria

| Criterion | Status | Evidence |
|---|---|---|
| ... | Pass / Fail / Blocked / Not tested | Link or command output |

## Changes

- ...

## Checks run

| Command or test | Result | Notes |
|---|---|---|
| ... | Pass / Fail / Not run | ... |

## Known gaps and risks

- ...

## Next suggested task

- ...
```

## Evidence rules

Report only work present in the named branch/commit. Include exact commands and actual outputs or artifact links. Label unrun tests **Not run** and environment blockers **Blocked**. Redact credentials, session tokens, customer details and other sensitive data from screenshots and logs. A coding report does not replace the independent QA review.
