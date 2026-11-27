# Contributing to Everyday AI

Thank you for your interest in contributing to Everyday AI. Contributions from people working independently, collaboratively, or with AI assistance are welcome.

Everyday AI is an early-stage, open-source-intended, voice-first Android assistant. The application is not yet implemented. This guide describes the intended contribution process as the project develops; where a repository convention or technical detail has not yet been decided, it is identified as such rather than assumed.

Before contributing, read:

- [README](../README.md) for the project's purpose and current status.
- [Agent instructions](../AGENTS.md) for mandatory project-wide rules.
- [AI agent skills guide](AI_AGENT_SKILLS.md) and [skills catalogue](../skills/README.md) if you are using an AI coding agent.
- The relevant feature specification in `docs/features/`, if one exists.

## 1. Ways to contribute

You can help by:

- Discussing product needs and proposing improvements.
- Reporting bugs or unclear behaviour.
- Helping plan and specify features.
- Investigating Android capabilities, APIs, compatibility, and technical risks.
- Writing or reviewing code and tests.
- Improving documentation.
- Reviewing accessibility, privacy, security, and usability.

Please start a discussion or issue for substantial changes before investing in implementation. For small documentation corrections, a focused pull request may be appropriate.

## 2. Human–AI collaboration

AI-assisted contributions are welcome. AI is a tool for analysis, drafting, implementation, and review; it does not replace human responsibility.

The human contributor is responsible for the goal, priorities, final product decisions, review, and acceptance of the contribution. AI can help explore alternatives, identify edge cases and risks, investigate technical constraints, produce documentation, write code, and check work.

Contributors must:

- Be transparent when asked about how a contribution was produced.
- Review and understand submitted changes rather than treating generated output as automatically correct.
- Verify factual and technical claims, especially claims about Android behaviour and third-party APIs.
- Check generated code for security, privacy, correctness, maintainability, and licence compatibility.
- Never claim tests, builds, or manual checks were performed if they were not.
- Ensure that AI tools do not receive secrets, credentials, or private user data unnecessarily.

AI-generated code is held to the same standards as any other contribution.

## 3. Plan features before implementing them

Every new feature and material change in behaviour must be planned collaboratively before implementation. The feature specification records the decisions reached during that planning; it must not be written afterwards merely to justify existing code.

The planning process is:

1. **Understand the need:** define the user problem, context, intended outcome, and scope.
2. **Explore behaviour:** cover normal use, alternate paths, interruptions, edge cases, failures, and recovery.
3. **Challenge assumptions:** identify technical constraints, platform limitations, privacy and security implications, permissions, dependencies, and unexpected consequences.
4. **Discuss options:** explain trade-offs in plain language and let the human make consequential product decisions.
5. **Agree detailed logic:** define inputs, outputs, side effects, conditions, decisions, states, transitions, confirmations, and what the feature must not do.
6. **Document the agreement:** create or update `docs/features/<feature-name>.md` using [the feature specification template](FEATURE_SPEC_TEMPLATE.md).
7. **Review and approve:** obtain human review and approval before implementation begins.

If a requirement is unclear or a decision materially affects behaviour, security, privacy, cost, or user experience, ask rather than guess. Record unresolved questions in the specification. Do not implement behaviour that depends on an unresolved consequential decision.

The approved feature specification is the behavioural contract for implementation and review. If implementation reveals that the agreed behaviour needs to change, pause, explain why, update the specification, and obtain human agreement before implementing the changed behaviour.

## 4. Implementation expectations

Once the required specification is approved:

- Read `AGENTS.md`, the relevant feature specification, and the nearby code before editing.
- Follow the existing architecture, conventions, and technical direction. The current direction is native Android with Kotlin and Jetpack Compose.
- Prefer official Android APIs, documented SDKs, supported integrations, and established platform capabilities.
- Make the smallest complete change that satisfies the approved requirements. Avoid unrelated refactoring, speculative features, and unnecessary dependencies.
- Do not silently introduce new permissions, network services, analytics, data collection, or user-visible behaviour.
- Keep responsibilities understandable and avoid abstractions that do not solve a real problem.
- Preserve compatibility unless a change is explicitly agreed and documented.
- Do not use Accessibility Services as a general-purpose workaround for missing app APIs or permissions.
- Treat background microphone access and wake-word behaviour as Android-constrained; do not promise unrestricted always-on listening.

For engineering tasks, AI agents should use the adapted [Ponytail skill](../skills/ponytail/SKILL.md) at the full level by default, subject to `AGENTS.md` and the approved feature specification.

## 5. Tests and verification

Tests must reflect the approved feature specification, not merely the implementation.

- Add tests for new non-trivial behaviour.
- Add regression tests for bug fixes where practical.
- Cover important decision branches, state transitions, permissions, confirmations, failure handling, cancellation, retries, and edge cases relevant to the feature.
- Update tests when the specification changes.
- Run the relevant tests, checks, and builds that are available.
- Report exactly what was run and what was not possible to run.

A passing test suite does not prove that implementation matches the specification if the tests do not cover the documented rules. Reviewers should be able to trace important requirements from the specification to tests and implementation.

## 6. Privacy, security, and safety

Do not include secrets or private data in issues, commits, test fixtures, logs, screenshots, or AI prompts.

Never commit:

- API keys, passwords, OAuth client secrets, access tokens, or signing keys.
- Real user emails, messages, recordings, contact details, or other sensitive personal data.
- Production credentials or private configuration files.

Use placeholders and synthetic test data. If you discover a security vulnerability, do not publish exploit details or sensitive information in a public issue. The repository has not yet documented a private security-reporting channel; until one is established, avoid disclosing sensitive details publicly and contact the maintainers through an appropriate private channel if one is available.

Features that send messages, delete data, make purchases, place orders, or perform other consequential actions must follow the project's confirmation and permission requirements.

## 7. Third-party code, dependencies, and assets

Before introducing code, a library, model, dataset, or asset:

- Confirm that its licence and terms are compatible with the intended use and distribution.
- Prefer maintained, official, and well-documented sources.
- Add only dependencies that are justified by the approved requirements.
- Record required attribution and licence notices.
- Do not copy code or assets from sources whose licence or usage terms are unknown or incompatible.

The project-owned contents of Everyday AI are licensed under **GNU General Public License v3.0 only (GPL-3.0-only)**. The complete terms are in the root [`LICENSE`](../LICENSE) file. Contributions intended for inclusion in the project should be submitted on that basis, and contributors must have the right to license their contributions under GPL-3.0-only.

The adapted Ponytail skill includes its own upstream attribution and MIT licence notice in `skills/ponytail/NOTICE.md`. That separate notice remains applicable to the Ponytail material. Third-party dependencies, code, and assets may also carry separate licences; verify compatibility and preserve their notices.

## 8. Pull requests

When submitting a pull request:

- Keep it focused on one coherent change.
- Explain the problem and why the change is needed.
- Summarise the approach and any meaningful alternatives considered.
- Link relevant issues and approved feature specifications.
- Identify user-visible behaviour changes.
- Describe tests and checks actually performed, including anything not run.
- Call out unresolved questions, limitations, compatibility concerns, and risks.
- Include relevant documentation and specification updates in the same contribution as the behaviour change.

Before requesting review, check that:

- [ ] The change stays within the agreed scope.
- [ ] Required feature planning and human approval happened before implementation.
- [ ] The feature specification accurately describes the proposed behaviour.
- [ ] Tests cover the important documented rules and edge cases.
- [ ] Relevant tests and checks have been run and reported accurately.
- [ ] No secrets, private user data, or unrelated generated files are included.
- [ ] Third-party licences and attributions have been respected.
- [ ] The diff contains no accidental or unrelated changes.

Reviewers may request changes where code, tests, documentation, or behaviour do not match the approved specification. AI review can assist, but does not replace human review or acceptance.

## 9. Current project decisions and open process details

This guide intentionally does not invent contribution mechanics that have not yet been agreed. The following details remain to be established as the repository and contributor community mature:

- Issue templates and labels.
- Branch naming and commit-message conventions.
- Pull-request template and required review approvals.
- Supported Android and Kotlin versions and the exact build/test commands.
- Private security reporting contact or process.
- Release, signing, and versioning process.

Until these are documented, contributors should keep changes focused, explain their work clearly, and ask maintainers when a process decision is necessary.

## 10. Questions and discussion

For questions about project direction or a proposed feature, start with a discussion or issue in the GitHub repository. For implementation questions, include the relevant specification and explain what has already been investigated.

Thank you for helping make Everyday AI useful, dependable, understandable, and welcoming to contributors.
