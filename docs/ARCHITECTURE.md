# Everyday AI — Architecture

> **Status:** Initial conceptual architecture — proposed, not approved as a complete implementation design  
> **Last updated:** 2026-11-28

This document describes conceptual responsibilities, boundaries, and technical decisions still to be made for the learning platform. It is not a feature specification and does not authorise implementation of individual features. Each feature must go through the human–AI planning and specification process in [AGENTS.md](../AGENTS.md).

The product requirements in [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) are the canonical record of agreed learner-facing decisions. Architecture must support those decisions rather than redefine them.

## 1. Architectural goals

The architecture should:

- Support natural, voice-first learning conversations, with equivalent text interaction.
- Preserve learner context and progress across interruptions, topic detours, pauses, and resumed sessions.
- Keep the AI tutor conversational while ensuring application data remains authoritative for question identity, coverage, attempts, assessment records, and progress.
- Prevent accidental repetition and silent omission of questions in the agreed learning scope.
- Separate question and learning-flow logic from AI-generated conversational content.
- Support individual learner accounts initially without unnecessarily blocking future account models.
- Protect learner data, including data belonging to children.
- Make behaviour testable, observable, and documented at a detailed level.
- Allow AI, speech, platform, and storage technologies to evolve without requiring a complete redesign.

## 2. Platform and technology status

No application platform or implementation stack has yet been approved.

| Area | Current status | Notes |
|---|---|---|
| Initial client platform | Open | Android, iOS, web, or a combination requires investigation |
| Application language/framework | Open | Select after platform and product requirements are evaluated |
| AI provider/model | Open | Provider strategy, model choice, user choice, and cost controls are undecided |
| Speech recognition | Open | Must support the required languages and conversational interaction |
| Speech synthesis | Open | Must support natural output, interruption, and selected languages |
| Backend | Open | Evaluate against identity, persistence, provider access, privacy, and cost |
| Database/storage | Open | Must preserve stable learning records and resumable progress |
| Authentication | Product requirement; implementation open | Google, Microsoft, Apple, and email/password are intended options |
| Analytics/diagnostics | Open | No analytics or third-party diagnostics are approved by this document |

Do not treat a proposed technology or an example in this document as an approved dependency.

## 3. Conceptual component boundaries

These are responsibility areas, not a requirement to create one module, service, or class for each item. Actual boundaries should be refined during feature planning.

### 3.1 Learner experience

Responsible for:

- Presenting the active learning session.
- Supporting voice and text interaction.
- Showing the main question, deeper follow-up, explanations, examples, and feedback.
- Exposing controls for pause, resume, language preference, and relevant session actions.
- Communicating uncertainty, errors, and learning progress clearly.
- Supporting accessibility and age-appropriate presentation.

The interface should not own duplicated learning rules or independently determine question coverage.

### 3.2 Session and conversation coordinator

Responsible for:

- Maintaining the active learning session context.
- Coordinating learner input, tutor responses, questions, and follow-ups.
- Handling interruptions, clarifying questions, temporary tangents, and return to the learning thread.
- Separating a temporary conversational detour from a change to the learner's saved learning scope.
- Coordinating pause, resume, and session recovery.
- Passing explicit context to the AI tutor without treating model memory as persistent application state.

Exact state transitions, concurrency, and recovery behaviour must be specified in the relevant feature documents.

### 3.3 Learning-flow and question management

Responsible for:

- Representing the learner's selected subject and scope.
- Maintaining the authoritative set or sequence of questions in scope.
- Assigning stable identities to main questions and their deeper follow-ups.
- Recording coverage and the learner's current position.
- Enforcing the no-silent-skipping requirement.
- Distinguishing new questions from intentional revision.
- Coordinating scope changes without corrupting prior progress.

This component must not delegate question history or coverage authority to the AI model. If AI generates questions, application logic must still validate, identify, persist, and track them under agreed rules.

The precise question-generation, validation, completeness, ordering, and scope-change mechanisms remain open.

### 3.4 AI tutor/provider boundary

Responsible for:

- Preparing context for the selected AI model.
- Requesting conversational teaching, explanations, examples, and follow-up content.
- Receiving and handling streaming or non-streaming responses, subject to the eventual provider strategy.
- Handling provider errors, timeouts, rate limits, and usage limits.
- Keeping provider-specific protocols out of unrelated learning logic.

The AI model may assist with teaching and assessment, but must not be the source of truth for question IDs, whether a question has been covered, attempt history, or saved progress. Application rules must validate any structured output that affects persistent learning records.

Provider selection, model selection, learner choice, protocol, streaming, backend requirements, and cost controls remain undecided.

### 3.5 Voice and text interaction

Responsible for coordinating:

- Voice input and speech recognition.
- Text input.
- Spoken tutor output and text rendering.
- Listening, speaking, interruption, cancellation, and handover states.
- Language recognition and temporary language changes.
- Audio focus, permissions, and relevant platform lifecycle behaviour.

Voice and text should use the same underlying learning session and capabilities. Switching modality must not reset learning progress.

The exact speech services, supported languages, streaming behaviour, interruption latency, and offline behaviour remain open.

### 3.6 Assessment and feedback

Responsible for:

- Recording learner responses and their context.
- Keeping an independent initial answer separate from a later post-explanation repeat or explanation.
- Associating feedback and any assessment result with the correct question and attempt.
- Communicating uncertainty and limitations in AI assessment.
- Providing information to revision planning without silently removing questions from the learning scope.

Scoring rubrics, thresholds, confidence, mastery definitions, and revision scheduling have not been approved. An earlier proposal of a score out of 10 with a below-7 revision signal remains a proposal only.

### 3.7 Learner identity and preferences

Responsible for:

- Representing an individual learner account.
- Storing the learner's saved language preference and other approved settings.
- Supporting intended sign-in methods: Google, Microsoft, Apple, and email/password.
- Linking multiple sign-in methods to one learner profile without creating accidental duplicate profiles or enabling account takeover.
- Supporting account recovery and lifecycle behaviour once designed.

The initial product does not include teacher, parent, classroom, or group management. Child account eligibility, age assurance, parental consent, and account recovery require further design.

### 3.8 Learning data and persistence

Responsible for persisting the data required by approved learning behaviour, including conceptual records for:

- Learner profile and saved preferences.
- Subject and learning scope.
- Main questions and linked deeper follow-ups, each with stable identity.
- Question coverage and current position.
- Attempts, including original and post-teaching responses as distinct records.
- Feedback and assessment context.
- Revision flags and revision history.
- Resumable session state.

The storage design must define consistency, ownership, access boundaries, backup, synchronisation, retention, export, deletion, and recovery. No database, schema, cloud store, or retention period is approved by this document.

### 3.9 Downloadable learning materials

A future capability may produce study guides, practice sheets with separate answer keys, and personal revision notes. These are candidate outputs, not approved MVP scope.

If implemented, document generation should use the learner's authorised learning data and clearly identify AI-generated content and its limitations. File formats, rendering approach, and data-export controls remain open.

### 3.10 Safeguarding and policy enforcement

Responsible for enforcing application-level rules relating to:

- Age-appropriate experiences and child safety.
- Consent and account eligibility.
- Sensitive data handling.
- Unsafe or inappropriate learning requests.
- High-stakes subjects and limitations on AI-generated guidance.
- Provider and feature availability based on the user's age, region, consent, or other approved policy.

These controls must not rely solely on a prompt instruction to the AI model. Detailed policies and legal requirements need research and review before relevant implementation.

## 4. Conceptual learning request flow

This is a high-level responsibility flow, not a complete execution algorithm.

1. The learner selects or resumes a learning subject and scope.
2. The application loads the authoritative session state, question identities, coverage, and learner progress.
3. If the requested scope is too broad, the tutor asks focused clarification questions; otherwise the learning flow proceeds.
4. The learning-flow component selects the next eligible main question according to the approved question-coverage rules.
5. The tutor presents the main question and its associated deeper follow-up.
6. The learner answers, asks for the explanation, or interrupts with a related question.
7. The tutor responds conversationally. The session coordinator preserves the learning thread and returns to it when appropriate.
8. The application records the response and its context against the correct stable question and attempt identity.
9. If teaching occurs, a later repeat or explanation is stored separately from the original independent answer.
10. Assessment and revision logic may update feedback and revision priorities according to approved rules, without silently skipping unseen questions.
11. The application persists the current learning position and progress.
12. On pause or interruption, the application preserves enough state to resume the learner's session.

Each feature that implements part of this flow must define exact steps, conditions, states, errors, and side effects in its own approved feature specification.

## 5. Cross-cutting requirements

### Data integrity

- Stable question IDs must be used to prevent accidental duplicates.
- Main questions and deeper follow-ups must have distinct identities and an explicit relationship.
- Question coverage and attempt history must be persisted and authoritative outside the AI model.
- Original and post-teaching responses must not be conflated.
- Intentional revision must be distinguishable from accidental repetition.
- State changes must be safe under retries, repeated events, and interrupted requests.

### Privacy and safeguarding

- Treat learner profile, answers, progress, voice recordings, and transcripts as sensitive.
- Minimise collection and retention.
- Document data flows to AI and speech providers.
- Design age-appropriate safeguards and investigate child privacy and parental-consent requirements.
- Provide clear account and learner-data controls once retention and deletion policies are agreed.
- Avoid sensitive content in logs and diagnostics by default.

### Reliability

- Handle unavailable AI and speech services, network failures, timeouts, rate limits, cancellation, and process lifecycle changes.
- Do not report a question attempt, save, export, or other operation as successful until its outcome is confirmed.
- Make partial failures and uncertain outcomes clear to the learner.
- Preserve the learner's last confirmed progress when an interaction fails.

### Accessibility and inclusivity

- Voice must not be the only way to use the product.
- Text interaction should provide equivalent learning capabilities.
- Language support must be described accurately.
- Age-appropriate presentation and accessibility requirements need explicit design and testing.

### Testability and reviewability

- Keep decision logic accessible to automated tests.
- Test question coverage, no-silent-skipping, identity, duplicate prevention, progress persistence, and independent-versus-post-teaching attempt handling.
- Test interruption, tangent, modality switching, pause, resume, and failure paths.
- Maintain detailed feature specifications as the behavioural reference for implementation and AI-assisted code review.

## 6. Architectural constraints

- No client platform or technology stack is approved yet.
- Do not introduce a backend, database, AI provider, speech service, analytics, or other external dependency without an explicit decision.
- Do not rely on model conversational memory as the authoritative store of learning progress.
- Do not allow AI-generated output to bypass application validation or data-integrity rules.
- Do not silently skip questions because of estimated learner difficulty.
- Do not conflate a post-explanation response with independent knowledge.
- Do not assume adult-oriented defaults are appropriate for child users.
- Do not treat voice as the only interaction modality.
- Do not present AI-generated information or assessments as infallible.

## 7. Decisions requiring investigation or agreement

1. Initial platform and supported device/browser range.
2. AI provider strategy, model choice, and whether learners can select a provider or model.
3. Voice recognition and speech synthesis services, streaming, and interruption behaviour.
4. Backend responsibilities, hosting, and cost model.
5. Database, local/remote persistence, synchronisation, backup, and offline behaviour.
6. Question generation, validation, source quality, ordering, and coverage guarantees.
7. Assessment rubric, scoring, confidence, mastery, and revision scheduling.
8. Authentication, account linking, recovery, and child account rules.
9. Supported languages and accessibility requirements.
10. Data retention, deletion, export, and voice-data policy.
11. Child safeguarding, age assurance, parental consent, and high-stakes subject policy.
12. Initial downloadable document types and formats.
13. Logging, diagnostics, release, and operational support.

Resolve these through focused research and human–AI planning, recording approved decisions in the appropriate documents.

## 8. Relationship to product and feature requirements

- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md) records agreed product direction and unresolved questions.
- [AGENTS.md](../AGENTS.md) defines the mandatory collaborative planning and implementation workflow.
- Every implementation feature requires a detailed, approved specification under `docs/features/`.
- Use [FEATURE_SPEC_TEMPLATE.md](FEATURE_SPEC_TEMPLATE.md) for each feature.
- Update specifications whenever feature logic changes, and ensure tests verify the documented rules.

## 9. Change history

| Date | Change |
|---|---|
| 2026-11-28 | Replaced the former personal-assistant architecture direction with a conceptual learning-platform architecture. Platform and technology choices remain open. |
