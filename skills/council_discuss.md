# Skill: council_discuss

## Purpose

Run a multi-turn council session with clarifications and evolving recommendations.

## Input

- `requestText` (required)
- `state` (optional)
  - `sessionId`
  - `turn`
  - `history[]`
- `answer` (optional)
- `personasRequested` (optional list)

## Output

- `status`
- `message`
- `nextAction`
- `output` (council synthesis for this turn)
- `state` (returned, for explicit handoff)

## Process

1. If no `state`, initialize session.
2. Ask clarification when ambiguity is high.
3. For each completed turn, run [council_consult.md](council_consult.md).
4. Return updated `state` so any harness can continue the session.

## Calls

- [council_consult.md](council_consult.md)
- [persona_consult.md](persona_consult.md)

## Escalate To

- none
