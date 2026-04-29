# Skill: council_consult

## Purpose

Consult multiple personas and produce one synthesis.

## Input

- `user_problem` (required)
- `context` (optional)
- `desired_outcome` (optional)
- `constraints` (optional list)
- `selected_personas` (optional list)
- `depth` (`brief` | `standard` | `deep`, optional)

## Output

- `responses[]` (per persona)
- `synthesis.agreements`
- `synthesis.conflicts`
- `synthesis.risks_tradeoffs`
- `synthesis.next_steps`

## Process

1. Load active personas from [council_define_personas.md](council_define_personas.md).
2. For each persona, run [persona_consult.md](persona_consult.md).
3. Synthesize across responses.

## Calls

- [persona_consult.md](persona_consult.md)
- [council_define_personas.md](council_define_personas.md)

## Escalate To

- [council_discuss.md](council_discuss.md) when the user needs iterative back-and-forth.
