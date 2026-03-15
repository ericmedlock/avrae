# Avrae Coupling Risks for Reuse Analysis

Scope: coupling observed in action/attack and combat architecture.
These items are marked as NOT SUITABLE FOR REUSE when they are strongly platform/service coupled.

## 1) Discord Interaction and Command Coupling

### NOT SUITABLE FOR REUSE: Command-cog entry architecture
- Evidence:
  - `cogs5e/sheetManager.py` (`SheetManager.action`, command decorators)
  - `cogs5e/initiative/cog.py`
- Coupling reason:
  - Control flow is tied to Discord context objects, command framework behavior, and command lifecycle hooks.

### NOT SUITABLE FOR REUSE: Discord messaging contracts inside execution-adjacent paths
- Evidence:
  - `cogs5e/models/automation/runtime.py` (embed queue + PM sending)
  - `cogs5e/utils/actionutils.py` (title/thumbnail/field composition)
- Coupling reason:
  - Output model assumes Discord embeds and member DMs as primary delivery mechanism.

## 2) Bot Command Architecture Coupling

### NOT SUITABLE FOR REUSE: Interactive selector workflows
- Evidence:
  - `cogs5e/utils/actionutils.py` (`select_action` via `search_and_select`)
  - `cogs5e/utils/targetutils.py` (`combat.select_combatant` prompts)
- Coupling reason:
  - Resolution paths rely on interactive user prompts rather than pure request contracts.

## 3) Automation/Modding Layer Coupling

### NOT SUITABLE FOR REUSE: Expression engine dependencies in core effect execution
- Evidence:
  - `cogs5e/models/automation/runtime.py` (`parse_annostr`, `parse_intexpression`)
  - Multiple effects consume expression parsing (`attack.py`, `damage.py`, `save.py`, `ieffect.py`)
- Coupling reason:
  - Core combat behaviors depend on dynamic expression evaluation and metavar semantics, increasing complexity and execution variability.

### NOT SUITABLE FOR REUSE: Rich granted-interaction model tied to platform UI
- Evidence:
  - `cogs5e/models/automation/effects/ieffect.py` (granted attacks/buttons)
  - `cogs5e/initiative/buttons.py` (execution of granted buttons)
- Coupling reason:
  - Effect graph includes UI-triggered interactions tightly aligned to Discord button mechanics.

## 4) External Service Coupling

### NOT SUITABLE FOR REUSE: Entitlement checks in action execution path
- Evidence:
  - `cogs5e/utils/actionutils.py` (`run_action` DDB entitlement checks)
- Coupling reason:
  - Runtime action availability depends on external account/licensing service queries.

### NOT SUITABLE FOR REUSE: Optional NLP recorder hooks around combat commits
- Evidence:
  - `cogs5e/initiative/combat.py` (`final`, `nlp_recorder`)
  - `cogs5e/initiative/upenn_nlp.py`
- Coupling reason:
  - Commit path can trigger side channels unrelated to deterministic combat resolution.

## 5) Persistence Assumption Coupling

### NOT SUITABLE FOR REUSE: Aggregate object mixing domain state + persistence concerns
- Evidence:
  - `cogs5e/initiative/combat.py` contains state transitions and direct Mongo persistence (`commit`, `end`, cache).
- Coupling reason:
  - Domain model includes DB I/O and cache semantics directly, making pure state evolution harder to isolate.

### NOT SUITABLE FOR REUSE: Implicit commit behavior in orchestration layer
- Evidence:
  - `cogs5e/utils/actionutils.py` (`run_automation` commits combat/caster based on context flags)
- Coupling reason:
  - Persistence timing is embedded in execution wrapper rather than an external transaction policy.

## 6) Presentation/Domain Interleaving Risks

### NOT SUITABLE FOR REUSE: Runtime context that mixes rule state and output rendering
- Evidence:
  - `cogs5e/models/automation/runtime.py` (`AutomationContext` holds rule inputs + embed queues + PM queue)
- Coupling reason:
  - Hard to separate deterministic rule logic from formatting/messaging side effects.

### NOT SUITABLE FOR REUSE: Effect modules writing user-visible strings during rule execution
- Evidence:
  - `attack.py`, `save.py`, `damage.py`, `ieffect.py` queue text while computing outcomes.
- Coupling reason:
  - Blurs outcome computation boundaries and complicates deterministic headless execution.

## UNCLEAR FROM STATIC INSPECTION
- Exact operational impact of cache TTL and concurrent command handling on combat consistency under high throughput.
- Whether all external integrations are consistently isolated behind feature flags in production runtime paths.
