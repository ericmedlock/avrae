# Avrae Testing Patterns for Combat/Action Reliability

Scope: test strategies observable in Avrae repository for combat/action execution.

## 1) Data-Driven Simulation Across Action Catalogs
- Evidence:
  - `tests/gamedata/actions_test.py`
  - `tests/gamedata/spells_test.py`
  - `tests/gamedata/monsters_test.py`
  - `tests/gamedata/conftest.py` fixtures (`action`, `spell`, `monster_attack`)
- Pattern:
  - Parameterized tests iterate over many content entries and run their automation end-to-end.
- Reliability value:
  - High breadth coverage catches edge combinations and malformed content payloads early.

## 2) Recursive Execution of Granted Interactions
- Evidence:
  - `tests/gamedata/simulation_utils.py` (`run_automation` + recursive traversal of `IEffectResult`)
- Pattern:
  - Test harness recursively executes attacks/buttons granted by effects, not just root automation.
- Reliability value:
  - Validates nested/secondary execution chains that are common sources of hidden bugs.

## 3) In-Combat vs Out-of-Combat Matrix Testing
- Evidence:
  - `tests/e2e/initiative_mixed_test.py`
  - `tests/gamedata/*_test.py` in-combat and out-of-combat variants
- Pattern:
  - Same logical operation is tested under multiple state contexts (not in initiative, in initiative with caster absent/present).
- Reliability value:
  - Ensures state mutation/persistence semantics remain correct across context boundaries.

## 4) Structured Output Contract Assertions
- Evidence:
  - `tests/utils.py` regex patterns (`ATTACK_PATTERN`, `SAVE_PATTERN`, `DAMAGE_PATTERN`)
  - e2e embed assertions in `tests/e2e/initiative_mixed_test.py`
- Pattern:
  - Assertions validate output structure/fields and not only simple success flags.
- Reliability value:
  - Guards against regressions in user-facing combat explanations and metadata completeness.

## 5) State Verification After Execution
- Evidence:
  - `tests/e2e/initiative_mixed_test.py` (HP decreases after attacks/casts)
  - Combatant and character HP synchronization checks in self-target tests
- Pattern:
  - Tests assert concrete state deltas after action resolution.
- Reliability value:
  - Validates that side effects happened correctly, not just that messages were emitted.

## 6) Serialization and JSON-Safety of Outcomes
- Evidence:
  - `tests/gamedata/simulation_utils.py` serializes automation results to dict and JSON.
- Pattern:
  - Outcome trees must be dict-serializable and JSON-serializable.
- Reliability value:
  - Enforces robust contracts for downstream storage, telemetry, or replay tooling.

## 7) Strictness via Monkey-Patching in Tests
- Evidence:
  - `tests/gamedata/conftest.py` patches `Effect.run_children` to fail on warnings-as-errors.
  - Additional patching for entitlement and resource behavior stabilization in test environment.
- Pattern:
  - Tightens failure semantics and isolates tests from external service/resource variability.
- Reliability value:
  - Improves signal-to-noise and exposes latent execution issues that might otherwise be silently logged.

## 8) Focused Unit Tests for Small Deterministic Utilities
- Evidence:
  - `tests/unit/init_names_test.py`
- Pattern:
  - Small deterministic helper functions/classes (e.g., count parsing, name collision logic) get direct unit coverage.
- Reliability value:
  - Prevents regression in foundational mechanics that feed higher-level combat flows.

## 9) Separation of Scenario E2E vs Rule Simulation Tests
- Evidence:
  - E2E command/Discord behavior in `tests/e2e/*`
  - Runtime rule simulation in `tests/gamedata/*`
- Pattern:
  - Distinct layers of tests for transport/UI behavior and domain execution behavior.
- Reliability value:
  - Makes failures easier to localize and supports targeted regression prevention.

## Practical Testing Ideas Extracted (Conceptual)
- Use parameterized catalog simulation to stress broad rules content.
- Build recursive result-tree traversal tests for nested effect chains.
- Maintain context matrix tests for stateful systems (in/out combat, actor present/absent).
- Enforce machine-readable outcome contracts (`to_dict`/JSON) as test invariants.
- Add strict test modes that treat runtime warnings as failures.

## UNCLEAR FROM STATIC INSPECTION
- Exact test flakiness rate and runtime stability under CI parallelization.
- Whether random seeds are explicitly fixed globally for all simulation tests.
