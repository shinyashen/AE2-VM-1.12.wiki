[中文](Architecture) | English

# Architecture & Design

This page covers three things: **how the VM hooks into AE2** (and why root-node replacement), **what the VM looks like inside** (bytecode and execution), and **how correctness is backstopped** (the guard system). The feature list lives in [Features](Features-en); the math lives in the [solver page](MultiPatternSolver-en).

## 1. Hook-in: root-node replacement

Upstream (1.21) intercepts requests at `CraftingService.beginCraftingCalculation` and returns its own `ICraftingPlan`. On 1.12, `CraftingCPUCluster.submitJob` only accepts the internal `CraftingJob` type (a hard instanceof), so an interception layer is impossible.

This port uses **root-node replacement** instead: `CraftingJobMixin` swaps the job's root node for a `VMRootNode` — its `request()` runs the VM, and `setJob()/getPlan()/dive()` feed the VM plan back into AE2's native job lifecycle (simulation, missing-items display and CPU execution are all reused unchanged). On VM failure the vanilla recursion tree takes over. The result is "replace the entry point, stay compatible with everything downstream", including AE2CT's display-tree dependency.

Keys accordingly changed from 1.21's `AEKey` to `IAEItemStack` type keys (equals semantics = isSameType).

## 2. Compilation: pattern → bytecode

Each pattern compiles into a straight-line bytecode program:

- **Output & record**: output key into the constant pool, DUP + RecordPattern binds the pattern reference (half of the bundle key);
- **Input rows**: each condensed input compiles to "extract stock → multiply craft count → sub-pattern call / missing report";
- **Substitute slots**: replaceable inputs compile to a FUZZY_SLOT marker plus per-variant EXTRACTs; execution picks among variants by live stock;
- **Catalyst / durability**: inputs that come back are detected once (return amount = Long.MAX_VALUE → CATALYST_SEED; a finite return compiles to an ordinary gross input on 1.12 — the AE2UEL CPU cannot re-consume worn returns, see [Differences & Roadmap](Differences-and-Roadmap-en));
- **Fluid normalization**: AE2FC packet-form inputs normalize to drop-form keys, ordinary items are size-normalized; fluid keys keep their mB amount (sub-pattern queries depend on it);
- **Batch pre-compilation**: new patterns compile immediately on grid recalculation (mixin hook), so the first request never pays compile cost.

## 3. Execution: stack machine semantics

- **Zero recursion**: instructions run in order; sub-patterns are CALL instructions, not language-level recursion; demand flows through explicit structures;
- **BigInteger**: all quantity math is unbounded — x1/x2 boundaries, 10^9 chains, long accumulations cannot overflow;
- **Fast paths**: the integer-heavy paths run on longs (0–1023 pre-allocation, powers of two, `Math.addExact/multiplyExact`) and fall back to BigInteger only on overflow — BigInteger semantics at long speed;
- **Stock-aware splitting**: every key consumes stock first and crafts the shortfall; exact and fuzzy slots split independently.

### Why a BigInteger stack? (answering a recurring question)

The remark that the BigInteger stack "only adds memory overhead" deserves a straight answer. The cost is real — so here is its actual size, followed by what it buys:

- **The cost, measured**: values 0–1023 hit a pre-allocated cache (zero allocation); values ≥ 1024 push a short-lived ~40-byte object that dies in the first GC round; the stack itself is 512 references (4 KB) per VM instance. Every plan-level counter (used/missing/emitted, pattern times, all AE2 stock reads and writes) is a primitive long — BigInteger exists only on the evaluation stack and in the algebra layer. The heaviest fixture (fib32 × 10^9) plans at a 0.44 ms hot median, so boxing is not a measurable bottleneck;
- **What it buys, first: overflow becomes visible instead of silently swallowed**. Fixed-width wraparound is silent — native AE2's crafting-tree nodes do plain long multiplication (entirely adequate at their intended scale), but on extreme inputs the wraparound raises no error and produces plausible-looking negative or corrupted counts. VM arithmetic only falls back to BigInteger on overflow, so any input yields either an exact plan or an honest disclosure — never a plausible-looking wrong number;
- **Second: the ring algebra needs exact rationals**. Conversion-ring conservation checks use fractional ratios, and the amplifying-ring least fixed point requires elimination with division — these have no safe spelling over longs, and naive long fractions overflow on intermediate products even when inputs and outputs are small;
- **Third: requests beyond long have defined semantics**. Amounts above Long.MAX_VALUE are delivered in Long.MAX_VALUE batches with the remainder carried through the batch-remainder channel, and astronomical byte costs are accounted in double — defined splitting and disclosure, not undefined behaviour;
- **A fair concession**: 1.12 storage counts are longs (AE2 drives store long), so a count beyond long never needs to be executed. BigInteger represents exactly that accounting precision — computing it accurately in order to split, disclose a shortfall, or refuse, not treating it as an executable quantity. The execution path (counters, plans) stays long end to end, which is this division of labour made explicit;
- **Alternatives considered and rejected**: pure long + saturation (the ring algebra still needs exact rationals, and batch splitting disappears), 128-bit fixed point (no JDK support, and still no division or fractions), double (inexact past 2^53, already distorted at 10^15). Conclusion: keep the current design.

## 4. The JIT bundle: capture once, replay forever

A bundle is a real execution trace captured at "1 craft" scale; any later demand of n crafts replays it scaled by n, O(1). Three design keys:

1. **Composite key (key, bytecode)**: pattern-set changes invalidate automatically; multiple patterns per output key coexist;
2. **Transitive subChoices**: a bundle records which pattern each direct sub-call resolved to at capture time, merged from child bundles; replay compares against the current resolution and re-captures on mismatch — this is what makes hot pattern edits safe;
3. **missingSubKeys**: a shortfall bundle records *which keys* were missing — the data carrier for aggregated missing reports, and the basis for the [shortfall retry](Features-en).

## 5. The guard system (correctness before speed)

| Guard | Problem it catches | Mechanism |
|---|---|---|
| Dead-cycle pre-prune | Mutually-input dead rings selecting a pattern that can never fire | Recipe exchange graph SCC: self-loops always pruned; prune only if seedless *and* externally unfed; external supply = an off-ring key's producer outputs a ring member (siblings don't count, by-product inflow does); single-candidate contention skips the analysis; runtime guard backstops |
| JIT composite key + subChoices | Replaying stale traces after pattern edits | Bytecode fingerprint in the key + pre-replay sub-call resolution comparison |
| Plan re-verification (planMatchesStock) | Cached plans stale against live stock | On hit, re-verify used-coverage and shortfall-fill; otherwise slow path |
| Version gating (PATTERN_SET_VERSION) | Whole caches stale after pattern-set changes | Grid mixin detects pattern-set identity fingerprint → AtomicLong bump → bundle & plan caches cleared together |
| CALL slot gating | Fuzzy-slot sub-call resolving to a non-craftable pattern | Execution-time check that the resolved pattern still produces the key; **root excluded** (root CALLs belong to findRootPattern) |
| Solver confirmation gate | Solver model distortion producing a worse plan | Mixed assignment adopted only after a real replay confirms strictly fewer missing |
| Shortfall retry (shortfallRetryable) | Restocked re-plans replaying stale shortfalls | A missing key satisfiable under new stock is genuinely re-executed |
| Ring adoption gate (material closure) | Ring-solver model distortion producing a bad plan | Two structural/material passes + per-member material closure re-verification; on violation the fold is abandoned and the propagation plan stays in force |

Design red lines: **no optimization may bypass a guard**. Bundle keys must be fully qualified; capture must not pollute sandbox state (claim extracts are delta-accounted and restocked on revert); solver adoption requires the confirmation gate; execution-time validation never applies to root.

## 6. The ring solver (algebraic folding of amplifying rings)

Net-amplifying mutual rings (the gaia-loop family) are scheduled by a dedicated ring solver, layered apart from demand propagation and the guard system:

1. **Detection**: Tarjan SCC over the resolver graph (including the T4 byproduct fallback — a key with exactly one any-slot producer joins the graph through it);
2. **Two passes**: a structural pass (cover excludes stock — the ring must close on its own production; net-losing cycles diverge here and are declined no matter how much stock exists), then the material pass with stock, solved from below — the least fixed point is the material-minimal plan;
3. **Folding**: the whole ring collapses into a single gross-flow bundle — emissions inserted before extractions, in-ring turnover self-consistent; startup working capital is disclosed separately;
4. **Coupling**: cross-ring coupling is always one-directional (the condensation is a DAG); consumer rings solve first and their solved net draws are written back into the producer rings' demand floors;
5. **Adoption gate**: per-member material closure re-verification; on violation the fold is abandoned and the propagation plan stays in force.

**Boundedness and design parameters** (constants at the top of `RingSolver` — deliberate choices, not arbitrary):

| Parameter | Value | Rationale |
|---|---|---|
| MAX_RING_SIZE | 64 | Member-count cap; beyond it the fold is abandoned in favor of the propagation plan. The Jacobian is O(n) per round and the seed probe O(n²) — the cap bounds worst-case solve cost, and real modpack rings are far smaller |
| MAX_ITERATIONS | 64 | Jacobian round cap. Net-gaining rings converge geometrically (a few rounds); net-losing rings necessarily diverge within the cap → declined. Both outcomes are deterministic |
| CRAFT_CAP | 10^12 | Per-pattern craft-count cap; beyond it the solve is treated as diverged and declined (a safety bound before long conversion) |
| Seed probing | O(n²) | Every pattern serves once as a forced start × ready-first continuation — a deterministic approximation of the minimal startup capital, conservative by direction (it can only over-report missing, never under-report); no claim of optimality over all firing orders |

Boundary: net-losing cycles belong to the lossy working-capital model, conversion rings to conservation checks, catalyst cycles to the seed machinery — the ring solver only folds rings that net-grow per round, and the gates keep every family in its place.

## 7. Performance structure (summary; data on the [performance page](Performance-en))

- O(patterns + edges) demand propagation; shared DAG nodes replay once;
- Plan memoization: repeated requests return in microseconds (after live-stock re-verification);
- Two-layer fuzzy-family caching: sandbox family lists keyed by item, plus the VM's composed families (substitution group ∪ NBT family);
- Solver fast path: long[] cascades + stock pre-read, BigInteger fallback on overflow.

## 8. Tests drive the design

Every guard and fix was driven by differential testing: the Thunderbolt reference suite (12 families × 3 stock modes, with 1.21 concepts encoded as real 1.12 pattern shapes) sets the capability baseline, plus purpose-built regression cases. Real semantic gaps the differential testing exposed (catalyst seed self-satisfaction, exact slots swallowing substitution groups, stock snapshots missing families, stale bundles) are all pinned by regression tests. Details on the [testing page](Testing-en).
