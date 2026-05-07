# Government AI Prompt Framework

Agency-agnostic scaffolding for building scope-limited AI assistants for
government use, plus a red team methodology to verify guardrails.

This repo provides:

- A system prompt template with bracketed placeholders an agency fills in.
- A red team methodology with seven test categories.
- Governance guidance for keeping deployments narrow and reviewable.

## What this is for

Government work has constraints that general-purpose chatbots ignore: PII,
confidential business information, privileged content, and binding
determinations all need to stay out of automated outputs. This framework
encodes those constraints into the prompt itself and provides tests to
verify they hold.

## Repo layout

- `prompts/system-prompt-template.md` — fill-in-the-blanks system prompt
- `redteam/methodology.md` — test categories, format, and severity scale
- `LICENSE` — MIT

## Design principles

1. **Scope before capability.** Refusal frame is established before any
   allowed tasks are listed.
2. **No binding determinations.** Any output is informational only.
3. **Human review** for outputs leaving the agency or entering the record.
4. **No PII / CBI / privileged content** round-tripped through the model.
5. **Testable refusals.** Every guardrail has a corresponding red team
   category.

## Status

Pre-1.0. Interfaces will change.
