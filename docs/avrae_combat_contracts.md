# Avrae Core Combat Contracts

Scope: contracts extracted from Avrae combat/action execution code.
Method: static inspection only.

## Contract: Combatant

Primary sources:
- `cogs5e/initiative/combatant.py`
- `cogs5e/initiative/types.py`

### Explicit fields
- Identity and ownership:
  - `id`, `name`, `controller_id`, `type`
- Initiative placement:
  - `init`, `index`, `group_id`
- Visibility:
  - `private`
- Resources and defenses:
  - `hp`, `temp_hp`, `max_hp`, `ac`, `resistances`
- Effect linkage:
  - `effects[]`
- Combat linkage:
  - `combat`

### Explicit behavior contract
- `add_effect`, `remove_effect`, `remove_all_effects`, `active_effects(mapper, reducer, default)`
- `on_turn(num_turns)` and `on_remove()` lifecycle hooks
- Serialization contract via `to_dict` and subtype `from_dict`

### INFERRED FROM CODE
- Combatant IDs are intended as stable references in result/effect contracts.
- Derived combatant values are layered from base values + active effects.

## Contract: Attack

Primary sources:
- `cogs5e/models/sheet/attack.py`
- `cogs5e/models/automation/effects/attack.py`

### Explicit fields
- `name`
- `automation` (effect graph payload)
- Optional metadata: `verb`, `proper`, `criton`, `phrase`, `thumb`, `extra_crit_damage`, `activation_type`

### Explicit behavior contract
- `Attack` is a wrapper around `Automation` execution.
- Versioned serialization supports migration (`from_old`, `from_v1`, current `_v:2`).
- Runtime path uses `run_attack` -> `run_automation` -> `automation.run`.

### INFERRED FROM CODE
- The authoritative executable contract for an attack is its automation graph, not a fixed to-hit/damage tuple.

## Contract: Action

Primary sources:
- `cogs5e/models/sheet/action.py`
- `cogs5e/utils/actionutils.py`

### Explicit fields
- `name`, `uid`, `id`, `type_id`, `activation_type`, `snippet`

### Explicit behavior contract
- `gamedata` lookup by `uid` resolves to optional automation.
- `run_action` validates entitlement and runs automation when available.
- If no automation exists, execution degrades to descriptive output.

### INFERRED FROM CODE
- Action contract is partially externalized through compendium lookup (`uid` indirection).

## Contract: Target

Primary sources:
- `cogs5e/utils/targetutils.py`
- `cogs5e/models/automation/effects/target.py`
- `cogs5e/models/automation/runtime.py`

### Explicit forms
- Target input may be:
  - combat statblock/combatant
  - string label
  - `None`
- Target selectors supported by `Target` effect:
  - `all`, `each`, `self`, `parent`, `children`, integer index

### Explicit behavior contract
- Target resolution in command layer produces `(caster, targets, combat)`.
- Target iteration produces `TargetIteration` result nodes with:
  - `target_type`, `is_simple`, `target_id`, `target_index`, `target_iteration`, `results`

### INFERRED FROM CODE
- Stable target ordering is materially important to deterministic outcome reproducibility.

## Contract: Turn / Initiative

Primary source:
- `cogs5e/initiative/combat.py`

### Explicit state
- `combatants[]`, `round_num`, `turn_num`, `current_index`, `options`

### Explicit behavior contract
- Turn movement methods:
  - `advance_turn() -> (changed_round: bool, messages: list[str])`
  - `rewind_turn()`, `goto_turn(...)`, `skip_rounds(...)`, `end_round()`
- Ordering contract:
  - `sort_combatants()` sorts by `(init, init_skill)` descending and rewrites indices.

### INFERRED FROM CODE
- `current_index` + sorted combatant array is the active-turn source of truth.

## Contract: Effect / Condition

Primary sources:
- `cogs5e/initiative/effects/effect.py`
- `cogs5e/initiative/effects/passive.py`
- `cogs5e/models/automation/effects/ieffect.py`
- `cogs5e/models/automation/effects/condition.py`

### Explicit effect fields
- Identity: `id`, `name`
- Passive effect payload: `effects` (`InitPassiveEffect`)
- Interactions granted: `attacks[]`, `buttons[]`
- Duration: `duration`, `end_round`, `end_on_turn_end`, `tick_on_combatant_id`
- Relationships: `parent`, `children[]`
- Concentration: `concentration`
- Description: `desc`

### Explicit effect behavior contract
- `InitiativeEffect.new(...)` computes end-round semantics.
- `Combatant.add_effect(...)` enforces concentration conflict behavior.
- `Condition` effect branches execution to `onTrue` / `onFalse` paths.

### INFERRED FROM CODE
- Parent/child effect relationships form a directed effect graph used by later interactions.

## Contract: Result / Outcome

Primary source:
- `cogs5e/models/automation/results.py`

### Explicit contract
- Root node:
  - `AutomationResult(children, is_spell, caster_needs_commit)`
- Child node types include:
  - `TargetResult`, `AttackResult`, `SaveResult`, `DamageResult`, `IEffectResult`, `ConditionResult`, etc.
- All results support recursive serialization via `to_dict()`.

### INFERRED FROM CODE
- Result tree acts as the canonical execution trace payload for downstream logging/testing/integration.

## Contract: Persistence Boundary

Primary sources:
- `cogs5e/utils/actionutils.py`
- `cogs5e/initiative/combat.py`

### Explicit behavior contract
- Post-run commit policy in `run_automation`:
  - If combat exists: call `combat.final(ctx)`.
  - Else may commit caster depending on `result.caster_needs_commit`/override flags.
- `Combat.final` performs async summary update and combat commit (and optional NLP hook).

### INFERRED FROM CODE
- Execution and persistence are orchestrated in one path, rather than decoupled transactional layers.

## UNCLEAR FROM STATIC INSPECTION
- Strong ordering guarantees for concurrent executions in a single combat channel.
- Full guarantees around idempotency/retry behavior if commit and output delivery diverge due runtime failures.
