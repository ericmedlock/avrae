# Avrae Fit Analysis for Golden Goat Deterministic Combat

Context alignment target:
- Golden Goat deterministic rules engine is authoritative.
- LLM narration is non-authoritative.
- Immediate priorities: reliability, simplification, scope contracts, testing.

License note: no recommendation here requires copying GPL code; all recommendations are architecture/test pattern re-implementation.

## Delta Analysis

### What Avrae does that Golden Goat likely needs soon
- Strong typed execution-result tree for action resolution (`AutomationResult` and child result types).
- Explicit combat aggregate with turn pointer and serializable state snapshot.
- Clear target iteration contract (including multi-target and repeated iterations).
- Effect system with finite duration + concentration conflict handling.
- Simulation-heavy test strategy over large action catalogs with recursive effect execution.
- Centralized action execution funnel with explicit commit semantics.

### What Avrae does that Golden Goat should avoid for now
- Discord-first command and interaction architecture (`cogs5e/initiative/cog.py`, `buttons.py`).
- Deep embedding of output formatting into rules execution path (embed queue model).
- Large surface of effect modifiers before core deterministic subset is stable.
- Entitlement/account integration concerns mixed into action execution paths.
- NLP recording subsystem in combat core orbit.

### What could accelerate the next 1-2 Golden Goat iterations
- Adopt a strict "result tree as source-of-trace" contract similar to `results.py`.
- Build a minimal `Combat` aggregate with explicit transition methods and snapshot serialization.
- Define a v1 effect schema subset (duration, concentration, small passive modifier set).
- Implement deterministic target iteration semantics and iteration-index metadata.
- Port Avrae-style simulation tests into pytest to stress action/effect combinations.

### What is too heavy / too coupled / too Discord-specific
- Any direct adaptation of command cogs, button handlers, Discord mentions/messages.
- Runtime that simultaneously owns UI composition and rule mutation.
- Full initiative effect feature set (granted buttons, parent/child chaining) before v1 rules are stable.

## Top 10 Study Shortlist (Ranked)

1. **contract pattern**: Typed recursive result schema for every execution step (`cogs5e/models/automation/results.py`).
2. **state model pattern**: Combat aggregate with explicit turn-transition methods (`cogs5e/initiative/combat.py`).
3. **initiative pattern**: Index+round based advancement and rewind semantics (`cogs5e/initiative/combat.py`).
4. **parser/command pattern**: Separation of target resolution from execution (`cogs5e/utils/targetutils.py`).
5. **automation boundary**: Single orchestration funnel with commit policy (`cogs5e/utils/actionutils.py`).
6. **effect modeling pattern**: Passive effect schema with sparse serialization (`cogs5e/initiative/effects/passive.py`).
7. **effect modeling pattern**: Duration/concentration/stacking parent-child effect lifecycle (`cogs5e/models/automation/effects/ieffect.py`, `cogs5e/initiative/effects/effect.py`).
8. **testing pattern**: Recursive simulation of granted effects/actions (`tests/gamedata/simulation_utils.py`).
9. **testing pattern**: Data-driven broad action/monster simulation tests (`tests/gamedata/actions_test.py`, `tests/gamedata/monsters_test.py`).
10. **error-handling pattern**: Domain-specific exception types around combat and automation (`cogs5e/initiative/errors.py`, `cogs5e/models/automation/errors.py`).

## Hard NO List (Do Not Import Mentally Right Now)

- `cogs5e/initiative/cog.py` command architecture and command argument UX assumptions.
- `cogs5e/initiative/buttons.py` and button interaction model.
- `cogs5e/initiative/upenn_nlp.py` recording subsystem and Redis key-space patterns.
- Embed-first output pipeline as rules-engine runtime concern (`AutomationContext` output queue usage in `runtime.py`).
- Full breadth of effect modifiers at once from `InitPassiveEffect`; start with a narrow deterministic subset.
- Any pattern where persistence commits are implicitly triggered by presentation layer events.

## Where Avrae Is Definitely Not a Fit

- Discord transport/presentation mechanics.
- Chat-interaction centric control loop.
- Mixed command UX + rules execution modules as core engine design.

## Recommended Next Action

**Single best follow-up audit prompt:** action/attack execution analysis

Suggested prompt:

"Perform a deep static audit of Avrae action/attack execution from selector -> target resolution -> automation runtime -> result tree -> commit boundaries. Produce a deterministic re-implementation blueprint for Golden Goat with: (1) pure function boundaries, (2) seeded RNG strategy, (3) schema definitions for input/output events, (4) failure mode matrix, and (5) minimum viable pytest suite for deterministic correctness."