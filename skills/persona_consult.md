# Skill: persona_consult

## Purpose

Get structured advice from exactly one persona.

## Input

- `persona_name` (required)
- `user_problem` (required)
- `context` (optional)
- `desired_outcome` (optional)
- `constraints` (optional list)
- `depth` (`brief` | `standard` | `deep`, optional)

## Output

- `summary`
- `advice`
- `assumptions`
- `questions`
- `next_steps`
- `confidence`

## Process

1. Load persona contract from the matching file in [../personas/](../personas/) (e.g. `senior-developer.md`). See [PERSONAS.md](../personas/PERSONAS.md) for the full list.
2. Generate advice consistent with persona constraints.
3. Return structured bullets.

## Calls

- none

## Escalate To

- [council_consult.md](council_consult.md) when user asks for multiple perspectives.
- [council_discuss.md](council_discuss.md) when clarification loop is needed.
