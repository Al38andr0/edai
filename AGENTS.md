# Everyday AI — Agent Instructions

These instructions apply to AI coding agents and automated contributors working in this repository.

## 1. Source of truth

- This GitHub repository is the authoritative source of truth for the project's code, configuration, and documentation.
- Chat history, plans, generated drafts, local copies, and external notes are not authoritative when they conflict with the repository.
- Before making changes, inspect the repository state and read relevant documentation, especially this file, the README, and any feature specifications related to the work.
- Make agreed changes in the repository. Do not claim a change is part of the project until it has been committed here.
- If a requirement is unclear or conflicts with existing decisions, explain the conflict and ask before making a consequential assumption.

## 2. Project purpose

Everyday AI is an open-source, voice-first Android personal assistant intended to make ChatGPT useful in an Alexa-like, hands-free way.

The goal is a straightforward, dependable assistant that can hold natural conversations, resume previous conversations, and carry out useful actions through apps and services the user has authorised. Avoid turning the project into an unnecessarily broad or complicated general-purpose AI platform.

Android is the initial target. Do not add other platforms unless the project direction is explicitly changed.

## 3. Product principles

- **Voice-first:** prioritise natural speech interaction, including interruptions and follow-up questions.
- **Conversation continuity:** make it possible to continue relevant previous conversations where the product and available data permit.
- **Useful integrations:** interact with existing apps and services rather than trying to replace them.
- **User control:** request clear, least-privilege permissions and make connected services understandable.
- **Safe actions:** require explicit confirmation for consequential actions such as sending messages, deleting data, making purchases, or placing orders.
- **Privacy by design:** minimise collection, storage, and sharing of personal data; explain relevant data flows.
- **Open and maintainable:** favour modular, documented code that contributors can understand and extend.
- **Logic must be reviewable:** every feature's intended behaviour must be documented at a detailed, micro-level so a reviewer can understand the logic without having to reverse-engineer the source code.

## 4. Technical direction

- The initial Android application should use native Android development with Kotlin and Jetpack Compose unless the repository documents an approved change.
- Keep major responsibilities modular, such as conversation management, voice input/output, AI provider access, permissions, action execution, and service integrations.
- Prefer official APIs, supported SDKs, Android intents, and documented integration points.
- Do not assume a third-party app exposes an API or permits a particular action. Verify capabilities before implementing an integration.
- Do not use Accessibility Services as a general-purpose workaround for missing APIs or permissions.
- Treat background microphone access and wake-word detection as platform-constrained features. Design around Android foreground-service, privacy, battery, and device-manufacturer restrictions; never promise unrestricted always-on listening.
- Keep provider-specific AI code behind a clear interface where practical, so providers can be changed without rewriting the application.

## 5. Security and credentials

- Never commit API keys, passwords, OAuth client secrets, signing keys, tokens, or other credentials.
- Never embed a shared private API key in a publicly distributed Android application.
- Use secure, documented authentication flows and Android-appropriate secure storage.
- Request only the permissions required for a feature, at the point they are needed where practical.
- Do not log message contents, credentials, tokens, or sensitive personal data by default.
- Make external actions traceable to the user's request and permission.

## 6. Human–AI feature planning and logic documentation — mandatory

Every feature must go through deliberate, collaborative human–AI planning before implementation. The feature specification is the agreed outcome of that planning; it is not written afterwards to rationalise code that already exists.

### Planning process

1. **Understand the need.** Discuss the user problem, intended outcome, context, and why the feature is needed. Do not assume the first suggestion is a complete specification.
2. **Explore the behaviour.** Work through user journeys, normal flows, alternative paths, interruptions, edge cases, failure modes, and recovery behaviour.
3. **Challenge assumptions.** The AI agent should proactively identify ambiguities, technical constraints, risks, privacy implications, security concerns, and unexpected consequences. The human should be given understandable choices and trade-offs.
4. **Make decisions together.** Ask focused questions when user intent or a consequential product decision is unclear. Do not silently turn guesses into requirements. Record unresolved questions explicitly.
5. **Agree the detailed logic.** Break behaviour down into small, reviewable steps, conditions, decision rules, states, transitions, inputs, outputs, and side effects. Include what the feature must not do.
6. **Write the specification.** Create or update the feature document from the agreed planning outcome. The human must have a meaningful opportunity to review and correct it.
7. **Confirm readiness.** Do not begin implementation until the required behaviour is sufficiently understood and the specification has been reviewed and approved by the human. If some detail is intentionally deferred, mark it as unresolved and ensure it does not block safe implementation.
8. **Implement against the specification.** Treat the approved document as the behavioural contract. If implementation reveals a necessary change, pause, discuss it, update the specification, and obtain agreement before proceeding with the changed behaviour.

The human provides goals, priorities, preferences, and final product decisions. The AI contributes structured analysis, questions, alternatives, technical investigation, and precise documentation. Neither should silently make the other's decisions.

### Mandatory feature documents

Every feature must have its own detailed, version-controlled feature specification in the repository. A high-level overview or a few paragraphs in the README is not sufficient.

- Use `docs/features/<feature-name>.md` for feature documents. Create the `docs/features/` directory if it does not exist.
- Use `docs/FEATURE_SPEC_TEMPLATE.md` as the starting template.
- Document logic at the micro level, not only the architecture or happy path. Describe individual steps, states, transitions, conditions, decision rules, inputs, outputs, side effects, failure paths, retries, timeouts, cancellation, and relevant edge cases.
- Explicitly document permission checks, confirmation requirements, privacy/security behaviour, and what happens when dependencies or external services are unavailable.
- Include concrete examples, decision tables, or pseudocode where they make the logic easier to inspect. Define ambiguous terms and assumptions.
- Identify observable outcomes: what the user sees or hears, what is stored, and what external action (if any) occurs.
- Link the specification to related features, interfaces, and tests where useful.
- When implementation logic changes, update the corresponding feature document in the same change/commit. This is mandatory even when the change appears small.
- If a change affects multiple features, update every affected feature specification. Do not hide cross-feature behaviour changes in a single unrelated document.
- Keep specifications consistent with the implemented behaviour. Clearly label planned behaviour, implemented behaviour, and known limitations; never describe an unimplemented design as current behaviour.
- Tests should verify the documented rules. When the specification changes, review whether tests need to change too.
- Reviewers should be able to compare a proposed or implemented change against the feature document and understand what behaviour changed and why.
- Do not invent details to make a specification appear complete. Mark unresolved questions and assumptions clearly, and resolve important ones before implementation.

A feature change is not complete until its code, relevant tests, and affected feature documentation have been updated together. If a feature is changed without its required documentation update, treat the work as incomplete.

## 7. AI code review against feature specifications

AI-assisted code review tools, including GitHub Copilot when used, must treat the approved feature specification(s) as the behavioural acceptance criteria for the code under review.

- Review the relevant feature specification before assessing the implementation. Do not review feature logic using code style or general best practices alone.
- Compare the implementation with the specification step by step, including decision rules, state transitions, inputs, outputs, side effects, permissions, confirmations, safety constraints, error handling, retries, cancellation, and edge cases.
- Identify behaviour that is missing, implemented differently, or added without being authorised by the specification.
- Check whether tests cover the documented rules and important edge cases. Passing tests do not by themselves prove conformance if the tests fail to represent the specification.
- Report findings with references to both the relevant specification section and the affected code location wherever possible.
- Classify findings by severity and explain the user-visible or system-level consequence. Distinguish definite deviations from potential risks and questions requiring human judgement.
- Do not silently resolve disagreements by changing the specification or code. Raise discrepancies for human review.
- If the implementation intentionally needs to differ from the approved specification, the feature planning process must be revisited and the specification updated with human approval.
- A clean AI review is not a guarantee of correctness. Human review remains responsible for product decisions and acceptance of consequential changes.

## 8. Implementation workflow

Before editing:
1. Inspect the repository and its current branch/status where the tools permit.
2. Read this file, the relevant feature specification(s), and other relevant project documentation.
3. Identify the smallest coherent change that satisfies the request.
4. Check whether existing patterns or dependencies should be reused.
5. For a new feature, complete the human–AI planning process and obtain approval of its detailed specification before implementation.

While editing:
- Keep changes focused; avoid unrelated refactoring.
- Follow the existing language, naming, formatting, and architecture conventions.
- Prefer simple, readable solutions over unnecessary abstractions.
- Add or update documentation when behaviour, setup, architecture, or project decisions change.
- Do not silently introduce dependencies, permissions, analytics, network services, or behavioural changes.

After editing:
- Run the relevant tests, checks, and builds when the environment supports them.
- Add tests for new behaviour and regression tests for bug fixes where practical.
- Check that tests cover the important rules and edge cases in the feature specification.
- Review the final diff for accidental changes, secrets, generated clutter, and inconsistencies.
- Verify that every changed feature's specification accurately describes the resulting logic.
- Report exactly what changed and which checks were run. Clearly state anything that could not be tested.
- Never claim that a build, test, deployment, or repository write succeeded unless the tool confirms it.

## 9. Documentation and decisions

- Keep project documentation in this repository.
- Update the README when user-facing project purpose, setup, or status changes.
- Record significant architectural choices and their reasoning in the appropriate documentation.
- Keep roadmap items honest: distinguish implemented, in-progress, planned, and exploratory work.
- Do not present a proposal or generated plan as an implemented feature.

## 10. Contributions and AI-assisted work

- Contributions, including AI-assisted contributions, are welcome.
- AI-generated code must still be reviewed, understood, tested, and checked for security, correctness, maintainability, and licence compatibility.
- Do not misrepresent authorship, test results, or the origin of code.
- Respect the licences and terms of all code, assets, models, and dependencies.
- Follow any contribution-specific guidance in the repository.

## 11. Communication

When working on the project:
- Be direct and explain technical trade-offs in plain language.
- Separate facts about the current repository from recommendations and future ideas.
- Ask one focused question when a decision materially affects architecture, security, cost, or user experience and cannot be safely inferred.
- Do not broaden the scope without a clear reason.
- Treat the repository as canonical: if a chat discussion proposes a change, update the repository documentation or code before treating that proposal as an established project decision.

## 12. AI skill discovery and Ponytail engineering skill

AI agents must follow the repository's [AI agent skills guide](docs/AI_AGENT_SKILLS.md) and consult the [skills catalogue](skills/README.md) when starting a task. Read the complete `SKILL.md` for each relevant skill before applying it. Load only skills relevant to the task.

For coding, bug-fixing, refactoring, code-review, and engineering-choice tasks, load the adapted [Ponytail skill](skills/ponytail/SKILL.md) at the **full** level by default. It provides practical guidance for choosing the smallest complete solution.

- The skill supplements these instructions; it never overrides this file, an approved feature specification, security requirements, or an explicit human decision.
- Its lite, full, and ultra levels adjust engineering challenge and explanation only. None can waive collaborative feature planning, specification approval, required tests, documentation, or human review.
- Read the skill before applying it. Preserve the upstream attribution and licence notice in `skills/ponytail/NOTICE.md` when copying or redistributing the adaptation.
- Do not claim that a tool automatically discovers skills unless that behaviour has been verified and recorded in `docs/AI_AGENT_SKILLS.md`.
