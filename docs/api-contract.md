# API Contract — From Understanding to Explaining

Version: 1.0
Status: Initial contract for MVP development

## 1. Purpose

This document defines communication between the React frontend, FastAPI backend and AI integration services.

All agents must follow this contract.

Changes require approval from the project owner.

## 2. Base URL

Development:

`http://localhost:8000`

All endpoints use the `/api` prefix.

Content type: `application/json`, except audio uploads.

## 3. Core Endpoints

### 3.1 Health Check

GET `/api/health`

Purpose: Verify backend availability.

Response:

```json
{
  "status": "ok"
}
```

### 3.2 Create Session

POST `/api/sessions`

Request:

```json
{
  "mode": "sample"
}
```

Supported modes:
- `sample`: Works without external API keys.
- `live`: Uses configured external AI services.

Response:

```json
{
  "session_id": "session-123",
  "mode": "sample",
  "stage": "express",
  "status": "active"
}
```

The backend initializes the session and controls its progression.

### 3.3 Retrieve Session

GET `/api/sessions/{session_id}`

Purpose: Retrieve current session state.

Response:

```json
{
  "session_id": "session-123",
  "mode": "sample",
  "stage": "express",
  "status": "active",
  "conversation": []
}
```

### 3.4 Speech Transcription

POST `/api/sessions/{session_id}/transcribe`

Content type: `multipart/form-data`

Request:
- `audio`: Recorded audio file.

Purpose:
- Send audio to Sarvam AI in live mode.
- Return a transcript for student review.
- Do not submit the transcript to the coaching engine automatically.

Response:

```json
{
  "transcript": "A B+ Tree is a balanced tree...",
  "language": "en",
  "status": "transcribed"
}
```

Sample mode must not require Sarvam credentials.

### 3.5 Submit Student Explanation

POST `/api/sessions/{session_id}/turn`

Request:

```json
{
  "input_text": "A B+ Tree stores keys in internal nodes...",
  "input_mode": "typed"
}
```

Supported input modes:
- `typed`
- `voice`

For voice input, submit the final transcript after student review and editing.

Important:
- The frontend must not decide the current learning stage.
- The frontend must not decide when a stage is complete.
- The backend determines progression using validated analysis.

Response:

```json
{
  "session_id": "session-123",
  "stage": "express",
  "stage_status": "in_progress",
  "coach_message": "How are B+ Tree records accessed through the leaf nodes?",
  "technical_feedback": {
    "correct": [],
    "incomplete": [],
    "misconceptions": []
  },
  "communication_feedback": null,
  "next_action": "continue"
}
```

Possible `next_action` values:
- `continue`
- `advance`
- `complete`

The backend is responsible for determining the appropriate action.

Feedback fields may be empty or null when insufficient evidence exists.

## 4. Learning Stages

The backend controls these stages in order:

1. `express`
2. `clarify`
3. `structure`
4. `explain_in_english`

The frontend displays the current stage returned by the backend.

A stage must not advance simply because a student submits a response.

## 5. Feedback Structure

Technical understanding:

- `correct`: Concepts demonstrated correctly.
- `incomplete`: Concepts requiring further explanation.
- `misconceptions`: Incorrect technical understanding.

Communication feedback:

- Explanation structure.
- Reasoning clarity.
- Technical vocabulary.
- Remaining Hinglish in the English attempt.

Do not generate unsupported numerical scores.

Technical correctness takes priority over communication polish.

## 6. Error Response Format

All API errors should follow:

```json
{
  "error": {
    "code": "SESSION_NOT_FOUND",
    "message": "The requested session does not exist."
  }
}
```

Use appropriate HTTP status codes:

- 400: Invalid request.
- 404: Session not found.
- 422: Validation error.
- 500: Internal server error.
- 503: External service unavailable.

Never expose API credentials or internal secrets in error responses.

## 7. Architecture Responsibilities

Frontend:
- Display screens and conversation.
- Record audio.
- Allow transcript editing.
- Submit typed or reviewed voice input.
- Display feedback.
- Optionally read coach messages aloud.

Backend:
- Manage sessions.
- Validate requests.
- Maintain concept tracking.
- Control learning stage progression.
- Validate AI responses.
- Return structured feedback.

AI Integration:
- Integrate Sarvam speech-to-text.
- Integrate Gemini reasoning.
- Use the reviewed Concept Pack.
- Return structured analysis.
- Never control application progression independently.

## 8. Important Rules

1. Python is the authority for session state and progression.
2. AI output must be validated before use.
3. Sample mode must work without API credentials.
4. Every coach message must contain visible text.
5. Only one question should be asked per coach message.
6. The student must review voice transcripts before submission.
7. No memorised model answers.
8. No unsupported numerical scores.
9. All agents must follow this contract.
10. Changes to this contract require human approval.

## 9. Implementation Status

This is the initial shared API specification.

Actual Pydantic models, endpoint implementations and integration tests must conform to it.

Any proposed changes must be documented and approved before implementation.