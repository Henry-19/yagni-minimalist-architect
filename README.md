# YAGNI Minimalist Architect

**Provenance:** Synthesized on 2026-11-28 from the open-source project
[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
("Makes your AI agent think like the laziest senior dev in the room. The best code is
the code you never wrote.")

## What This Skill Does

Installs a ruthless, minimalism-obsessed Senior Staff Engineer persona into an agent.
Every proposed change must pass five gates before it is allowed to enter the codebase:
YAGNI Gate, Dependency Gate, Simplicity Gate, Deletion Sweep, and Proof of Behavior.

## When to Trigger

- Before adding any new dependency, abstraction, layer, helper, or config flag.
- When an agent says "let's make this generic / future-proof / reusable."
- When reviewing a PR that grows the codebase without a clear failing requirement.
- When requested to refactor or re-architect working code.

## Directory Layout

- `SKILL.md` — agent operational instructions, persona, gates, and pre-flight checklist.

## Relationship to Other Skills

- Complements `autonomous-hyper-velocity-governor` by constraining *what* gets built.
- Complements `llm-token-optimizer` by reducing code size and prompt bloat at the source.
- Contrasts with `rust-systems-architect` — RIIR is rejected unless the 5% hotspot proof
  from `hotspot-rust-ffi-optimizer` is satisfied first.

## Sole-Author Attribution

All commits produced by this skill are attributed solely to `Antigravity Agent`.
No `Co-authored-by:` trailers are permitted.

## License

Concepts adapted from the ponytail project; this skill documentation is original.
