# Avrae Core Combat Contracts (Static Extraction)

Scope: contracts inferred from combat/automation modules; explicitly marked where inferred.
License note: treat as design/spec patterns to re-implement.

## Contract: Combatant

Primary sources:
- `cogs5e/initiative/combatant.py`
- `cogs5e/initiative/types.py`

### Explicit fields
- Identity/ownership: `id`, `name`, `controller_id`, `type`
- Initiative placement: `init`, `index`, `group_id`
- Visibility: `private`
- Core mutable resources: `hp`, `temp_hp`, `max_hp`, `ac`
- Combat links: `combat`, `effects[]`
- Statblock payload: stats/skills/saves/resistances/attacks/spellbook (varies by subtype)

### Explicit behaviors
- Effect lifecycle: `add_effect`, `remove_effect`, `remove_all_effects`, `active_effects(...)`
- Turn hooks: `on_turn(num_turns)`, `on_remove()`
- Derived defensive values: AC/HP/resistance overlays from active effects
- Serialization: `to_dict`, subtype-specific `from_dict`

### Inferred contract constraints
- Combatant IDs are unique within a combat.
- `index` is authoritative for turn pointer mapping after sorting.
- Mutations to HP/AC/resistances are expected to be reflected in serialization for persistence.

## Contract: Attack

Primary sources:
- `cogs5e/models/sheet/attack.py`
- `cogs5e/models/automation/effects/attack.py`

### Explicit fields
- Metadata: `name`, `verb`, `proper`, `criton`, `phrase`, `thumb`, `extra_crit_damage`, `activation_type`
- Executable payload: `automation` (effect graph)

### Explicit behaviors
- Serialization with versioning (`_v`, old/v1 migration paths).
- Runtime execution is delegated through automation runner.
- Optional attack-level defaults injected into args before run.

### Inferred contract constraints
- Attack contract is effectively "named wrapper around executable automation" rather than a flat to-hit/damage struct.
- Deterministic replay depends on external control of dice and arg inputs.

## Contract: Target

Primary sources:
- `cogs5e/models/automation/effects/target.py`
- `cogs5e/models/automation/runtime.py`
- `cogs5e/utils/targetutils.py`

### Explicit fields/shape
- Runtime target may be one of: statblock/combatant object, string label, or `None`.
- Target selectors in automation: `all`, `each`, `self`, `parent`, `children`, numeric index.

### Explicit behaviors
- Per-target execution creates `TargetIteration` results with:
  - `target_type`, `is_simple`, `target_id`, `target_index`, `target_iteration`, `results[]`
- Supports repeated rolls/iterations via `-rr` with capped iteration count.
- Supports target sorting modes (`hp_asc`, `hp_desc`).

### Inferred contract constraints
- Stable target ordering materially affects deterministic outcomes for multi-target actions.
- "Simple" targets are display-only/non-stateful from combat perspective.

## Contract: Turn / Initiative

Primary source:
- `cogs5e/initiative/combat.py`

### Explicit state
- `round_num`, `turn_num`, `current_index`, `combatants[]` sorted by initiative.

### Explicit behaviors
- `advance_turn()` returns `(changed_round, messages[])` and triggers `combatant.on_turn()` on all combatants.
- `rewind_turn()`, `goto_turn(...)`, `skip_rounds(...)`, `end_round()` provide non-linear control.
- Optional dynamic re-roll each round (`options.dynamic`).

### Inferred contract constraints
- `current_index` + sorted combatant list is the canonical turn pointer.
- Turn advancement is stateful and side-effectful (effect ticking + optional rerolls).

## Contract: Effect / Condition (Initiative Effect)

Primary sources:
- `cogs5e/initiative/effects/effect.py`
- `cogs5e/initiative/effects/passive.py`
- `cogs5e/models/automation/effects/ieffect.py`

### Explicit fields
- Identity: `id`, `name`
- Passive modifiers: `effects` (`InitPassiveEffect` schema)
- Granted interactions: `attacks[]`, `buttons[]`
- Duration model: `duration`, `end_round`, `end_on_turn_end`, `tick_on_combatant_id`
- Relationships: `parent`, `children[]`
- Concentration: `concentration`
- Display text: `desc`

### Explicit behaviors
- `remaining` ticks computed from round/index and tick mode.
- Parent/child linking with references to combatant/effect IDs.
- Concentration conflicts remove prior concentration effects on add.

### Inferred contract constraints
- Effect graph can cascade; removing parents may impact children.
- Passive effect fields are sparse; absent keys imply no modifier.

## Contract: Action Execution

Primary sources:
- `cogs5e/utils/actionutils.py`
- `cogs5e/models/automation/__init__.py`
- `cogs5e/models/automation/runtime.py`

### Explicit pipeline
1. Select action/attack
2. Build execution context (`AutomationContext`)
3. Preflight effects
4. Run effect graph in order
5. Build output payload (embed queues)
6. Commit state (`combat.final` and/or caster commit)

### Explicit execution context elements
- Inputs: caster, targets, args, combat, spell/overrides, flags controlling ieffect applicability.
- Runtime metavars: `caster`, `targets`, `target`, `lastAttackDidHit`, `lastDamage`, etc.
- Output channels: meta/field/footer queues and PM queue.

### Inferred contract constraints
- Side effects and presentation are co-executed in same pass.
- Commit semantics depend on runtime flags and combat membership.

## Contract: Result / State Update

Primary sources:
- `cogs5e/models/automation/results.py`
- `cogs5e/models/automation/effects/*`

### Explicit result model
- Root: `AutomationResult(children, is_spell, caster_needs_commit)`
- Typed nodes: `TargetResult`, `AttackResult`, `SaveResult`, `DamageResult`, `IEffectResult`, etc.
- All nodes are dataclasses with recursive `to_dict` support.

### Explicit state update triggers
- Damage effect mutates target HP/temp HP.
- IEffect addition mutates combatant effect list and possibly concentration state.
- Commit after run persists combat/caster depending on context.

### Inferred contract constraints
- Result tree is both execution trace and machine-readable post-state event log.
- Deterministic auditability is feasible if RNG and ordering are externally controlled.

## Contract Gaps / Unclear Areas
- Unclear from static inspection: full ordering guarantees under concurrent command execution.
- Unclear from static inspection: whether any effects rely on nondeterministic external services during normal run paths.
