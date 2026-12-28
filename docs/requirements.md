# Requirements

## Functional Requirements

### R1 – User Input
Students can type their questions.
Empty questions should show an error message.
Questions above 300 characters should be rejected.

### R2 – Correct Answers
The app should provide answers only from the approved college FAQ.

### R3 – Unknown Questions
If the answer is not available, show:
"I do not know. Please contact the office."

### R4 – Fallback
If AI is unavailable, FAQ information should still be displayed.

### R5 – API Key Security
API keys should never be stored in code or uploaded to GitHub.

### R6 – Health Check
The `/health` page should return:
`status: ok`

## User Stories

1. As a student, I want quick answers so that I do not need to visit the office repeatedly.

2. As office staff, I want answers to come only from approved FAQs so that college rules remain correct.

3. As a student, I want to know the source of an answer so that I can trust it.