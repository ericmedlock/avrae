# Avrae -> Golden Goat Reuse Matrix

License note: matrix is concept-level reuse guidance; do not copy GPL implementation code.

| Module / Area | Purpose | Fit for Golden Goat | Reuse Type | Near-term Value | Main Risk | Recommendation |
|---|---|---|---|---|---|---|
| `cogs5e/models/automation/results.py` | Typed execution/result tree | High | DIRECTLY WRAPPABLE IN THEORY | Very High | Minor coupling to Avrae types (`IEffectResult`) | Recreate as Golden Goat-native immutable schemas immediately |
| `cogs5e/initiative/combat.py` | Combat aggregate, turn state, persistence boundary | High | PATTERN REUSABLE | Very High | Discord/DB/cache concerns mixed into domain object | Re-implement as pure state aggregate + repository adapter |
| `cogs5e/initiative/combatant.py` | Combatant model with effect overlays | High | PATTERN REUSABLE | High | Mutable graph + character coupling complexity | Rebuild minimal combatant core first; add overlays incrementally |
| `cogs5e/models/automation/effects/target.py` | Target iteration semantics and result partitioning | High | PATTERN REUSABLE | High | Runtime/context coupling | Lift selector + iteration contract into orchestrator layer |
| `cogs5e/models/automation/effects/attack.py` | Hit/crit/advantage branching | Medium-High | PATTERN REUSABLE | High | Embedded RNG and args side effects | Re-implement with seeded RNG + explicit rule inputs |
| `cogs5e/models/automation/effects/damage.py` | Damage roll transforms + resistance application + HP mutation | Medium-High | PATTERN REUSABLE | High | Expression engine complexity, crit-mode combinatorics | Start with reduced deterministic subset and golden tests |
| `cogs5e/initiative/effects/passive.py` | Passive effect schema for modifiers | High | PATTERN REUSABLE | Medium-High | Large modifier surface area | Adopt schema style; start with 5-8 modifiers only |
| `cogs5e/models/automation/effects/ieffect.py` | Effect application with concentration/stacking/parenting | Medium | PATTERN REUSABLE | Medium | High interaction complexity | Implement concentration + duration first; defer parent/child buttons |
| `cogs5e/utils/targetutils.py` | Combat-aware target resolution | Medium-High | PATTERN REUSABLE | High | UI-selection assumptions | Use as boundary design between parser/validator and engine |
| `cogs5e/utils/actionutils.py` | Unified run path + commit policy | Medium-High | PATTERN REUSABLE | High | Presentation concerns bundled with execution | Split into orchestration service + output adapter |
| `cogs5e/sheetManager.py` (`attack_import`) | Input normalization and validation of attacks | Medium | TEST/DESIGN REFERENCE ONLY | Medium | Command-layer coupling | Reuse validation strategy pattern, not command implementation |
| `tests/gamedata/actions_test.py` | Broad automation simulation checks | High | TEST/DESIGN REFERENCE ONLY | Very High | Depends on Avrae fixtures/data shape | Replicate simulation-style contract tests in Golden Goat |
| `tests/gamedata/simulation_utils.py` | Recursive execution of granted actions/effects | High | TEST/DESIGN REFERENCE ONLY | Very High | Assumes Avrae effect APIs | Build equivalent recursive harness for deterministic action trees |
| `tests/e2e/initiative_mixed_test.py` | Cross-context behavior matrix for attack/cast/state persistence | High | TEST/DESIGN REFERENCE ONLY | High | Discord-specific transport | Port scenario matrix idea to Flask + Playwright + pytest |
| `cogs5e/initiative/cog.py` | Discord initiative command/controller surface | Low | NOT A FIT | Low | Architecture mismatch with Flask polling UI | Do not mirror command architecture |
| `cogs5e/initiative/buttons.py` | Discord interaction button runtime | Low | NOT A FIT | Low | Hard Discord coupling | Avoid for now |
| `cogs5e/initiative/upenn_nlp.py` | Combat NLP recording subsystem | Very Low | NOT A FIT | None | Compliance + complexity + irrelevant to deterministic rules | Exclude entirely |
