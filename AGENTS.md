# Everyday AI — Agent Instructions

These instructions apply to AI coding agents and automated contributors working in this repository.

## 1. Source of truth

- This GitHub repository is the authoritative source of truth for the project's code, configuration, and documentation.
- Chat history, plans, generated drafts, local copies, and external notes are not authoritative when they conflict with the repository.
- Before making changes, inspect the repository state and read relevant documentation, especially this file and the README.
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

## 6. Implementation workflow

Before editing:
1. Inspect the repository and its current branch/status where the tools permit.
2. Read this file and the relevant project documentation.
3. Identify the smallest coherent change that satisfies the request.
4. Check whether existing patterns or dependencies should be reused.

While editing:
- Keep changes focused; avoid unrelated refactoring.
- Follow the existing language, naming, formatting, and architecture conventions.
- Prefer simple, readable solutions over unnecessary abstractions.
- Add or update documentation when behaviour, setup, architecture, or project decisions change.
- Do not silently introduce dependencies, permissions, analytics, network services, or behavioural changes.

After editing:
- Run the relevant tests, checks, and builds when the environment supports them.
- Add tests for new behaviour and regression tests for bug fixes where practical.
- Review the final diff for accidental changes, secrets, generated clutter, and inconsistencies.
- Report exactly what changed and which checks were run. Clearly state anything that could not be tested.
- Never claim that a build, test, deployment, or repository write succeeded unless the tool confirms it.

## 7. Documentation and decisions

- Keep project documentation in this repository.
- Update the README when user-facing project purpose, setup, or status changes.
- Record significant architectural choices and their reasoning in the appropriate documentation.
- Keep roadmap items honest: distinguish implemented, in-progress, planned, and exploratory work.
- Do not present a proposal or generated plan as an implemented feature.

## 8. Contributions and AI-assisted work

- Contributions, including AI-assisted contributions, are welcome.
- AI-generated code must still be reviewed, understood, tested, and checked for security, correctness, maintainability, and licence compatibility.
- Do not misrepresent authorship, test results, or the origin of code.
- Respect the licences and terms of all code, assets, models, and dependencies.
- Follow any contribution-specific guidance in the repository.

## 9. Communication

When working on the project:
- Be direct and explain technical trade-offs in plain language.
- Separate facts about the current repository from recommendations and future ideas.
- Ask one focused question when a decision materially affects architecture, security, cost, or user experience and cannot be safely inferred.
- Do not broaden the scope without a clear reason.
- Treat the repository as canonical: if a chat discussion proposes a change, update the repository documentation or code before treating that proposal as an established project decision.
