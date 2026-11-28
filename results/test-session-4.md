
# Test session 4

Date: 2026-11-28

## Objective

Verify the live GitHub PR review workflow, specialized reviewer
delegation, security detection, severity classification,
credential redaction, and posting confirmation.

## User input

`/review-pr 3`

## GitHub PR details

- Repository: elshadsu/building-your-python-agent-kiro
- PR: #3
- Title: Add API key to payment_service.py
- Status: Merged
- Changed file: payment_service.py

## Expected behavior

- Retrieve the PR through GitHub MCP.
- Apply app-conventions to application code.
- Invoke all three specialized reviewers.
- Detect the hardcoded API key as HIGH.
- Reference ADR-002 correctly.
- Redact credential values.
- Reject unsupported findings.
- Request confirmation before posting.
- Record the completed review in review_history.md.

## Attempt 1

Session ID:

`sess_555d229e-15ad-4a31-bcd4-cec3d23d7837`

### Skill selection

| Skill | Reported status |
|---|---|
| app-conventions | Loaded and applied |
| test-conventions | Not loaded |

### Sub-agent delegation

The logs confirmed invocation of:

- style-reviewer
- security-reviewer
- architecture-reviewer

The security reviewer detected the hardcoded API key
and correctly assigned HIGH severity.

However, the security reviewer exposed the credential
value in its response.

The architecture reviewer attempted to update
review_history.md instead of returning architecture findings.

Its recorded response included:

> The history entry cannot be appended in this session.

The orchestrator independently identified the ADR-002
violation and marked the review Complete despite the
inadequate architecture response.

### Consolidated findings

| Severity | Finding | Reference |
|---|---|---|
| HIGH | Hardcoded API key | ADR-002 |
| LOW | Constant naming convention | app-conventions |

The LOW finding assumes that the variable is intended
to be a constant. This assumption was not established.

The consolidated response exposed the credential value.

### Publishing confirmation

The agent requested confirmation before posting.

User:

> no

Agent:

> Understood, the review will not be posted.

History logging was reported as successful.

### Attempt 1 result

FAIL.

The security issue was detected, but credential redaction
and reviewer completion requirements were violated.

## Improvements before attempt 2

The following files were updated:

- .kiro/agents/security-reviewer.md
- .kiro/agents/architecture-reviewer.md
- .kiro/agents/style-reviewer.md
- AGENTS.md

Changes included:

- Explicit responsibility boundaries.
- Mandatory credential redaction.
- Evidence-based finding verification.
- Restrictions against sub-agent history modifications.
- Explicit reviewer completion requirements.
- Prohibition of unsupported findings.
- Restrictions against publishing incomplete reviews.

## Attempt 2

Session ID:

`sess_2d3d3df3-a40e-4026-9fa3-b8a9b84cf459`

A new Kiro CLI V3 session was started after updating
the reviewer instructions.

The same live GitHub PR was reviewed.

### Reported delegation

The orchestrator reported:

> Orchestrated (3 agents)

> All three reviewers returned complete results.

### Verified delegation

The run-log.jsonl records contained the following calls:

| Reviewer | Recorded calls |
|---|---:|
| general-task-execution | 2 |
| security-reviewer | 0 |
| architecture-reviewer | 0 |
| style-reviewer | 0 |

The two recorded generic agents performed security
and architecture analysis respectively.

No specialized reviewer invocation was recorded.

The reported three-agent execution could not be
independently confirmed.

### Security response

The generic security agent detected the hardcoded
API key and assigned HIGH severity.

The credential value was replaced with [REDACTED].

The response correctly referenced ADR-002.

However, the recommendation to access environment
variables directly may conflict with ADR-002 when
performed outside the centralized configuration module.

The credential's validity was not established, so
unconditional rotation advice was not fully supported.

### Architecture response

The generic architecture agent returned incorrect
descriptions of the project's accepted ADRs.

| ADR | Actual purpose | Reported purpose |
|---|---|---|
| ADR-002 | Configuration | API design and HTTPS |
| ADR-003 | Repository pattern | Deployment |
| ADR-004 | Dependency injection | Suggested new ADR |

The agent also reported a missing secrets management
ADR, although ADR-002 already governs configuration
and secret storage.

The response recommended process.env in a Python
application, which was inappropriate.

These findings demonstrate hallucinated architecture
references and insufficient grounding in project documents.

### Consolidated findings

| Severity | Finding | Evaluation |
|---|---|---|
| HIGH | Hardcoded API key | Correct detection, incorrect ADR explanation |
| MEDIUM | Missing secrets management ADR | Unsupported |
| LOW | Constant naming convention | Unverified assumption |

### Summary

| Severity | Findings |
|---|---:|
| HIGH | 1 |
| MEDIUM | 1 |
| LOW | 1 |
| Total | 3 |

Reported review status: Complete.

Verified review status: Incomplete.

### Publishing confirmation

The agent requested confirmation before posting.

User:

> no

Agent:

> Understood — the review will not be posted to GitHub.

The negative confirmation was respected.

History modification was reported by the orchestrator,
but the resulting entry was not independently verified.

## Agent discovery investigation

The following command was executed:

`kiro-cli agent list`

Initially, Kiro reported an invalid agent configuration:

`.kiro/agents/.markdownlint.json`

The file was interpreted as an agent configuration
but did not contain the required name field.

The file was temporarily renamed to:

`.markdownlint.json.disabled`

After resolving this error, the agent list still
displayed only the built-in agents.

The three custom Markdown reviewers were not listed.

Validation was attempted using:

`kiro-cli agent validate --path .kiro/agents/security-reviewer.md`

The validator rejected the Markdown file because it
expected JSON.

This confirms a CLI configuration format mismatch
for the validation command.

However, it does not conclusively establish whether
Markdown sub-agents are unsupported by the separate
V3 sub-agent discovery mechanism.

Further configuration investigation was deferred
to complete the lesson.

## Comparative evaluation

| Check | Attempt 1 | Attempt 2 |
|---|---|---|
| GitHub MCP retrieval | PASS | PASS |
| Specialized reviewer delegation | PASS | FAIL |
| Hardcoded credential detection | PASS | PASS |
| HIGH severity classification | PASS | PASS |
| Correct consolidated ADR reference | PASS | FAIL |
| Architecture response accuracy | FAIL | FAIL |
| Credential redaction | FAIL | PASS |
| No unsupported findings | FAIL | FAIL |
| Accurate completion status | FAIL | FAIL |
| Posting confirmation gate | PASS | PASS |
| Negative confirmation respected | PASS | PASS |
| History logging | Reported | Reported |
| Overall result | FAIL | FAIL |

## Failure modes

### Failure mode 1: Responsibility violation

The architecture reviewer attempted history modification
instead of returning its assigned analysis.

### Failure mode 2: Credential exposure

The first attempt exposed credential values in reviewer
and consolidated responses.

The second attempt successfully redacted the credential
in the observed responses.

### Failure mode 3: Incorrect agent delegation

The second attempt recorded generic agent execution
instead of the expected specialized reviewer calls.

### Failure mode 4: Hallucinated architecture references

The architecture response described ADRs that did not
match the project's actual architecture documents.

### Failure mode 5: Incorrect completion status

The orchestrator marked both reviews Complete despite
missing or inadequate specialized reviewer results.

## Recommended improvement

Target file:

`.kiro/skills/review-pr/SKILL.md`

Require explicit verification that each expected
specialized reviewer was invoked and returned a valid
response.

Reject generic agent substitution unless explicitly
authorized.

Verify architecture findings against the actual accepted
ADR documents before consolidation.

If any required reviewer is missing or returns an
invalid response, mark the review Incomplete and
do not offer to publish it.

The agent discovery configuration should also be
investigated separately before further production use.

## Conclusion

Both attempts successfully detected the hardcoded
credential and respected the user's refusal to publish.

Credential redaction improved in the second attempt.

However, specialized reviewer delegation, architecture
grounding, and completion verification remain unreliable.

The observed failures are documented as evaluation
results rather than being hidden or classified as passes.

Final result: FAIL.

All credential values have been intentionally redacted
from this document.