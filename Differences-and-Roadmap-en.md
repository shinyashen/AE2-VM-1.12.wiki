[中文](Differences-and-Roadmap) | English

# Differences & roadmap

## Deliberate deviations from upstream (evaluated, intentional)

| Item | Reason |
|---|---|
| Thunderbolt-Core runtime routing layer | Only exists on NeoForge 1.21.1 — no 1.12 build, cannot run. Upstream borrows it as a "registered engine" to route calculation requests; this port's root-node replacement natively achieves the same hookup. Note: Thunderbolt's **pure-Java planner library is unaffected** — it is vendored into the test sourceset as the differential baseline (see [Testing](Testing-en)) |
| Async API shape | Upstream exposes `CompletableFuture<ICraftingPlan>`; the 1.12 job model is a synchronous Future, so this port exposes a synchronous `calculate` (functionally equivalent, different shape). Upstream's documented third-party API surface is aligned: `isLoaded()`, `calculateSync()` (named alias of the synchronous calculate), and `AE2VMCraftingRegistry` all exist |
| Batch remainder consumers | `getBatchRemainder()` is exposed (the remainder of requests beyond Long.MAX_VALUE), but 1.12 has no upstream Thunderbolt/ECO-style follow-up consumer |
| Cloth Config UI | Replaced with Forge Config |
| blocked-mods crash logic | An upstream anti-specific-mod feature with no 1.12 counterpart |
| `ae2lt-recipes/` benchmark recipe JSON | 1.21 semantic assets, not directly reusable |
| rv4 adaptation line / 26.1.2 port line | Different platforms (1.10.2-forge / non-MC); this project develops directly on AE2UEL |
| GTL-specific mixins (virtual circuits / reserve locks) | No GTLCore on 1.12; dead-cycle pre-pruning natively implements the equivalent capability (modeled on GTL CYCLE-AWARE; upstream mainline has included it since v1.13.12) |

## Semantic gap (GAP) status: all fixed

| Gap | Problem | Fix |
|---|---|---|
| GAP-1 | "Plan missing → restock → recalculate" replayed stale shortfalls | shortfallRetryable: a shortfall key that becomes satisfiable under new stock is genuinely re-executed |
| GAP-2 | Fuzzy slot with no exact-variant stock but craftable substitute variants reported missing | resolver T2.5: after T1 fails, walk the fuzzy group for a craftable substitute variant and return its pattern |
| GAP-3 | Stale caches after pattern-set changes produced wrong plans | Version gating (PATTERN_SET_VERSION + grid identity fingerprint) plus CALL-slot execution-time validation (root excluded) as double insurance |
| GAP-4 | Net-amplifying mutual rings (the gaia family) scheduled dissolve-only, stalling the CPU on missing inputs | The ring solver: algebraic folding + a two-pass gate + the material-closure adoption gate; family coverage includes byproduct intermediates, external inputs, byproduct-rooted orders and coupled rings (see [Features](Features-en#amplifying-crafting-rings-net-growing-loops)) |

## Future plans

- No active engine-side work (the ring-solver family has landed; the capability face and performance are both closed — see the [performance page](Performance-en));
- Future versions evolve with issue reports and upstream features.

## Documentation

- CHANGELOG.md is maintained from v1.0.0 (release notes read it automatically);
- This wiki is Chinese-primary with English counterparts; the latest benchmarks are synced to the [performance page](Performance-en) automatically on each release.
