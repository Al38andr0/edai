# Feature Specification: [Feature name]

> **Status:** Proposed / Approved / Implemented / Deprecated  
> **Specification version:** 0.1  
> **Last updated:** YYYY-MM-DD  
> **Related code:** [paths or modules]  
> **Related features:** [links]  
> **Related tests:** [paths or test names]

## 1. Purpose and scope

### Problem this feature solves
[Describe the user problem.]

### Goals
- [Specific outcome]

### Non-goals
- [What this feature deliberately does not do]

### Terms and definitions
| Term | Meaning |
|---|---|
| [Term] | [Precise definition] |

## 2. User-facing behaviour

Describe what the user can do and exactly what the user sees or hears in response.

Include:
- Entry points and activation conditions
- User-visible states and messages
- Voice prompts and spoken responses, if applicable
- What happens when the user interrupts, repeats, or changes their request

## 3. Inputs, outputs, and side effects

### Inputs
| Input | Source | Required? | Validation / constraints | If missing or invalid |
|---|---|---:|---|---|
| [Input] | [Source] | Yes/No | [Rules] | [Behaviour] |

### Outputs
| Output | Recipient | Conditions |
|---|---|---|
| [Output] | [User/system/service] | [When produced] |

### Side effects
List all data written, notifications emitted, permissions requested, network calls, external actions, and device resources used. State when each occurs.

## 4. Preconditions and permissions

- Required application state:
- Required permissions:
- Required account/service connections:
- Required device capabilities:
- User consent or confirmation:
- Behaviour when any prerequisite is absent:

## 5. Detailed logic and decision rules

This is the core of the specification. Describe the algorithm step by step at the smallest meaningful level. Do not stop at a high-level summary.

### Main flow
1. [Exact first operation and its condition]
2. [Next operation, including validation]
3. [Decision and each possible branch]
4. [State or data update]
5. [Observable result]

### Decision table
| Condition | Action | Resulting state / user feedback |
|---|---|---|
| [Condition A] | [Exact action] | [Result] |
| [Condition B] | [Exact action] | [Result] |

### Pseudocode
```text
[Optional language-neutral pseudocode]
```

### State model and transitions
| Current state | Event / condition | Action | Next state |
|---|---|---|---|
| [State] | [Event] | [Action] | [State] |

Define state ownership, persistence, lifecycle, and reset behaviour where relevant.

## 6. Errors, edge cases, and recovery

| Scenario | Detection | Required behaviour | Retry / recovery | User feedback |
|---|---|---|---|---|
| [Failure or edge case] | [How detected] | [What happens] | [Policy] | [Message] |

Cover relevant cases such as:
- Missing, malformed, stale, or contradictory input
- Permission denied or revoked
- Offline, timeout, rate limit, or unavailable service
- Duplicate events or repeated requests
- Cancellation, interruption, process death, and app restart
- Partial success and rollback/compensation
- Concurrent requests or state changes

State retry limits and timeout values where applicable. If not decided, mark them as unresolved rather than guessing.

## 7. Safety, privacy, and security

- Sensitive data handled:
- Where data is stored and for how long:
- Data sent to external services:
- Permission boundaries:
- Confirmation required before consequential actions:
- Logging and redaction:
- Threats or abuse cases considered:

## 8. Dependencies and contracts

List the internal components, external APIs, services, Android capabilities, and data contracts this feature relies on. Document expected responses and relevant failure modes. Do not assume undocumented third-party behaviour.

## 9. Acceptance criteria

Write testable statements. Each criterion should describe an observable or verifiable result.

- [ ] Given [precondition], when [event], then [expected result].
- [ ] Given [failure condition], when [event], then [safe expected behaviour].

## 10. Test coverage map

| Specification rule / scenario | Test name or location | Automated? | Notes |
|---|---|---:|---|
| [Rule] | [Test] | Yes/No | [Gap or note] |

List untested rules and explain why they are not currently tested.

## 11. Implementation mapping

| Logic step / rule | Code location | Notes |
|---|---|---|
| [Rule] | [File / class / method] | [Mapping] |

Keep this mapping current enough that reviewers can navigate from the behaviour description to the implementation without reverse-engineering the entire codebase.

## 12. Known limitations and unresolved questions

- [Limitation]
- [Question requiring a decision]

## 13. Change history

| Date | Version | Change | Reason |
|---|---|---|---|
| YYYY-MM-DD | 0.1 | Initial specification | [Reason] |
