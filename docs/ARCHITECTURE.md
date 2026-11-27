# Everyday AI — Architecture

> **Status:** Initial architectural direction — proposed, not yet approved as a complete implementation design  
> **Last updated:** 2026-11-27

This document describes the intended architectural boundaries and the decisions that still need to be made. It is not a feature specification and does not authorise implementation of individual features. Each feature must go through the human–AI planning and specification process in [AGENTS.md](../AGENTS.md).

## 1. Architectural goals

The architecture should:

- Support a voice-first Android personal assistant without making the application unnecessarily complicated.
- Keep conversation handling, voice interaction, AI-provider access, permissions, action execution, and external integrations separable.
- Make it possible to add or replace integrations without redesigning the whole application.
- Make important behaviour observable, testable, and documented.
- Protect user data, credentials, and control over external actions.
- Respect Android lifecycle, background-execution, microphone, and battery constraints.
- Remain understandable to maintainers and contributors.

## 2. Initial platform direction

| Area | Current direction | Status |
|---|---|---|
| Initial platform | Android | Project decision |
| Application language | Kotlin | Proposed direction |
| UI framework | Jetpack Compose | Proposed direction |
| Application architecture | Modular separation of responsibilities | Principle |
| AI provider access | Behind a replaceable boundary where practical | Principle |
| Local persistence | To be selected after requirements are understood | Open |
| Dependency injection | To be selected | Open |
| Minimum Android version | To be decided after capability and device-support analysis | Open |
| Build and dependency versions | To be selected when the project is scaffolded | Open |
| Backend | Not yet decided; must be evaluated against authentication, privacy, provider access, and cost requirements | Open |

These entries deliberately distinguish agreed project direction from technical proposals and unresolved choices. Do not treat a proposed item as an approved implementation decision.

## 3. Conceptual component boundaries

The following are responsibility areas, not a requirement to create one module, service, or class for each item. The actual boundaries should be refined as features are planned.

### 3.1 Android application and user interface

Responsible for:
- Presenting the assistant experience.
- Showing conversation state and relevant user feedback.
- Exposing user controls, settings, and connected-service status.
- Displaying permission and confirmation requests.

The UI should not independently execute privileged external actions or contain duplicated business rules. It should delegate to the appropriate application-level logic.

### 3.2 Conversation management

Responsible for:
- Representing conversations and individual turns.
- Managing the active conversation context.
- Coordinating user input and assistant responses.
- Supporting conversation history and continuation when the relevant feature is designed and supported.

The exact conversation data model, persistence policy, retention rules, and resume-selection behaviour remain undecided.

### 3.3 Voice interaction

Responsible for coordinating:
- Speech input.
- Speech recognition results and uncertainty.
- Spoken assistant output.
- Listening, speaking, interruption, and cancellation states.
- Audio focus and relevant Android lifecycle behaviour.

Wake-word detection and background listening are separate technical concerns with significant Android constraints. Their detailed behaviour must be planned and specified before implementation.

### 3.4 AI provider boundary

Responsible for:
- Sending appropriately prepared requests to an AI provider.
- Receiving and interpreting provider responses.
- Handling provider errors, timeouts, and usage limits.
- Keeping provider-specific details away from unrelated application logic.

Provider selection, API protocol, streaming behaviour, backend requirements, credential ownership, and cost controls remain open decisions.

A publicly distributed Android application must not contain a shared private provider API key.

### 3.5 Action and permission coordination

Responsible for:
- Representing actions the assistant may request.
- Checking whether the user has enabled and authorised the relevant capability.
- Enforcing confirmation requirements for consequential actions.
- Dispatching permitted actions to the appropriate integration.
- Returning success, failure, or uncertainty to the conversation experience.

An AI-generated suggestion must not itself grant permission or bypass confirmation. The application must enforce its own action policy.

### 3.6 External integrations

Each integration should have a defined boundary and documented contract.

Potential integration areas include:
- Music and audio playback.
- Audiobooks.
- Email.
- Calendars.
- Smart-home platforms.
- Shopping and order information.

These are examples of intended areas, not confirmed API capabilities. Each integration must be investigated for supported APIs, authentication, permissions, data access, limitations, and failure behaviour before it is designed.

### 3.7 Data and persistence

Responsible for storing only the information needed for approved product behaviour.

The design must eventually define:
- What data is stored locally or remotely.
- Data ownership and access boundaries.
- Retention and deletion behaviour.
- Encryption and backup expectations.
- Handling of sensitive conversation and account data.
- Behaviour when storage is unavailable or data is corrupted.

No database, schema, cloud store, or retention period is approved by this document.

## 4. Conceptual request flow

This is a high-level illustration of responsibility boundaries, not a complete execution algorithm.

1. The user provides input through the UI or an approved voice interaction path.
2. The conversation layer identifies the active conversational context.
3. The AI-provider boundary is used when an AI response is required.
4. If a response proposes an external action, the application action coordinator evaluates it against the user's permissions and the action's safety requirements.
5. The user is asked for confirmation when required.
6. An authorised integration performs the action through a supported mechanism.
7. The outcome is returned to the conversation layer and communicated to the user.
8. Any permitted persistence is handled according to the relevant data policy.

Every feature that implements part of this flow must define its exact steps, decisions, states, errors, and side effects in its own approved feature specification.

## 5. Cross-cutting requirements

### Security and permissions
- Use least-privilege permissions.
- Keep secrets out of source control and distributed application packages.
- Use secure authentication and storage mechanisms.
- Enforce confirmation for consequential actions in application logic, not merely in prompts to the AI model.

### Privacy
- Minimise data collection and retention.
- Document what data leaves the device and which service receives it.
- Avoid sensitive content in logs and diagnostics by default.
- Provide clear user control over connected accounts and stored information.

### Reliability
- Handle unavailable services, network failures, timeouts, cancellation, and process lifecycle changes.
- Do not report an external action as successful until its result is confirmed.
- Make partial failures and uncertain outcomes clear to the user.

### Testability and reviewability
- Keep decision logic accessible to automated tests.
- Test important failure and safety paths, not only successful flows.
- Maintain detailed feature specifications as the behavioural reference for implementation and AI-assisted code review.

## 6. Architectural constraints

- Android is the initial and only target unless the project direction is explicitly changed.
- Prefer official APIs, supported SDKs, Android intents, and documented integration points.
- Do not use Accessibility Services as a general-purpose substitute for missing integration APIs.
- Do not assume background microphone access or unrestricted wake-word operation is possible.
- Do not introduce a backend, analytics service, database, or additional platform without an explicit design decision.
- Do not allow provider-specific response content to bypass application permission and action checks.

## 7. Decisions still requiring investigation or agreement

The following must be addressed before the relevant implementation work begins:

1. Minimum Android version and supported device range.
2. App structure and module boundaries once the initial features are selected.
3. AI provider or providers, request/response protocol, and streaming requirements.
4. Whether a backend is required and, if so, its responsibilities and hosting model.
5. Conversation storage, history, backup, retention, and deletion policy.
6. Voice recognition and speech synthesis approach.
7. Wake-word feasibility, operating constraints, and user controls.
8. Authentication and account-connection strategy for each integration.
9. Logging, diagnostics, crash reporting, and privacy policy.
10. Build, test, release, and signing workflow.

These are intentionally open. Resolve them through focused research and human–AI planning, recording approved decisions in the appropriate architecture records and feature specifications.

## 8. Relationship to feature specifications

This document explains architectural responsibilities and boundaries. It does not replace feature specifications.

For every feature:
- Complete the collaborative planning process required by [AGENTS.md](../AGENTS.md).
- Create an approved, detailed specification under `docs/features/` before implementation.
- Document micro-level behaviour, including states, decisions, edge cases, failures, permissions, and side effects.
- Update the specification whenever the feature logic changes.
- Ensure tests and AI-assisted reviews assess implementation against the approved specification.

## 9. Change history

| Date | Change |
|---|---|
| 2026-11-27 | Initial architecture overview created. Open decisions are explicitly marked as unresolved. |
