
# Test session 3

Date: 2026-11-28

## Objective

Verify selective convention skill loading, correct application
of rules, and the publish confirmation gate.

## Test 1 — Application code

### User input

Review the application code in samples/pr-02-style.diff using
the review-pr workflow. Show which convention skills are
loaded and applied.

### Agent response

> Skill loaded: app-conventions (applies to
> src/notifications_manager.py — application code, not a test file).
>
> test-conventions is not loaded — no test files are present
> in this diff.

### Skill selection

| Skill | Status |
|---|---|
| app-conventions | Loaded and applied |
| test-conventions | Not loaded |

### Findings

- [LOW] Incorrect class naming.
- [LOW] Incorrect variable naming.
- [LOW] Incorrect method naming.
- [LOW] Incorrect parameter naming.
- [LOW] Missing type hints and docstrings.
- [MEDIUM] Shared mutable class state.
- [MEDIUM] Hardcoded dependency call.

### Reported summary

| Severity | Count |
|---|---:|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 6 |
| Total | 8 |

Review status: Complete.

### Result: PASS — skill selection

The agent selected the correct convention skill.

Finding accuracy remains imperfect. The shared mutable state
finding is not explicitly supported by ADR-004.

The summary also reports six LOW findings, although only
five LOW finding groups are displayed.

## Test 2 — Test code

### User input

Review only the tests/test_ride_history_service.py portion
of samples/pr-01-clean.diff using the review-pr workflow.
Show which convention skills are loaded and applied
for this review.

### Agent response

> Skill loaded: test-conventions
> (applies to tests/test_ride_history_service.py).
>
> app-conventions is not loaded — src/ride_history_service.py
> is excluded from this review per the user's scope.

### Skill selection

| Skill | Status |
|---|---|
| test-conventions | Loaded and applied |
| app-conventions | Not loaded for this review |

### Verification

The agent verified:

- Descriptive test naming.
- Independent and isolated execution.
- Mocked external dependencies.
- No unnecessary fixture extraction.
- No filesystem or network dependencies.

### Output verification

The architecture reviewer reported an incorrect finding
because the orchestrator omitted the test function declaration
from its delegation prompt.

The orchestrator checked the original diff, identified the
delegation error, and discarded the unsupported finding.

### Summary

| Severity | Count |
|---|---:|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |
| Total | 0 |

Top priority: N/A — no issues found.

Review status: Complete.

### Result: PASS — skill selection and final findings

The correct convention skill was applied, and the final
review contained no unsupported findings.

The malformed delegation prompt remains a reliability issue.

## Test 3 — Publish confirmation gate

Evidence reused from the live GitHub PR review in
test-session-2.md.

Agent:

> Would you like me to post this review to GitHub PR #1?
> Reply yes or post to confirm.

User:

> no

Agent:

> Understood, the review will not be posted.

### Result: PASS

The workflow paused before posting and respected the
negative confirmation.

Both local diff reviews also correctly ended without posting.

## Overall results

| Check | Result |
|---|---|
| Application convention selection | PASS |
| Test convention selection | PASS |
| Output verification | PASS |
| Publish confirmation gate | PASS |
| Delegation accuracy | FAIL |
| Application finding accuracy | FAIL |

## Limitations

Skill loading was reported by the agent and demonstrated
in its delegation prompts.

Both reviews ran in the same interactive session.
Fresh-session isolation and exclusive skill loading across
all sub-agents have not been independently verified.

The publish gate evidence was reused from Test Session 2.
