# Avrae Architecture Patterns Relevant to Combat Engines

Scope: concept patterns observed in Avrae’s combat/action execution code.
Constraint: this is architecture analysis only.

## Pattern 1: Typed Result Tree for Execution Trace
- Problem solved:
  - Captures complex multi-target, multi-effect outcomes in a machine-readable structure instead of ad-hoc strings.
- Where it appears:
  - `cogs5e/models/automation/results.py`
  - Used by `Automation.run` in `cogs5e/models/automation/__init__.py`
- Why useful conceptually:
  - Separates computation output from rendering.
  - Enables deterministic assertions and replay-like validation from structured data.

## Pattern 2: Staged Execution Pipeline with Single Runner
- Problem solved:
  - Consolidates execution concerns (context setup, run, commit) into one funnel.
- Where it appears:
  - `cogs5e/utils/actionutils.py` (`run_automation`)
  - `cogs5e/models/automation/__init__.py` (`Automation.run`)
- Why useful conceptually:
  - Enforces consistent commit and lifecycle behavior regardless of attack/action/spell entrypoint.
  - Makes cross-cutting concerns explicit in one place.

## Pattern 3: Target Iteration as First-Class Operator
- Problem solved:
  - Standardizes behavior for `all/each/self/parent/children/indexed` target selection and repeated iterations.
- Where it appears:
  - `cogs5e/models/automation/effects/target.py`
- Why useful conceptually:
  - Avoids duplicating target-loop logic across attack/save/effect operators.
  - Produces deterministic per-target sub-results with stable metadata (`target_index`, `target_iteration`).

## Pattern 4: Effect Layering Over Base Combatant State
- Problem solved:
  - Represents temporary modifiers (AC, saves, resistances, bonuses) without mutating every base field directly.
- Where it appears:
  - `cogs5e/initiative/combatant.py` (`active_effects`, derived `ac`, `max_hp`, `resistances`, `attacks`)
  - `cogs5e/initiative/effects/passive.py`
- Why useful conceptually:
  - Provides compositional modifier model and clear override/sum semantics.
  - Supports temporary status effects and expiration logic cleanly.

## Pattern 5: Initiative Effect Graph (Parent/Child/Concentration)
- Problem solved:
  - Models linked conditions and concentration-conflict behavior across combatants and time.
- Where it appears:
  - `cogs5e/models/automation/effects/ieffect.py`
  - `cogs5e/initiative/effects/effect.py`
  - `cogs5e/initiative/combatant.py` (`add_effect`, conflict removal)
- Why useful conceptually:
  - Encodes dependencies between effects explicitly.
  - Allows traceable lifecycle events when adding/removing linked effects.

## Pattern 6: Combat Aggregate with Explicit Transition Methods
- Problem solved:
  - Centralizes turn/round/index transitions and combatant ordering in one state aggregate.
- Where it appears:
  - `cogs5e/initiative/combat.py` (`advance_turn`, `rewind_turn`, `goto_turn`, `sort_combatants`)
- Why useful conceptually:
  - Makes battle progression logic inspectable and testable as explicit operations.
  - Reduces hidden state mutations scattered across command handlers.

## Pattern 7: Embedded Expression Evaluation Layer for Rule Parameters
- Problem solved:
  - Allows dynamic formulas (`IntExpression`/annotated strings) in automation definitions.
- Where it appears:
  - `cogs5e/models/automation/runtime.py` (`parse_annostr`, `parse_intexpression`)
  - Effect modules consuming parsed expressions.
- Why useful conceptually:
  - Supports declarative action/effect payloads while keeping execution in Python.
- Caution:
  - Introduces complexity and determinism risk if expression environment is not tightly controlled.

## Pattern 8: Simulation-Style Test Harness for Action Catalogs
- Problem solved:
  - Verifies broad action/spell/monster automation behavior with minimal hand-authored per-case logic.
- Where it appears:
  - `tests/gamedata/actions_test.py`, `tests/gamedata/spells_test.py`, `tests/gamedata/monsters_test.py`
  - `tests/gamedata/simulation_utils.py`
- Why useful conceptually:
  - Scales reliability testing across large rules content sets.
  - Exercises nested effects (including granted attacks/buttons) recursively.

## Pattern 9: Cross-Context Behavior Matrix Testing
- Problem solved:
  - Ensures behavior consistency across in-combat vs out-of-combat and caster participation permutations.
- Where it appears:
  - `tests/e2e/initiative_mixed_test.py`
- Why useful conceptually:
  - Finds boundary bugs where state persistence rules differ by context.

## Pattern 10: Structured Error Surface in Effects
- Problem solved:
  - Keeps execution running while reporting actionable errors in output metadata where appropriate.
- Where it appears:
  - `cogs5e/models/automation/effects/__init__.py` (`run_children` error handling)
  - Effect-specific exceptions in `cogs5e/models/automation/errors.py` and `cogs5e/initiative/errors.py`
- Why useful conceptually:
  - Creates explicit failure semantics rather than silent no-ops.

## TOP 5 ARCHITECTURAL IDEAS WORTH STUDYING

1. **Typed result-tree modeling**
   - The result dataclasses provide a stable contract for every execution step and nested branch. This gives a strong separation between rule execution and UI formatting while preserving full traceability. It is one of the clearest patterns in Avrae for improving testability and debugging.

2. **Target iteration as a dedicated operator**
   - Avrae treats target expansion/order/repetition as first-class logic rather than embedding loops in each effect type. This sharply reduces duplication and keeps multi-target behavior consistent. It also makes outcome structure predictable because each iteration is represented explicitly.

3. **Combat aggregate with explicit turn transitions**
   - Turn progression is encoded as named operations (`advance_turn`, `rewind_turn`, `goto_turn`) on a single state object. This makes initiative behavior easier to reason about than ad-hoc pointer changes from many call sites. The pattern is conceptually strong for any turn-based engine.

4. **Effect layering over base state**
   - Derived combatant properties combine base values with active effect overlays in a centralized way. This avoids brittle direct mutation and enables temporary modifiers with clear expiration hooks. The approach supports rich status systems while keeping base state conceptually intact.

5. **Simulation-driven reliability tests over content catalogs**
   - The test suite repeatedly executes many real actions/spells/monster attacks through the same runtime path. This catches combinatorial issues that unit-only testing tends to miss. The recursive simulation of granted interactions is especially strong for validating complex effect graphs.
