# Everyday AI

**An open-source, voice-first personal assistant for Android.**

Everyday AI aims to make ChatGPT feel more like a capable, hands-free personal assistant: natural conversations, continuity between conversations, and useful actions through apps and services you choose to connect.

The project is intended to be practical and focused. It should work with the apps people already use rather than trying to replace them.

> **Project status:** Early planning. The repository currently contains project instructions; the Android application has not yet been implemented.

## What we're aiming to build

- **Natural voice conversations** — speak naturally, interrupt, ask follow-up questions, and change topics without having to start over.
- **Conversation continuity** — find and continue previous conversations when the required access and functionality are available.
- **Useful app integrations** — connect to services such as music, audiobooks, email, calendars, and smart-home platforms where supported.
- **Hands-free access** — investigate wake-word activation and background voice interaction within Android's platform and battery constraints.
- **User-controlled actions** — let users decide which services are connected and what the assistant is allowed to do.

These are project goals, not claims about features that already exist.

## Principles

1. **Useful before complicated.** Focus on everyday assistant tasks instead of building a broad, unfocused AI platform.
2. **Voice-first.** Make speaking and listening central to the experience.
3. **Work with existing apps.** Prefer official APIs, supported SDKs, Android intents, and documented integration points.
4. **Ask before consequential actions.** Actions such as sending messages, deleting information, or making purchases should require explicit confirmation.
5. **Privacy and security by design.** Minimise permissions and data collection, protect credentials, and explain how connected services are used.
6. **Open to contributors.** Keep the project understandable, modular, and welcoming to people contributing manually or with AI assistance.
7. **Document behaviour in detail.** Every feature has a detailed specification describing its logic at a micro level. Changes to feature logic must update the relevant specification alongside the code and tests.

## Initial technical direction

The current direction is a native Android application using **Kotlin** and **Jetpack Compose**. The architecture should keep conversation handling, voice, AI-provider access, permissions, action execution, and service integrations separate enough to evolve independently.

This is an initial direction, not a completed technical implementation. Significant changes should be documented as the project develops.

Wake-word detection and always-available listening need particular care: Android places restrictions on background microphone use, and battery behaviour can vary across devices. The project will investigate what is reliable and permitted rather than promise unrestricted always-on listening.

## Feature documentation

Feature specifications live in `docs/features/`. Each specification must explain the feature's detailed behaviour, including step-by-step logic, state transitions, decision rules, inputs and outputs, side effects, failure paths, edge cases, permissions, and acceptance criteria.

Create the specification before implementing a feature. Whenever its logic changes, update the specification in the same change as the implementation and relevant tests. A feature change is incomplete if its documentation is out of date.

Use [the feature specification template](docs/FEATURE_SPEC_TEMPLATE.md) and follow the mandatory rules in [AGENTS.md](AGENTS.md).

## Security notes

- Never commit API keys, passwords, access tokens, signing keys, or other secrets.
- Do not embed a shared private AI-provider API key in a publicly distributed app.
- Use secure authentication and request only the permissions a feature needs.
- Treat sending, deleting, purchasing, and other consequential actions as confirmation-required.

## Contributing

Contributions and discussion are welcome, including AI-assisted contributions. All contributions should be reviewed, understood, and tested, with attention to security, maintainability, and licence compatibility.

Read the [contributor guide](CONTRIBUTING.md) for the human–AI planning, specification-first implementation, testing, security, and pull-request process. AI coding agents should also follow [AGENTS.md](AGENTS.md) and the [AI agent skills guide](docs/AI_AGENT_SKILLS.md).

## Licence

The project-owned contents of Everyday AI are licensed under the **GNU General Public License v3.0 only (GPL-3.0-only)**. See the [LICENSE](LICENSE) file for the complete terms. When distributing a covered modified version, you must comply with GPL-3.0, including its applicable source-code and same-licence requirements. Commercial use is permitted under the licence; it does not permit distributing a covered modified version as proprietary software.

Some third-party materials may have their own licences and notices. In particular, the adapted Ponytail skill in `skills/ponytail/` retains its separate upstream MIT licence and attribution in `skills/ponytail/NOTICE.md`. Those notices remain applicable to that material. Check individual files and dependency licences rather than assuming every item is relicensed by the root project licence.

## Roadmap

The broad intended sequence is:

1. Establish the Android project foundation and development workflow.
2. Build the basic assistant conversation experience.
3. Add voice input and spoken responses.
4. Explore conversation history and resuming previous conversations.
5. Investigate wake-word activation within Android's constraints.
6. Add integrations incrementally, starting with well-supported and useful services.

This is a high-level direction; implementation details and priorities will be refined in the repository as decisions are made.

## Repository status

This repository is the source of truth for Everyday AI's code, documentation, and project decisions. See [AGENTS.md](AGENTS.md) for the rules governing work in the repository.
