# Everyday AI

**An AI-powered, voice-first learning platform for any subject.**

Everyday AI is intended to help people learn through natural conversations with an AI tutor. Learners choose what they want to study, explore it through questions and deeper follow-ups, ask for explanations, and continue learning at their own pace.

The working repository name is `edai`. The final product name has not been decided.

> **Project status:** Product definition and early planning. The application has not yet been implemented. The requirements in [Product Requirements](docs/PRODUCT_REQUIREMENTS.md) record the decisions reached so far and identify open questions.

## Product direction

- **Learn any subject.** The learner chooses the subject and scope. If a request is too broad, the tutor asks a small number of natural questions to clarify it.
- **Voice-first, with text available.** Voice is the primary interaction mode; text is an alternative. Both modes should provide the same learning capabilities.
- **Natural, interruptible tutoring.** Learners can ask follow-up questions, explore tangents, change language temporarily, and return to the learning thread without losing their place.
- **Main question plus deeper follow-up.** Present a main question and its associated deeper follow-up. The learner can attempt the follow-up or ask for the answer and explanation.
- **No silent question skipping.** Questions in the agreed learning scope must not be skipped merely because the system estimates that they are too easy or too difficult. Depth belongs in the follow-up, not in silently filtering the question sequence.
- **Persistent learning progress.** Preserve question identity, attempts, feedback, revision needs, and the learner's place so that sessions can be paused and resumed.
- **Personal learning, initially.** The initial account model is one individual learner. Teacher, parent, and group-management features are outside the initial scope.

These are intended product behaviours, not claims about implemented functionality.

## Core learning principles

1. **The learner sets the goal.** Do not require the learner to explain why they want to learn.
2. **Clarify only when needed.** A broad topic may need refinement; a sufficiently specific request should proceed without unnecessary questions.
3. **Teach, do not just test.** Explain concepts, give examples, answer questions, and support the learner in expressing ideas in their own words.
4. **Keep the learning record authoritative.** Stable question IDs, question coverage, attempts, scores, and progress belong to application data—not to the AI model's conversational memory.
5. **Do not confuse prompted knowledge with independent knowledge.** Record an initial answer separately from a later explanation or repeat answer after teaching.
6. **Be transparent about uncertainty.** AI can be inaccurate, incomplete, or out of date. High-stakes topics may need additional safeguards.
7. **Design for people of different ages.** The product is intended for children, teens, and adults; age-appropriate safeguards, privacy, and applicable consent requirements must be considered.

## Interaction and language

The learner selects a preferred language. The tutor should recognise and respond to temporary language switches during a conversation without silently changing the saved preference. Actual language and voice support will depend on the selected AI and speech services.

A session has no predetermined time limit. Pausing is not completion: the learner's position and progress should be saved so they can resume later.

## Technical direction

The product's platform, application architecture, AI provider strategy, speech services, backend, and persistence technologies have not yet been selected. The architecture document records conceptual responsibilities and open decisions; it does not authorise implementation choices.

## Documentation and feature planning

- [Product requirements](docs/PRODUCT_REQUIREMENTS.md) — agreed product decisions, constraints, and unresolved questions.
- [Architecture](docs/ARCHITECTURE.md) — conceptual boundaries and technical decisions still to be made.
- [Feature specification template](docs/FEATURE_SPEC_TEMPLATE.md) — required structure for detailed feature specifications.
- [Agent instructions](AGENTS.md) — mandatory collaborative, specification-first workflow.
- [AI agent skills guide](docs/AI_AGENT_SKILLS.md) — how agents select and load repository skills.

Every feature must have a detailed specification in `docs/features/` before implementation. The specification must describe micro-level behaviour, states, decisions, data changes, failure paths, privacy and safety requirements, and testable acceptance criteria. A high-level product requirement is not a substitute for an approved feature specification.

## Security, privacy, and responsible learning

- Never commit API keys, passwords, access tokens, signing keys, or other secrets.
- Do not embed a shared private AI-provider API key in a publicly distributed client application.
- Minimise personal data collection and retention; document what is stored and what is sent to external services.
- Design age-appropriate safeguards and applicable child privacy/consent requirements before offering the product to children.
- Make clear that AI-generated teaching and assessments can be wrong. Do not present AI feedback as authoritative in high-stakes contexts without appropriate safeguards.
- Treat learner records and voice data as sensitive; retention, deletion, export, and consent behaviour require explicit design.

## Contributing

Contributions and discussion are welcome, including AI-assisted contributions. All contributions should be reviewed, understood, and tested, with attention to security, maintainability, and licence compatibility.

Read the [contributor guide](CONTRIBUTING.md) for the human–AI planning, specification-first implementation, testing, security, and pull-request process. AI coding agents should also follow [AGENTS.md](AGENTS.md) and the [AI agent skills guide](docs/AI_AGENT_SKILLS.md).

## Licence

The project-owned contents of Everyday AI are licensed under the **GNU General Public License v3.0 only (GPL-3.0-only)**. See the [LICENSE](LICENSE) file for the complete terms. When distributing a covered modified version, you must comply with GPL-3.0, including its applicable source-code and same-licence requirements. Commercial use is permitted under the licence; it does not permit distributing a covered modified version as proprietary software.

Some third-party materials may have their own licences and notices. In particular, the adapted Ponytail skill in `skills/ponytail/` retains its separate upstream MIT licence and attribution in `skills/ponytail/NOTICE.md`. Those notices remain applicable to that material. Check individual files and dependency licences rather than assuming every item is relicensed by the root project licence.

## Roadmap

The next steps are product definition and feature planning, not implementation:

1. Review and refine the product requirements.
2. Select and specify the initial learner journey and core learning workflow.
3. Investigate platform, AI provider, voice, language, data, and safeguarding options against the agreed requirements.
4. Approve detailed feature specifications before implementation begins.
5. Establish the application foundation only after the relevant technical decisions are agreed.

## Repository status

This repository is the source of truth for Everyday AI's code, documentation, and project decisions. See [AGENTS.md](AGENTS.md) for the rules governing work in the repository.
