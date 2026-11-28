# Everyday AI — Agent Instructions

These instructions apply to AI coding agents and automated contributors working in this repository.

## 1. Source of truth

- This GitHub repository is the authoritative source of truth for the project's code, configuration, product decisions, and documentation.
- Chat history, plans, generated drafts, local copies, and external notes are not authoritative when they conflict with the repository.
- Before making changes, inspect the repository state and read relevant documentation, especially this file, the README, product requirements, architecture, and related feature specifications.
- Make agreed changes in the repository. Do not claim a change is part of the project until the repository write is confirmed.
- If a requirement is unclear or conflicts with existing decisions, explain the conflict and ask before making a consequential assumption.

## 2. Project purpose

Everyday AI is an AI-powered, voice-first learning platform intended to help people learn any subject through natural conversations with an AI tutor. Learners choose what they want to learn, work through questions and deeper follow-ups, receive explanations and feedback, and resume their progress later.

The working repository name is `edai`; the final product name is undecided.

The product is intended for children, teens, and adults. Age-appropriate safeguards, privacy, and applicable consent requirements are product requirements, not optional additions.

The repository's [Product Requirements](docs/PRODUCT_REQUIREMENTS.md) is the canonical record of agreed product decisions and unresolved questions. Do not silently change those decisions.

## 3. Product principles and behavioural constraints

- **Learner-directed:** The learner chooses the subject and scope. Do not require them to explain why they want to learn.
- **Clarify proportionately:** Ask a small number of natural questions when the topic is too broad to proceed usefully. Do not add unnecessary clarification to a specific request.
- **Voice-first, text-capable:** Voice is the primary interaction mode; text is an alternative. Both should support the same learning capabilities. Switching modes must not reset the learning session.
- **Natural and interruptible:** The learner may ask follow-ups, explore tangents, change language temporarily, and return to the learning thread without losing their place.
- **Main question and deeper follow-up:** The intended learning pattern presents a main question with an associated deeper follow-up. The learner may attempt the follow-up or ask for its answer and explanation.
- **Do not silently skip questions:** Do not omit questions in the agreed learning scope merely because an AI model estimates that they are too easy or difficult. Difficulty should affect the depth of a follow-up, not silently filter the question sequence.
- **Teach as well as assess:** Explain concepts, give examples, answer clarifying questions, and allow learners to explain concepts in their own words.
- **Keep independent and prompted performance distinct:** An answer given before teaching must be recorded separately from a later repeat or explanation after teaching.
- **Application data is authoritative:** Stable question IDs, question coverage, attempt history, feedback, scores, revision priorities, and progress must be owned by application data. Do not rely on the AI model's conversational memory to track them.
- **Avoid repetition:** Use stable question identity and persisted history to prevent accidental duplicate questions. Revisions may revisit known questions intentionally and must be recorded as such.
- **Pause is not completion:** Sessions have no predetermined time limit. Save the learner's place and progress when paused so they can resume.
- **Be transparent about AI limitations:** AI-generated information and assessments may be inaccurate, incomplete, or out of date. High-stakes subjects require additional safeguards.
- **Privacy and safeguarding by design:** Treat learner records and voice data as sensitive. Minimise collection and retention and explicitly design age-appropriate protections.

The full agreed detail and open questions are in [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md). If a proposal conflicts with it, raise the conflict rather than choosing one silently.

## 4. Technical direction

The application platform and implementation stack have not yet been selected.

- Do not assume Android, iOS, web, Kotlin, Jetpack Compose, or any other platform or framework is approved.
- Do not select an AI provider, speech recognition or synthesis service, backend, database, analytics service, or hosting model without the required investigation and human agreement.
- Keep conceptual responsibilities separable where useful: learner experience, session and learning-flow coordination, AI tutor/provider access, voice and text interaction, question and progress data, identity, safeguarding, and downloadable learning materials.
- Treat AI-generated content as untrusted input. Application logic must enforce question identity, progression, data integrity, permissions, and safety rules.
- Verify third-party service capabilities, terms, data handling, age restrictions, and API behaviour before designing an integration around them.
- Do not introduce dependencies, permissions, analytics, network services, or data collection without explicit agreement.

## 5. Security, privacy, and safeguarding

- Never commit API keys, passwords, OAuth client secrets, signing keys, tokens, or other credentials.
- Never embed a shared private AI-provider API key in a publicly distributed client application.
- Use secure, documented authentication flows and appropriate secure storage.
- Collect only data required for agreed functionality and document where it is stored, who can access it, and when it is deleted.
- Do not log learner answers, voice recordings, credentials, tokens, or sensitive personal data by default.
- Design explicit consent, retention, deletion, and access controls for learner records and voice data.
- The product includes children among its intended users. Do not assume that adult-oriented defaults are sufficient; identify applicable child-safety, privacy, age-assurance, and parental-consent requirements before implementing relevant functionality.
- Make AI limitations clear. Do not present generated answers, scoring, or feedback as infallible or as a substitute for qualified professional advice in high-stakes contexts.
- Do not invent safeguarding or legal compliance claims. Record unresolved requirements and obtain appropriate review.

## 6. Human–AI feature planning and logic documentation — mandatory

Every feature must go through deliberate, collaborative human–AI planning before implementation. The feature specification is the agreed outcome of that planning; it is not written afterwards to rationalise code that already exists.

### Planning process

1. **Understand the need.** Discuss the learner problem, intended outcome, context, and why the feature is needed. Do not assume the first suggestion is a complete specification.
2. **Explore the behaviour.** Work through user journeys, normal flows, alternative paths, interruptions, language changes, tangents, edge cases, failure modes, and recovery behaviour as relevant.
3. **Challenge assumptions.** Identify technical constraints, risks, privacy implications, security and safeguarding concerns, accessibility needs, cost, and unexpected consequences.
4. **Make decisions together.** Ask focused questions when user intent or a consequential product decision is unclear. Do not silently turn guesses into requirements. Record unresolved questions explicitly.
5. **Agree the detailed logic.** Break behaviour down into small, reviewable steps, conditions, decision rules, states, transitions, inputs, outputs, and side effects. Include what the feature must not do.
6. **Write the specification.** Create or update the feature document from the agreed planning outcome. The human must have a meaningful opportunity to review and correct it.
7. **Confirm readiness.** Do not begin implementation until the required behaviour is sufficiently understood and the specification has been reviewed and approved by the human. Mark intentionally deferred details as unresolved and ensure they do not block safe implementation.
8. **Implement against the specification.** Treat the approved document as the behavioural contract. If implementation reveals a necessary change, pause, discuss it, update the specification, and obtain agreement before proceeding with the changed behaviour.

The human provides goals, priorities, preferences, and final product decisions. The AI contributes structured analysis, questions, alternatives, technical investigation, and precise documentation. Neither should silently make the other's decisions.

### Mandatory feature documents

Every feature must have its own detailed, version-controlled feature specification in the repository.

- Use `docs/features/<feature-name>.md` for feature documents. Create the directory if it does not exist.
- Use `docs/FEATURE_SPEC_TEMPLATE.md` as the starting template.
- Document micro-level logic, not only architecture or happy paths. Describe steps, states, transitions, conditions, decision rules, inputs, outputs, side effects, failure paths, retries, timeouts, cancellation, and relevant edge cases.
- Explicitly document permissions, consent, privacy, safeguarding, data retention, and AI-provider behaviour where relevant.
- Include concrete examples, decision tables, or pseudocode where useful.
- Identify observable outcomes: what the learner sees or hears, what is stored, and what external service is called.
- Keep specifications consistent with implemented behaviour. Clearly label planned, implemented, and known-limitation states.
- Update affected specifications in the same change as feature logic and tests.
- Do not invent details to make a specification appear complete. Mark unresolved questions and resolve consequential ones before implementation.

A feature change is not complete until its code, relevant tests, and affected feature documentation have been updated together.

## 7. AI code review against feature specifications

AI-assisted code review tools must treat the approved feature specification(s) as the behavioural acceptance criteria.

- Review the relevant specification before assessing implementation.
- Compare implementation with the specification step by step, including decisions, state transitions, question identity and coverage, progress updates, data integrity, permissions, consent, privacy, safeguarding, errors, retries, cancellation, and edge cases as relevant.
- Identify missing behaviour, deviations, or additions not authorised by the specification.
- Check whether tests cover the documented rules. Passing tests do not prove conformance if the tests do not represent the specification.
- Report findings with references to the relevant specification and code locations wherever possible.
- Distinguish definite deviations from potential risks and questions requiring human judgement.
- Do not silently resolve disagreements by changing the specification or code. Raise discrepancies for human review.
- Human review remains responsible for product decisions and acceptance of consequential changes.

## 8. Implementation workflow

Before editing:
1. Inspect the repository and its current branch/status where tools permit.
2. Read this file, product requirements, relevant architecture records, feature specifications, and applicable skill guidance.
3. Identify the smallest coherent change that satisfies the request.
4. Check whether existing patterns or dependencies should be reused.
5. For a new feature, complete the human–AI planning process and obtain approval of its detailed specification before implementation.

While editing:
- Keep changes focused; avoid unrelated refactoring.
- Follow existing language, naming, formatting, and architecture conventions.
- Prefer simple, readable solutions over unnecessary abstractions.
- Update documentation when behaviour, setup, architecture, or project decisions change.
- Do not silently introduce dependencies, permissions, analytics, network services, or behavioural changes.

After editing:
- Run relevant tests, checks, and builds when the environment supports them.
- Add tests for new behaviour and regression tests for bug fixes where practical.
- Check that tests cover important rules and edge cases in the approved feature specification.
- Review the final diff for accidental changes, secrets, generated clutter, and inconsistencies.
- Verify that feature specifications accurately describe the resulting logic.
- Report exactly what changed and which checks were run. Clearly state anything that could not be tested.
- Never claim that a build, test, deployment, or repository write succeeded unless the tool confirms it.

## 9. Documentation and decisions

- Keep project documentation in this repository.
- Update the README when user-facing purpose, setup, or status changes.
- Record significant architectural choices and their reasoning in the appropriate documentation.
- Keep roadmap items honest: distinguish implemented, in-progress, planned, and exploratory work.
- Do not present a proposal or generated plan as an implemented feature.
- The product requirements document is the canonical summary of agreed product decisions; update it when a decision is explicitly changed.

## 10. Contributions and AI-assisted work

- Contributions, including AI-assisted contributions, are welcome.
- AI-generated code must be reviewed, understood, tested, and checked for security, correctness, maintainability, and licence compatibility.
- Do not misrepresent authorship, test results, or the origin of code.
- Respect the licences and terms of all code, assets, models, and dependencies.
- Follow the contribution-specific guidance in `CONTRIBUTING.md`.

## 11. Communication

- Be direct and explain technical trade-offs in plain language.
- Separate facts about the current repository from recommendations and future ideas.
- Ask one focused question when a decision materially affects architecture, safety, privacy, cost, or learner experience and cannot be safely inferred.
- Do not broaden scope without a clear reason.
- Treat the repository as canonical: a chat proposal becomes an established project decision only when the agreed documentation or code is updated here.

## 12. AI skill discovery and Ponytail engineering skill

AI agents must follow the repository's [AI agent skills guide](docs/AI_AGENT_SKILLS.md) and consult the [skills catalogue](skills/README.md). Read the complete `SKILL.md` for each relevant skill before applying it.

For coding, bug-fixing, refactoring, code review, and engineering-choice tasks, load the adapted [Ponytail skill](skills/ponytail/SKILL.md) at the **full** level by default.

- The skill supplements these instructions; it never overrides this file, an approved feature specification, security or safeguarding requirements, or an explicit human decision.
- Its lite, full, and ultra levels adjust engineering challenge and explanation only. None can waive collaborative feature planning, specification approval, required tests, documentation, or human review.
- Preserve the upstream attribution and licence notice in `skills/ponytail/NOTICE.md`.
- Do not claim that a tool automatically discovers skills unless that behaviour has been verified and recorded in `docs/AI_AGENT_SKILLS.md`.
