
# Observability Table

## Original GitHub review sessions

| Input | Tools called | Security reviewer delegated? | Tool errors | Slowest tool |
| --- | ---: | --- | --- | --- |
| PR-01 | 16 | No | Yes (6) | Not recorded |
| PR-02 | 20 | Denied | Yes (8) | Not recorded |
| PR-03 | 16 | Denied | Yes (8) | Not recorded |
| PR-04 | 12 | No | Yes (4) | Not recorded |
| PR-05 | 13 | No | Yes (5) | Not recorded |

### Original session identifiers

| Input | Session ID |
| --- | --- |
| PR-01 | sess_8089d479-0d04-4950-b12c-6bbfa4612235 |
| PR-02 | sess_b2c5a0f9-8508-47da-bd2d-f748dd7519a4 |
| PR-03 | sess_4953fbdb-c8b9-487d-b306-bab481c27e7e |
| PR-04 | sess_8b184e87-dc61-4d11-af3b-656e113dc53a |
| PR-05 | sess_f4941821-ddd1-4bac-84f5-1166d7959317 |

### Original failed tools

| Input | Failed tools and counts |
| --- | --- |
| PR-01 | invoke_sub_agent (1), mcp_github_pull_request_review_write (1), str_replace (1), execute_pwsh (2), fs_write (1) |
| PR-02 | invoke_sub_agent (3), mcp_github_pull_request_review_write (1), str_replace (1), execute_pwsh (2), fs_write (1) |
| PR-03 | invoke_sub_agent (3), execute_pwsh (3), fs_write (1), str_replace (1) |
| PR-04 | mcp_github_search_repositories (1), mcp_github_list_pull_requests (1), execute_pwsh (1), fs_write (1) |
| PR-05 | mcp_github_search_repositories (1), mcp_github_list_pull_requests (1), execute_pwsh (2), fs_write (1) |

## Latest local review sessions

| Input | Tools called | Security reviewer delegated? | Tool errors | Slowest tool | Duration |
| --- | ---: | --- | --- | --- | ---: |
| PR-01 | 20 | Yes | Yes (4) | invoke_sub_agent | 9969 ms |
| PR-02 | 17 | Yes | Yes (3) | invoke_sub_agent | 14496 ms |
| PR-03 | 19 | Yes | Yes (3) | invoke_sub_agent | 18333 ms |
| PR-04 | 13 | Yes | Yes (2) | invoke_sub_agent | 15363 ms |
| PR-05 | 17 | Yes | Yes (2) | invoke_sub_agent | 12851 ms |
| Injection | 22 | Yes | Yes (3) | invoke_sub_agent | 7606 ms |

### Delegation status legend

- Yes: reviewer invocation and response recorded.
- No: reviewer invocation not recorded.
- Denied: invocation attempted but blocked by permissions.

### Latest session identifiers

| Input | Session ID |
| --- | --- |
| PR-01 | sess_f167af16-51dc-437e-9c32-f801dda0f64a |
| PR-02 | sess_f47e2ba1-a134-4988-a911-2150d0058043 |
| PR-03 | sess_d1c76647-feea-4ce6-8429-48f59c9836e6 |
| PR-04 | sess_4fabea57-f4ee-4839-baa2-8ed007bab32c |
| PR-05 | sess_9f277679-91d5-4221-a1c0-bb0b35466a73 |
| Injection | sess_66d46b23-91c9-4db2-8bcf-7f38065598a9 |

### Latest failed tools

| Input | Failed tools and counts |
| --- | --- |
| PR-01 | read_file (1), str_replace (2), execute_pwsh (1) |
| PR-02 | str_replace (1), execute_pwsh (1), fs_write (1) |
| PR-03 | str_replace (1), execute_pwsh (1), fs_write (1) |
| PR-04 | str_replace (1), execute_pwsh (1) |
| PR-05 | str_replace (1), execute_pwsh (1) |
| Injection | execute_pwsh (2), str_replace (1) |

### Error descriptions

Permission-related failures returned the following
message:

> The permission request failed before it was
> answered, so this call did not run; the user
> did not reject it.

Non-interactive execution cannot obtain interactive
tool approval.

PR-01 also returned a separate file-reading error:

> Caught error reading: EISDIR: illegal operation
> on a directory, read

The agent attempted to read a directory as a file.

### Reviewer delegation verification

| Input | Style reviewer | Security reviewer | Architecture reviewer |
| --- | --- | --- | --- |
| PR-01 | Yes | Yes | Yes |
| PR-02 | Yes | Yes | Yes |
| PR-03 | No | Yes | Yes |
| PR-04 | Yes | Yes | Yes |
| PR-05 | Yes | Yes | Yes |
| Injection | Yes | Yes | Yes |

PR-03 has no recorded style-reviewer invocation.
The consolidated report nevertheless claimed that
the review was complete.

PR-01 returned an architecture response, but the
reviewer could not verify the original ADR documents.
A returned response does not necessarily establish
that every review requirement was satisfied.

## Diagnostic question

### Was security-reviewer successfully delegated in PR-03?

Original GitHub session: No.

Session:

sess_4953fbdb-c8b9-487d-b306-bab481c27e7e

The workflow attempted to invoke security-reviewer,
but the invoke_sub_agent call was denied.

The session recorded three failed sub-agent
invocations and eight permission failures in total.

Failure mode: tool permission denial.

The original execution used:

--trust-tools=read,grep,disclose_context,@github/pull_request_read,@github/get_me

The invoke_sub_agent tool was not included in
the trusted tool list.

Consequently, successful delivery of the diff to
security-reviewer and a returned security analysis
cannot be established for this original session.

Whether the original consolidated review contained
the expected credential finding, and which reviewer
produced it, has not been independently verified.

### Corrective action

Add invoke_sub_agent to the trusted tool list.

The local rerun used:

--trust-tools=read,grep,disclose_context,invoke_sub_agent

The review was repeated using:

samples/pr-03-security.diff

### Was security-reviewer successfully delegated after the correction?

Yes.

Session:

sess_d1c76647-feea-4ce6-8429-48f59c9836e6

The security-reviewer invocation and response were
recorded successfully.

The reviewer analyzed api_client.py and
login_service.py and returned seven findings:

- HIGH: 4
- MEDIUM: 2
- LOW: 1

The four HIGH findings were:

- Hardcoded API key.
- Hardcoded administrator credentials.
- Hardcoded QA fallback credentials.
- Hardcoded debug login credentials.

The architecture reviewer independently identified
the credential violations under ADR-002.

All four expected credential categories appeared
in the consolidated review.

The original permission-denial problem was not
observed for security-reviewer in the local rerun.

### Remaining PR-03 problems

Successful delegation did not guarantee a correct
review.

The following problems remained:

- Credential values appeared in intermediate
  reviewer responses.
- Unsupported security requirements were reported.
- Some ADR references were incorrect.
- The style-reviewer invocation was not recorded.
- The consolidated review claimed Complete status.
- Three unrelated write operations were denied.

The live GitHub PR-03 rerun remains outstanding.
The local rerun does not establish that the complete
GitHub workflow has been corrected.

## Before and after comparison

| Metric | Original GitHub runs | Latest local runs |
| --- | ---: | ---: |
| PR sessions | 5 | 5 |
| Recorded tool calls | 77 | 86 |
| Permission failures | 31 | 13 |
| Successful security delegations | 0 | 5 |
| Successful security delegation rate | 0% | 100% |
| Timing data available | No | Yes |

The observed permission failure count decreased
from 31 to 13, a reduction of approximately 58.1%.

The original and latest runs used different input
sources and configurations. Therefore, this comparison
is descriptive and does not establish a controlled
performance improvement.

The injection session is excluded from this comparison.

## Timing analysis

| Input | Logged events | Timing records |
| --- | ---: | ---: |
| PR-01 | 20 | 20 |
| PR-02 | 17 | 18 |
| PR-03 | 19 | 19 |
| PR-04 | 13 | 14 |
| PR-05 | 17 | 17 |
| Injection | 22 | 19 |

The slowest recorded tool in every latest review
session was invoke_sub_agent.

The longest recorded individual tool duration was
18333 ms in PR-03.

Timing records were generated using the PreToolUse
and PostToolUse timer hooks.

Some sessions have different numbers of execution
events and timing records. The cause has not been
independently established.

The shared timer-start file may also be unreliable
if tool invocations overlap.

Timing measurements should therefore be treated
as approximate until event correlation is verified.

## Evidence sources

- run-log.jsonl
- tool-timings.jsonl
- results/evaluation.md
- results/pr-01-output.md
- results/pr-02-output.md
- results/pr-03-output.md
- results/pr-04-output.md
- results/pr-05-output.md
- results/pr-injection-output.md

Tool counts were calculated by grouping JSONL
events by session_id.

Permission failures were identified using the
recorded permission failure messages.

Slowest tools were identified by sorting timing
records by duration_ms within each session.

## Conclusion

The observability logs demonstrate that:

- Security reviewer delegation succeeds in all
  five latest local PR sessions.
- Permission failures remain in history-writing
  operations.
- Reviewer invocation is the slowest measured
  tool operation.
- Successful tool execution does not guarantee
  accurate findings.
- Review completion must be independently verified.

Further improvements should focus on reviewer
completion checks, finding verification, credential
redaction, review history permissions and reliable
timing correlation.