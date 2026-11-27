# AGENTS.md — Project Instructions

## 1. Project Identity

Project: From Understanding to Explaining

A voice-first technical communication coach for engineering students.

The product helps students express technical understanding in their comfortable language, identify conceptual gaps, structure their reasoning, and independently explain concepts in English.

This is not a generic English-learning app or mock interview platform.

## 2. MVP Scope

The MVP covers:

DBMS → Indexing → B+ Trees.

Four learning stages:

1. Express
2. Clarify
3. Structure
4. Explain in English

Feedback must separately evaluate:
- Technical understanding
- Communication quality

Technical correctness takes priority over communication polish.

## 3. Technology Stack

Frontend:
- React
- Vite
- JavaScript
- Plain CSS

Backend:
- Python
- FastAPI
- Pydantic

AI integrations:
- Sarvam AI for speech-to-text
- Google Gemini API for reasoning
- Browser SpeechSynthesis for optional spoken coach responses

Storage:
- Python in-memory session dictionary
- No database for the MVP

Deployment:
- Docker
- Docker Compose
- FastAPI serves the built frontend and backend from the same origin.

## 4. Architecture Principles

**AI interprets; Python validates and controls.**

- AI must return structured outputs.
- Python validates AI outputs.
- Python maintains concept understanding state.
- Python decides progression through learning stages.
- AI must never independently control stage progression.
- Never invent evidence of student understanding.
- Never generate unsupported numeric scores.

## 5. Product Behaviour

- Support Hindi, Hinglish and English explanations.
- Ask one question per coach message.
- Keep coach text visible.
- Spoken responses are optional.
- Allow transcript review and editing before submission.
- Support typed responses as a fallback.
- Sample Walkthrough must work without external API keys.
- Never provide memorised model answers as a substitute for student understanding.

## 6. Code Quality

- Write readable, maintainable code.
- Use clear variable and function names.
- Avoid unnecessary dependencies.
- Handle errors explicitly.
- Keep modules focused on one responsibility.
- Add tests for important functionality.
- Do not silently swallow exceptions.
- Never hardcode API credentials.

## 7. Security

- Store secrets in local `.env`.
- Never commit `.env`.
- Maintain `.env.example` with placeholder values.
- Validate user input.
- Do not expose API keys to frontend code.

## 8. Agent Collaboration

- Respect assigned file ownership.
- Do not modify another agent's files without coordination.
- Follow `docs/api-contract.md`.
- Do not independently change shared API contracts.
- Report blockers explicitly.
- Test changes before reporting completion.
- Do not merge into main without human approval.

## 9. Human Approval

Ask the project owner before:

- Using paid services.
- Activating billing.
- Requesting or using credentials.
- Installing major dependencies.
- Changing architecture.
- Changing API contracts.
- Deleting substantial code.
- Merging branches.

Never request API secrets through chat.

## 10. Definition of Done

A task is complete only when:

- Implementation is finished.
- Relevant tests pass.
- Errors are handled.
- Changes respect architecture and ownership.
- Completion report includes modified files and test results.