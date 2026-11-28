# Product Requirements — Everyday AI

> **Status:** Product direction agreed in discussion; detailed feature specifications and several technical/product decisions remain open.  
> **Last updated:** 2026-11-28  
> **Product name:** Working repository name only; final name not decided.

This document records the product decisions reached so far. It is the canonical high-level product requirements record. It does not replace the detailed, approved feature specifications required before implementation.

## 1. Product vision

Everyday AI is an AI-powered, voice-first learning platform that helps people learn any subject through natural conversations with an AI tutor.

The learner chooses what they want to learn. The tutor helps define a useful scope when necessary, asks questions, explores deeper follow-ups, explains concepts, gives examples, responds to interruptions and tangents, and preserves the learner's progress over time.

**Guiding principle:** Learn anything, practise intelligently, and remember more with less wasted effort.

## 2. Intended audience

- The product is intended for anyone: children, teens, and adults.
- Age must not be used as a proxy for learning ability or to automatically determine academic difficulty.
- The product must consider age-appropriate safeguards, privacy, and applicable consent or parental-registration requirements.
- The detailed age-assurance, parental-consent, safeguarding, and account-eligibility approach is unresolved and requires research before launch to children.

## 3. Subjects and AI accuracy

- Learners may choose any subject.
- The product must clearly communicate that AI can make mistakes and may provide inaccurate, incomplete, or outdated information.
- High-stakes subjects and use cases may require additional safeguards, more careful sourcing, or limitations. The precise policy remains to be designed.
- Do not imply that AI-generated teaching, answers, or assessments are infallible.

## 4. Learner goals and scope

- The learner defines what they want to learn.
- The product must not require the learner to explain why they want to learn it.
- If the requested subject is too broad to create a useful learning path (for example, "Roman History"), the tutor should ask a small number of natural refinement questions.
- Clarification may offer meaningful scope choices, such as general knowledge, the Roman Republic, the Roman Empire, or daily life and society.
- If the learner's request is already sufficiently specific, proceed without unnecessary clarification.
- The learner may refine or expand the scope later without losing existing progress.
- How scope changes affect question coverage and already completed work must be defined in the relevant feature specification.

## 5. Interaction model

### 5.1 Voice and text

- Voice is the primary interaction mode.
- Text is supported as an alternative, including for accessibility.
- Voice and text should provide the same learning capabilities.
- Switching between voice and text must not reset or interrupt the learning session.
- Voice interaction should feel natural and conversational, support interruption, and allow follow-up questions.
- Detailed speech recognition, synthesis, streaming, latency, and interruption behaviour remain to be specified.

### 5.2 Tutor conversation

- The learner may ask questions at any point.
- The learner may explore a tangent or temporarily change subject.
- The tutor should respond naturally and help the learner return to the learning thread when appropriate.
- The learner should be able to ask for an explanation, example, or the answer rather than being forced to attempt every response.
- The tutor may invite the learner to explain a concept in their own words after teaching it.
- The learner's saved learning position must survive interruptions and topic detours.

### 5.3 Language

- The learner selects a preferred language.
- The tutor should automatically recognise and respond to temporary language changes during a conversation.
- A temporary language switch must not silently change the learner's saved preferred language.
- Actual language and voice availability depends on the selected AI and speech capabilities; supported languages must be communicated accurately.
- Detailed language-selection and recognition behaviour remains to be specified.

## 6. Question and follow-up learning pattern

The intended learning pattern is:

1. Present one main question.
2. Present or make available an associated deeper "senior follow-up" question.
3. Let the learner attempt the follow-up or ask the tutor to provide its answer and explanation.
4. Teach the relevant concept with explanations and examples as needed.
5. Where useful, invite the learner to explain or repeat the concept in their own words.
6. Record the learner's original answer separately from any later answer given after explanation.

Important constraints:

- Questions within the agreed learning scope must not be skipped merely because the AI estimates that they are at a different difficulty level.
- The system must not silently move the learner between difficulty bands as a reason to omit questions.
- The deeper follow-up provides additional depth; it is not a replacement for the main question.
- The main question and its follow-up must have distinct stable identities and progress records while remaining linked.
- A learner choosing to hear an answer rather than attempt it must be represented accurately in the learning record; it must not be recorded as an independent correct answer.
- Difficulty may inform the depth or framing of a follow-up, but must not be used to silently filter the agreed question sequence.

The exact question-generation or question-bank strategy, ordering, completeness rules, and handling of changing scope remain to be specified.

## 7. Assessment, revision, and progress

The product concept includes assessment and adaptive revision, subject to the constraints above.

- Store question identity and learner attempts persistently.
- Preserve answer history, feedback, assessment results, and revision history.
- Identify areas where the learner needs more practice and allow learner-flagged questions to be revisited.
- Revision may resurface previously encountered questions intentionally. It must not cause unseen questions in the agreed scope to be silently skipped.
- Track original independent performance separately from post-explanation repetition or recall.
- Prevent accidental repetition by using stable question IDs and persisted question history. Any intentional revision should be identifiable as revision, not an accidental duplicate.
- The application/database, not the AI model's conversational memory, is authoritative for question history, coverage, progress, and revision state.
- The learner's current position must be saved when they pause and restored when they resume.

An earlier concept proposed scoring answers out of 10 and using a score below 7 as a revision signal. These values are **not yet approved requirements**. Scoring method, thresholds, confidence, assessment rubrics, and the learner-facing presentation need a separate decision.

## 8. Session lifecycle

- There is no predetermined session duration.
- The learner continues until they choose to pause or otherwise end the session.
- Pausing is not the same as completing a learning goal or topic.
- Save enough state to resume at the correct point, including the current scope, question/follow-up position, and relevant progress.
- Session timeout, sign-out, device change, connectivity loss, and recovery behaviour remain to be specified.

## 9. Accounts and identity

- The initial account model is an individual learner account.
- Teacher, parent, classroom, and group-management functionality are outside the initial scope.
- The architecture should not unnecessarily prevent future expansion to those models.
- Intended sign-in options are Google, Microsoft, Apple, and email/password.
- All sign-in methods must resolve to one individual learner profile when the same person links multiple methods.
- Account linking must be designed to avoid duplicate profiles and prevent account takeover.
- Exact identity provider configuration, account recovery, verification, linking confirmation, and child account rules remain to be specified.

## 10. Downloadable learning materials

The product discussion has identified downloadable learning documents as a potential capability. The following are candidate document types, not yet approved MVP requirements:

- **Study guide:** questions, suggested answers, explanations, and examples organised by topic.
- **Practice sheet:** questions only, with space for learner answers, plus a separate answer key.
- **Personal revision notes:** the learner's difficult questions, feedback, explanations, and areas to revisit.

PDF and Word were suggested as possible formats. Which document types and formats belong in the initial release remains unresolved. Any generated document must clearly distinguish AI-generated suggestions from verified source material and should reflect the learner's saved progress where relevant.

## 11. Core data principles

The eventual data model must support, at minimum, the concepts below. This is a conceptual requirement, not an approved schema.

- Individual learner profile and saved preferences.
- Learning subject and scope.
- Stable question identity, including a distinct identity for a deeper follow-up.
- Relationship between a main question and its follow-up.
- Question coverage and status.
- Attempt history, including the original answer and later post-teaching response as separate records.
- Feedback and assessment information, with the method and context of assessment.
- Revision flags and revision history.
- Current learning position and resumable session state.
- Preferred language, distinct from temporary conversation language.

The detailed schema, storage location, retention, export, deletion, backup, and synchronisation policies remain open.

## 12. Privacy, safety, and responsible learning

- Learner answers, progress, account details, and voice recordings or transcripts must be treated as sensitive personal data.
- Minimise collection and retention.
- Clearly explain what data is sent to AI and speech providers and what is retained by the application.
- Define consent, deletion, export, and account closure behaviour.
- Design age-appropriate safeguards and investigate applicable child privacy and parental-consent requirements.
- Establish a policy for unsafe, inappropriate, or high-stakes learning requests.
- Make AI uncertainty visible and avoid overstating the reliability of generated facts or assessments.
- Do not make claims of legal compliance until the relevant requirements have been researched and reviewed.

## 13. Technical decisions not yet made

The following are deliberately unresolved and must not be silently assumed:

- Initial platform(s) and client application technology.
- AI provider/model strategy, including whether learners can choose providers or models.
- Speech recognition and text-to-speech providers.
- Streaming and real-time conversation architecture.
- Backend requirements and hosting model.
- Database and local/remote persistence strategy.
- Authentication implementation and account-linking approach.
- Supported language list and voice availability.
- Accessibility requirements and testing approach.
- Data retention, deletion, export, backup, and synchronisation.
- Safeguarding, age assurance, parental consent, and high-stakes subject policy.
- Assessment rubric, scoring approach, revision scheduling, and mastery definitions.
- Initial downloadable document types and formats.
- MVP scope, delivery priorities, operating costs, and release model.

## 14. Next planning priorities

The next work should remain collaborative and proceed one decision at a time.

1. Define the end-to-end core learner journey, from choosing a subject through question, follow-up, explanation, pause, and resume.
2. Define the question set and coverage rules, including how questions are generated, reviewed, ordered, and revised without silent skipping.
3. Define answer assessment and feedback, including the distinction between independent and post-teaching responses.
4. Investigate platform, AI, voice, and persistence options against the agreed learner experience.
5. Define child safeguarding, privacy, and account requirements before implementation of relevant functionality.
6. Decide which downloadable materials, if any, belong in the initial release.

Each implementation feature must then receive its own detailed specification under `docs/features/`, using [the feature specification template](FEATURE_SPEC_TEMPLATE.md), and be reviewed and approved before coding begins.

## 15. Change history

| Date | Change |
|---|---|
| 2026-11-28 | Initial repository product requirements created from the decisions reached in product-planning discussions. |
