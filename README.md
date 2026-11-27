# From Understanding to Explaining

### A Voice-First Technical Communication Coach for Engineering Students

## About

From Understanding to Explaining helps engineering students communicate their technical knowledge confidently.

Students can explain concepts in Hindi, Hinglish or English, identify gaps in their understanding, structure their reasoning and independently explain concepts in English.

This is not a generic English-learning application. Its primary objective is to strengthen technical understanding and the ability to communicate that understanding.

## Problem

Many engineering students understand technical concepts but struggle to explain them during vivas, project reviews and placement interviews.

They may think in their comfortable language but struggle to organise their reasoning in English under pressure.

Our application addresses this gap through guided, concept-based practice.

## MVP Scope

The initial prototype focuses on:

**DBMS → Indexing → B+ Trees**

The learning journey consists of four stages:

1. Express — Explain naturally in a comfortable language.
2. Clarify — Identify conceptual gaps and misunderstandings.
3. Structure — Build an explanation using keywords and hints.
4. Explain in English — Independently communicate the concept in English.

## Feedback

The application provides two independent types of feedback:

- Technical understanding: Correct concepts, incomplete explanations and misconceptions.
- Communication: Structure, reasoning, technical vocabulary and remaining Hinglish in the English attempt.

Technical correctness takes priority over communication polish.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Python, FastAPI, Pydantic |
| Speech-to-text | Sarvam AI |
| AI reasoning | Google Gemini API |
| Text-to-speech | Browser SpeechSynthesis |
| Session storage | Python in-memory dictionary |
| Deployment | Docker, Docker Compose |

## Architecture Principle

**AI interprets; Python validates and controls.**

AI analyses student explanations and returns structured outputs. Python validates the outputs, tracks conceptual understanding and controls progression through the learning stages.

## Running the Project

The intended deployment command is:

```bash
docker compose up
```

The application will support a Sample Walkthrough without requiring external API credentials.

Live AI features will require locally configured API credentials.

## Project Status

Currently in the initial development and architecture phase.

## Security

- Never commit actual API credentials.
- Store local secrets in `.env`.
- Use `.env.example` as the configuration template.

## Project Structure

```text
explain_coach/
├── frontend/
├── backend/
├── ai/
├── docs/
├── tests/
├── AGENTS.md
├── README.md
├── .gitignore
└── .env.example
```