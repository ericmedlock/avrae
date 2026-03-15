# Avrae Action/Attack Execution Map

Scope: action/attack execution architecture only.
Method: static inspection only.

## Layer Legend
- Domain logic: combat rules/state transitions/effect execution.
- Infrastructure/adapters: Discord context, DB, entitlements, member lookup, NLP hooks.
- Presentation/output: embed text fields, message titles/footers, PM text formatting.

## End-to-End Trace (Action/Attack)

### Stage 1: Command/Action Entry
- Files:
  - `cogs5e/sheetManager.py`
- Classes/Functions:
  - `SheetManager.action(...)`
- Purpose:
  - Entry point for `!a` / `!attack` command path.
- Inputs:
  - Discord command context (`ctx`), action/attack name (`atk_name`), user args string.
- Outputs:
  - Calls execution pipeline and sends a Discord embed.
- Side effects:
  - Discord message send/delete, optional gamelog send.
- Layer classification:
  - Infrastructure/adapters + presentation orchestration.

### Stage 2: Argument Expansion and Parsing
- Files:
  - `cogs5e/sheetManager.py`
  - `aliasing/helpers.py` (used via call site)
  - `utils/argparser.py` (used via call site)
- Classes/Functions:
  - `SheetManager.new_arg_stuff(...)`
- Purpose:
  - Expands snippets and converts argument string to `ParsedArguments`.
- Inputs:
  - Raw args, character, context.
- Outputs:
  - Parsed argument object.
- Side effects:
  - May read alias/snippet context; no direct state mutation in this method.
- Layer classification:
  - Adapter boundary (parser setup).

### Stage 3: Caster and Target Resolution
- Files:
  - `cogs5e/utils/targetutils.py`
- Classes/Functions:
  - `maybe_combat(...)`
  - `maybe_combat_caster(...)`
  - `definitely_combat(...)`
- Purpose:
  - Resolve whether execution is in combat context, map character->combatant when applicable, resolve targets.
- Inputs:
  - Context, current caster, parsed args (`-t` targets), optional combat.
- Outputs:
  - Tuple `(caster, targets, combat)` where targets are combatants or plain strings.
- Side effects:
  - Reads combat from context/DB-backed services.
  - Mutates arg context per target (`args.add_context(...)`).
  - Stores NLP references on context (`ctx.nlp_caster`, `ctx.nlp_targets`).
- Layer classification:
  - Infrastructure/adapters with domain-aware target mapping.

### Stage 4: Action/Attack Lookup and Resolution
- Files:
  - `cogs5e/utils/actionutils.py`
  - `cogs5e/models/sheet/attack.py`
  - `cogs5e/models/sheet/action.py`
- Classes/Functions:
  - `select_action(...)`
- Purpose:
  - Resolve user-supplied action name to either `Attack` or `Action` object.
- Inputs:
  - Name query, attack list, action list.
- Outputs:
  - Selected `Attack` or `Action`.
- Side effects:
  - Interactive selection via context when ambiguous.
- Layer classification:
  - Adapter logic around domain objects.

### Stage 5A: Attack Wrapper Execution Setup
- Files:
  - `cogs5e/utils/actionutils.py`
- Classes/Functions:
  - `run_attack(...)`
- Purpose:
  - Build title/verb text, apply attack-level arg defaults, route into automation runner.
- Inputs:
  - `Attack`, caster, targets, parsed args, combat.
- Outputs:
  - `AutomationResult`.
- Side effects:
  - Mutates embed fields/title.
  - Applies parsed arg defaults (`args.update_nx`).
- Layer classification:
  - Presentation + adapter orchestration.

### Stage 5B: Action Wrapper Execution Setup
- Files:
  - `cogs5e/utils/actionutils.py`
- Classes/Functions:
  - `run_action(...)`
- Purpose:
  - Validate entitlement access, build title, route to automation when present.
- Inputs:
  - `Action`, caster, targets, args, combat.
- Outputs:
  - `AutomationResult` or `None` when no automation exists.
- Side effects:
  - External entitlement query (`ctx.bot.ddb.get_accessible_entities`).
  - Embed mutation.
- Layer classification:
  - Infrastructure/adapters + presentation.

### Stage 6: Unified Automation Runner
- Files:
  - `cogs5e/utils/actionutils.py`
- Classes/Functions:
  - `run_automation(...)`
- Purpose:
  - Get combat-specific execution settings, execute automation graph, perform commit policy.
- Inputs:
  - Context, embed, args, caster, automation object, targets, combat, optional overrides.
- Outputs:
  - `AutomationResult`.
- Side effects:
  - Reads server settings/DB for crit mode.
  - Calls combat NLP recorder hook if present.
  - Persists combat (`combat.final`) and/or caster commit.
- Layer classification:
  - Adapter/orchestration boundary with persistence side effects.

### Stage 7: Automation Graph Execution
- Files:
  - `cogs5e/models/automation/__init__.py`
  - `cogs5e/models/automation/runtime.py`
  - `cogs5e/models/automation/effects/__init__.py`
- Classes/Functions:
  - `Automation.run(...)`
  - `AutomationContext`
  - `Effect.run_children(...)`
- Purpose:
  - Create execution context, preflight all effects, execute effects in sequence, build structured result tree, build output queues into embed.
- Inputs:
  - Caster, targets, args, combat, overrides/spell/ieffect flags.
- Outputs:
  - `AutomationResult(children=[...], is_spell=..., caster_needs_commit=...)`.
- Side effects:
  - PM sends via Discord member lookup.
  - Embed field/footer construction.
  - Meta variable mutation throughout run.
- Layer classification:
  - Domain logic + presentation mixed in one runtime.

### Stage 8: Target Iteration and Dispatch
- Files:
  - `cogs5e/models/automation/effects/target.py`
- Classes/Functions:
  - `Target.run(...)`
  - `Target.run_all_target`, `run_indexed_target`, `run_self_target`, `run_parent_target`, `run_children_target`
- Purpose:
  - Control which targets receive child effects and in what order.
- Inputs:
  - Current target selector (`all/each/self/parent/children/int`), runtime targets.
- Outputs:
  - `TargetResult` containing `TargetIteration` nodes.
- Side effects:
  - Updates runtime current target and target-related metavars.
  - Writes per-target output lines into embed queue.
- Layer classification:
  - Primarily domain execution control, with presentation coupling.

### Stage 9: Attack Roll / Hit Logic
- Files:
  - `cogs5e/models/automation/effects/attack.py`
- Classes/Functions:
  - `Attack.run(...)`
  - `on_hit`, `on_crit`, `on_miss`
- Purpose:
  - Compute attack roll with adv/dis rules and bonuses; decide hit/miss/crit branch.
- Inputs:
  - Attack bonus expressions, args (`adv/dis/ac/crit/...`), caster/target stats/effects.
- Outputs:
  - `AttackResult` + child effect results from chosen branch.
- Side effects:
  - Rolls dice (`d20.roll`).
  - Mutates runtime metavars (`lastAttack*`).
  - Writes visible/hidden output strings.
- Layer classification:
  - Domain logic with randomness + presentation coupling.

### Stage 10: Save Resolution (when used)
- Files:
  - `cogs5e/models/automation/effects/save.py`
- Classes/Functions:
  - `Save.run(...)`
- Purpose:
  - Resolve save ability/DC/advantage and choose fail/success branch.
- Inputs:
  - Save stat config, DC chain, args and target effect modifiers.
- Outputs:
  - `SaveResult` + child results.
- Side effects:
  - Dice rolls.
  - Runtime metavars updates (`lastSave*`).
  - Output queue updates.
- Layer classification:
  - Domain logic with randomness + presentation coupling.

### Stage 11: Damage Calculation and Application
- Files:
  - `cogs5e/models/automation/effects/damage.py`
  - `cogs5e/models/automation/runtime.py`
- Classes/Functions:
  - `Damage.run(...)`
  - `AutomationTarget.damage(...)`
- Purpose:
  - Build/transform damage dice AST, apply crit rules/resistances/dtype transforms, then mutate target HP/THP.
- Inputs:
  - Damage expression, crit mode, resistances, args and effect bonuses.
- Outputs:
  - `DamageResult(damage, damage_roll, in_crit)`.
- Side effects:
  - Dice roll execution.
  - Target HP/THP mutation (`modify_hp`).
  - Footer/PM updates including concentration save reminders for combatants.
- Layer classification:
  - Core domain mutation + presentation coupling.

### Stage 12: Effect/Condition Application
- Files:
  - `cogs5e/models/automation/effects/ieffect.py`
  - `cogs5e/initiative/effects/effect.py`
  - `cogs5e/initiative/effects/passive.py`
  - `cogs5e/models/automation/effects/condition.py`
- Classes/Functions:
  - `IEffect.run(...)`
  - `InitiativeEffect.new(...)`, `Combatant.add_effect(...)`
  - `Condition.run(...)`
- Purpose:
  - Apply or remove combat effects/conditions with duration/concentration/stacking and optional parent-child references.
- Inputs:
  - Effect config, parsed expressions, target combatant, runtime context.
- Outputs:
  - `IEffectResult` / `ConditionResult`.
- Side effects:
  - Combatant effect-list mutation.
  - Potential concentration conflict removal.
  - Output queue updates.
- Layer classification:
  - Domain mutation + presentation coupling.

### Stage 13: Result Construction
- Files:
  - `cogs5e/models/automation/results.py`
- Classes/Functions:
  - `AutomationResult`, `TargetResult`, `AttackResult`, `SaveResult`, `DamageResult`, etc.
- Purpose:
  - Build typed execution outcome tree for all effects.
- Inputs:
  - Per-effect run outputs.
- Outputs:
  - Immutable dataclass result tree with `to_dict` serialization.
- Side effects:
  - None inside result dataclasses.
- Layer classification:
  - Domain contract model (pure data containers).

### Stage 14: Combat/Caster Persistence
- Files:
  - `cogs5e/utils/actionutils.py`
  - `cogs5e/initiative/combat.py`
- Classes/Functions:
  - `run_automation(...)` commit block
  - `Combat.final(...)`, `Combat.commit(...)`
- Purpose:
  - Persist post-execution state and update summary.
- Inputs:
  - Updated combat/caster state.
- Outputs:
  - DB writes and summary update tasks.
- Side effects:
  - Mongo upsert/delete.
  - Character commits for player combatants.
  - Async summary message edits.
  - Optional NLP recorder callback.
- Layer classification:
  - Infrastructure/adapters.

### Stage 15: Output Formatting and Messaging
- Files:
  - `cogs5e/models/automation/runtime.py`
  - `cogs5e/utils/actionutils.py`
  - `cogs5e/sheetManager.py`
- Classes/Functions:
  - `AutomationContext.build_embed(...)`
  - `run_attack` / `run_action` embed post-processing
  - `SheetManager.action` send + delete
- Purpose:
  - Build user-visible message payload and send via Discord.
- Inputs:
  - Runtime output queues and embed metadata.
- Outputs:
  - Sent embed and optional DMs.
- Side effects:
  - Discord API I/O.
- Layer classification:
  - Presentation + infrastructure.

## Domain vs Adapter vs Presentation Snapshot

### Primarily Domain
- `cogs5e/models/automation/effects/attack.py`
- `cogs5e/models/automation/effects/save.py`
- `cogs5e/models/automation/effects/damage.py`
- `cogs5e/models/automation/effects/target.py`
- `cogs5e/models/automation/effects/ieffect.py`
- `cogs5e/initiative/combat.py` (state transitions)
- `cogs5e/models/automation/results.py` (result contracts)

### Primarily Infrastructure/Adapters
- `cogs5e/sheetManager.py` command entry and Discord context integration
- `cogs5e/utils/targetutils.py` combat context resolution + selection
- `cogs5e/utils/actionutils.py` entitlement checks, settings lookup, commits
- `cogs5e/initiative/combat.py` DB persistence and summary edit paths

### Primarily Presentation
- `cogs5e/models/automation/runtime.py` embed/PM queue and formatting
- `cogs5e/utils/actionutils.py` title/thumbnail/fields formatting
- `cogs5e/sheetManager.py` message send/delete choreography

## UNCLEAR FROM STATIC INSPECTION
- Whether concurrent command invocations can interleave in ways that violate expected deterministic ordering for shared combat state.
- Exact runtime guarantees of context-level selection interactions under high-latency Discord responses.
