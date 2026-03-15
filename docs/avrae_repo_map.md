# Avrae Combat-Fit Repo Map (for Golden Goat)

Scope: static inspection focused on deterministic combat/state handling, not full-repo review.
License note: recommendations below are architecture/design/testing concepts to re-implement, not code-copy guidance.

## 1) Repo Map by Combat Concern

### Combat state (authoritative battle object + lifecycle)
- `cogs5e/initiative/combat.py`
  - Core battle aggregate (`Combat`) with state fields: channel/message identity, combatants, round, turn, index, options, metadata.
  - Serialization/deserialization (`to_dict`, `from_dict`) and DB persistence (`mdb.combats`).
  - Turn transition functions (`advance_turn`, `rewind_turn`, `goto_turn`, `skip_rounds`, `end_round`).
  - Summary generation and commit/finalization (`commit`, `final`).
- `cogs5e/initiative/errors.py`
  - Domain-specific combat errors (`CombatNotFound`, `NoCombatants`, etc.).

### Initiative / turn order
- `cogs5e/initiative/combat.py`
  - Sort and current-pointer mechanics (`sort_combatants`, `index`, `turn_num`).
  - Dynamic reroll option (`reroll_dynamic`) and round transitions.
- `cogs5e/initiative/combatant_builders.py`
  - Initiative creation inputs from args and dice/override handling.
- `cogs5e/initiative/group.py`
  - Group-as-combatant model; grouped turn semantics.

### Action / command parsing
- `cogs5e/initiative/cog.py`
  - Discord command boundary (`!init begin/add/madd/join/...`) and argument translation.
- `cogs5e/sheetManager.py`
  - Action invocation path (`!a`/`!attack`) to attack/action selection.
- `cogs5e/utils/targetutils.py`
  - Target resolution in/out of combat, group expansion, per-target arg context.
- `cogs5e/utils/actionutils.py`
  - Unified attack/action/spell execution orchestration.

### Attack / damage / effect resolution
- `cogs5e/models/automation/__init__.py`
  - `Automation.run` orchestration over effect graph.
- `cogs5e/models/automation/runtime.py`
  - `AutomationContext` + `AutomationTarget`; execution state, metavars, embed queue, target interfaces.
- `cogs5e/models/automation/effects/attack.py`
  - To-hit resolution, advantage reconciliation, crit/hit/miss branching.
- `cogs5e/models/automation/effects/damage.py`
  - Damage roll AST transforms, crit modes, resistance transform application, HP mutation.
- `cogs5e/models/automation/effects/target.py`
  - Target iteration contract (`all`, `each`, `self`, `parent`, `children`, indexed).
- `cogs5e/models/automation/effects/ieffect.py`
  - Adds initiative effects; supports stacking, concentration conflict, parent/child links, and granted attacks/buttons.
- `cogs5e/models/automation/effects/save.py`, `check.py`, `condition.py`, `remove_ieffect.py`, `roll.py`, `usecounter.py`, `castspell.py`, `temphp.py`, `text.py`, `variable.py`
  - Additional effect operators and control flow primitives.

### Combatant models
- `cogs5e/initiative/combatant.py`
  - Core `Combatant`, `MonsterCombatant`, `PlayerCombatant` models.
  - HP/AC/resistance derivation with active effects; concentration/effect APIs.
- `cogs5e/initiative/group.py`
  - Group wrapper implementing combatant-like interface.
- `cogs5e/initiative/types.py`
  - `CombatantType` and minimal base type abstraction.

### Character / monster integration
- `cogs5e/initiative/combatant.py`
  - `PlayerCombatant` links to `Character`; `MonsterCombatant.from_monster` snapshots monster data.
- `cogs5e/models/character.py`
  - Character persistence and commit path used by combat finalization.
- `gamedata/monster.py`, `gamedata/action.py`, `gamedata/spell.py`
  - Data entities feeding automation.

### Automation / scripting relevant to combat
- `cogs5e/models/sheet/attack.py`
  - Attack as wrapper around an automation script.
- `cogs5e/models/automation/*`
  - Declarative effect graph execution model with typed result tree.
- `aliasing/evaluators.py`, `aliasing/api/statblock.py`, `aliasing/api/combat.py`
  - Expression evaluation and statblock/combat API used inside automation expressions.

### Output / narration / formatting
- `cogs5e/models/embeds.py`
  - Embed helpers used by execution endpoints.
- `cogs5e/models/automation/runtime.py`
  - Structured output queueing (`meta`, fields, footer, PM queue).
- `cogs5e/initiative/utils.py`
  - Turn/status string formatting and interaction component wiring.

### Persistence related to combat
- `cogs5e/initiative/combat.py`
  - `mdb.combats` upsert, delete, cache, and serialization boundary.
  - Also commits nested player-character state during combat commit.
- `cogs5e/initiative/upenn_nlp.py`
  - NLP recording state in Redis keys and commit hooks (not rules-state authoritative).

### Tests relevant to combat reliability
- `tests/e2e/initiative_mixed_test.py`
  - Cross-context behavior matrix (out-of-combat vs in-combat, caster in/out of initiative) with state assertions.
- `tests/gamedata/actions_test.py`, `tests/gamedata/monsters_test.py`, `tests/gamedata/spells_test.py`
  - Large-scale simulation of automation in/out of combat, with stringification sanity checks.
- `tests/gamedata/simulation_utils.py`
  - Recursive test harness that executes granted attacks/buttons from effects.
- `tests/gamedata/conftest.py`
  - Test strictness monkey patches (fail on effect warnings; controlled resource/entitlement behavior).
- `tests/unit/init_names_test.py`
  - Focused deterministic tests for combatant naming and count parsing.

## 2) Most Relevant Modules and Classification for Golden Goat

Legend: `DIRECTLY WRAPPABLE IN THEORY` | `PATTERN REUSABLE` | `TEST/DESIGN REFERENCE ONLY` | `NOT A FIT`

### `cogs5e/initiative/combat.py` - PATTERN REUSABLE
- What it does: aggregate combat state, turn pointer movement, persistence, summary.
- Why useful: clear aggregate boundary and transition methods map well to deterministic orchestrator design.
- Risk introduced: currently mixed with Discord context + async DB + cache side effects.
- Near-term reliability value: high if re-implemented as pure state transition service + explicit repository.

### `cogs5e/initiative/combatant.py` - PATTERN REUSABLE
- What it does: combatant hierarchy, effect-aware derived stats, effect lifecycle hooks.
- Why useful: strong example of compositional derived state (`base + effect overlays`).
- Risk introduced: coupling to character model and mutable object graph.
- Near-term reliability value: high for state model design; medium for direct adoption due coupling.

### `cogs5e/models/automation/results.py` - DIRECTLY WRAPPABLE IN THEORY
- What it does: typed, serializable result tree for effect execution (`AttackResult`, `DamageResult`, etc.).
- Why useful: excellent contract shape for deterministic engine outputs and audit trails.
- Risk introduced: references Avrae effect classes in some result fields (`IEffectResult`).
- Near-term reliability value: very high; easy to mirror with Golden Goat-native dataclasses/schemas.

### `cogs5e/models/automation/effects/target.py` - PATTERN REUSABLE
- What it does: deterministic target iteration semantics with per-iteration result nodes.
- Why useful: directly supports deterministic replay/explainability for multi-target actions.
- Risk introduced: assumes mutable runtime context and embed-oriented side effects.
- Near-term reliability value: high.

### `cogs5e/models/automation/effects/attack.py` + `damage.py` - PATTERN REUSABLE
- What they do: to-hit/crit/advantage, damage transforms, resistances, and HP mutation.
- Why useful: demonstrates explicit branch points and metadata capture for combat events.
- Risk introduced: random roll execution is in-line; non-deterministic unless RNG and roll expression evaluation are fully controlled.
- Near-term reliability value: medium-high as spec reference, not code integration.

### `cogs5e/models/automation/effects/ieffect.py` + `cogs5e/initiative/effects/effect.py` + `passive.py` - PATTERN REUSABLE
- What they do: timed effects/conditions with concentration, stacking, parent-child relationships, and stat modifiers.
- Why useful: rich but structured condition/effect model with clear schema fields.
- Risk introduced: high complexity and interaction explosion.
- Near-term reliability value: medium now, high later; adopt subset first.

### `cogs5e/utils/targetutils.py` - PATTERN REUSABLE
- What it does: combat-aware target normalization and context association.
- Why useful: aligns with parser->validator->orchestrator boundary concerns.
- Risk introduced: currently tied to Discord selection UX.
- Near-term reliability value: high for target contract and resolver layering.

### `cogs5e/utils/actionutils.py` - PATTERN REUSABLE
- What it does: orchestrates action execution, commit timing, and output packaging.
- Why useful: demonstrates single execution funnel (`run_automation`) and commit policy.
- Risk introduced: embed/UI and entitlement dependencies mixed in.
- Near-term reliability value: medium-high when split into pure orchestration vs adapters.

### `cogs5e/sheetManager.py` - TEST/DESIGN REFERENCE ONLY
- What it does: command surface for actions/attacks/imports with validation.
- Why useful: import normalization/validation pattern (`automation_common.validation` + pydantic) is relevant.
- Risk introduced: heavy Discord command and sheet workflow coupling.
- Near-term reliability value: medium as a validation workflow reference.

### `tests/gamedata/simulation_utils.py` + `tests/gamedata/actions_test.py` + `tests/gamedata/monsters_test.py` - TEST/DESIGN REFERENCE ONLY
- What they do: simulation-style execution tests over broad compendium actions with recursive effect execution.
- Why useful: closest match to Golden Goat reliability goals.
- Risk introduced: dependent on Avrae effect model and fixtures.
- Near-term reliability value: very high as testing strategy template.

### `cogs5e/initiative/cog.py` and `buttons.py` - NOT A FIT
- What they do: Discord command+interaction adapter layer.
- Why not useful now: Golden Goat is Flask + server-rendered HTML + polling UI.
- Risk introduced: architectural drift toward chat-bot interaction model.
- Near-term reliability value: low.

### `cogs5e/initiative/upenn_nlp.py` - NOT A FIT
- What it does: NLP data recording and session state.
- Why not useful: Golden Goat uses LLM narration as non-authoritative bridge and needs strict rules/state isolation.
- Risk introduced: unnecessary privacy/compliance/complexity surface.
- Near-term reliability value: none.

## 3) Static-Inspection Confidence Notes
- High confidence: combat aggregate boundaries, effect/result schema, turn progression mechanics, simulation test style.
- Medium confidence: operational behavior under production load and race conditions around async commit/update flows.
- Unclear from static inspection: full runtime performance hotspots, all edge-case interactions among nested/stacking effects at scale.
