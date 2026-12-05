# ARTC — the complete system guide

Implementation-first reconstruction • 4 October 2026 • source revision `e883eb666b822cf8d48431dd29e30205979f6b1c`.

**Reading contract.** This guide covers all 258 tracked authored files recursively: 1,703,033 bytes of source, headers, protocol, build configuration, tests, lab scripts, documentation and retained evidence. The scan ledger records file hashes. Generated build trees, vendored dependency trees and ignored scratch runs are outside this authored-repository scope. The available Graphify map predates the final attempt manager; important relationships were verified against current source. No new application tests or benchmarks were run for this explanation. Diagram validation is a separate activity.

**Evidence labels:** **IMPLEMENTED** means source-backed behavior; **TESTED** means an existing test or retained test record; **MEASURED** refers to a particular retained run; **CONCEPTUAL EXAMPLE** uses invented numbers to explain a decision; **NOT IMPLEMENTED** identifies a boundary. Measurements from older revisions do not automatically prove the current revision has identical performance.

Diagrams are interactive standalone pages. Open a diagram for its source-linked nodes and full reading width. The HTML guide also embeds each diagram. Source links in this guide point to frozen source snapshots; each snapshot links to the same revision on GitHub.

## 1. WHAT ARTC IS — simple English

ARTC is a unary RPC router that tries to finish useful requests within their deadlines while keeping backend work bounded. It sits between a caller and three interchangeable replicas of Service A: A1, A2 and A3. A request enters, ARTC chooses a replica, that replica performs work, and one result leaves ARTC. The A replicas can optionally call a shared Service B before completing their own work.

Think of three checkout counters. One counter occasionally becomes slow. Round robin keeps sending every third customer there. ARTC can learn which counter is slow, move ordinary traffic elsewhere, limit how many customers it admits, and—only for explicitly safe operations—try a second counter when the first takes too long. If all counters depend on a broken payment terminal, changing counters cannot fix that shared bottleneck.

The repository's service is a **laboratory workload**, not a real payment or database service. [WorkRequest](sources/tests/integration/attempt_management_test.cc.html#L69) carries a request ID, work units, a payload-size scalar and an optional-dependency flag. [payload_bytes](sources/src/app/services.cc.html#L166) is validated but does not create a protobuf payload of that size. A result contains request/replica/dependency identity and backend-attempt count. The API also has a Health RPC.

| Term | Meaning here | Concrete example |
|---|---|---|
| Tail latency | Slow end of the distribution of request completion times | Most reads take 2 ms, but the slowest 1% take 150 ms |
| Straggler | A replica/attempt much slower than its peers | A2 takes 150 ms while A1/A3 take 2 ms |
| Overload | Work arrives faster than useful completion capacity | 5,000 requests/s arrive at a service capable of 1,000/s |
| Hedge | An overlapping duplicate of the still-running primary | Start A3 after A2's hedge timer fires |
| Retry | Replacement after the active attempt group has failed | A2 returns UNAVAILABLE, then try A3 |
| Adaptive concurrency | Change the allowed number of admitted logical requests using feedback | Reduce a limit from 64 to 44 after overload evidence |
| Deadline-aware admission | Reject if estimated completion cannot fit the remaining time | 5 ms remaining but estimate plus margin is 7 ms |
| Goodput | Successful responses completed within the deadline per second | 900 on-time successes/s, even if 1,200 total responses/s |
| Request amplification | Backend attempts divided by a stated logical-request denominator | 100 admitted requests create 125 attempts: 1.25× |

**Default matters:** [lab/compose.yaml](sources/lab/compose.yaml.html#L1) defaults to round robin, NON_IDEMPOTENT, one total attempt, zero retries, hedging/retries disabled. Full adaptive admission and speculative work require an explicitly selected policy and method configuration. The diagrams describe available capabilities and label optional stages.

**Trace — public API and workload.** Purpose: provide a reproducible RPC laboratory. Implementation: [proto/traffic.proto](sources/proto/traffic.proto.html#L1), [include/artc/rpc/services.h](sources/include/artc/rpc/services.h.html#L1), [src/app/services.cc](sources/src/app/services.cc.html#L1), [src/app/lab_main.cc](sources/src/app/lab_main.cc.html#L1). Symbols: [ServiceA::Execute](sources/src/app/services.cc.html#L1925), [ServiceB::Execute](sources/src/app/services.cc.html#L1973), [RouterService::Execute](sources/src/app/services.cc.html#L2093), [validate_request](sources/src/app/services.cc.html#L162). Tests: [tests/integration/rpc_services_test.cc](sources/tests/integration/rpc_services_test.cc.html#L1); request validation/startup coverage. Evidence: [artifacts/evidence/phase4/startup-config/](sources/index.html) and retained Compose runs.

## 2. MASTER ARCHITECTURE

[Open master diagram](master.html)

![master diagram](master.svg)

Read the request chain first, then the backend branch, then the feedback chain. Solid request relationships carry decisions and RPC work; feedback relationships update bounded state; evidence relationships produce artifacts. This is conceptual topology, not a packet capture or a claim that each box has its own thread.

1. The client issues `Traffic.Execute` with a deadline.
2. [RouterService](sources/tests/integration/attempt_management_test.cc.html#L275) validates it and establishes reactor ownership.
3. With a Phase 2 controller enabled, [RequestContext](sources/tests/unit/phase2_test.cc.html#L48) converts the caller budget to monotonic time. The full adaptive policy checks deadline feasibility.
4. A logical admission permit protects the request, not every individual attempt. Baselines bypass this Phase 2 gate.
5. A current immutable snapshot plus live inflight state guides selection. A [ReplicaLease](sources/tests/unit/phase2_test.cc.html#L740) accounts for the chosen attempt.
6. [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711) commits a primary, and possibly a hedge or retry under independent safety gates.
7. A selected A optionally calls B, then performs its own configured delay.
8. Exactly one logical terminal result is chosen; loser cancellation is best effort. Late callbacks still account for attempts.
9. Attempt observations update [ReplicaState](sources/tests/unit/phase2_test.cc.html#L25); a background tick computes health and AIMD changes and publishes a new snapshot.
10. Trailers, shutdown counters, load-generator files and fault/resource records explain what happened.

**Trace — orchestration.** Purpose: connect request safety, routing and bounded execution. Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1); [include/artc/control/phase2.h](sources/include/artc/control/phase2.h.html#L1); [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1). Symbols: [RouterService::Execute](sources/src/app/services.cc.html#L2093), router `State::reserve`, [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711), [Phase2Controller::tick](sources/src/control/phase2.cc.html#L607). Tests: RPC integration and attempt-management integration. Evidence: [artifacts/evidence/phase4/reproducibility/clean-checkout-validation.txt](sources/artifacts/evidence/phase4/reproducibility/clean-checkout-validation.txt.html#L1), scenario manifests and attempt summaries.

## 3. NORMAL REQUEST LIFECYCLE

[Open normal diagram](normal.html)

![normal diagram](normal.svg)

**CONCEPTUAL EXAMPLE:** an idempotent healthy read arrives with a 100 ms deadline, is admitted, selects A1, optionally calls B, and completes without speculative work.

| Stage / owner | State read and decision | State changed | Failure/rejection |
|---|---|---|---|
| [RouterService::Execute](sources/src/app/services.cc.html#L2093) | Shutdown fence; request bounds; cancellation | Allocate owned server reactor/completion state | Closed router, invalid input, caller cancellation |
| [RequestContext](sources/tests/unit/phase2_test.cc.html#L48) | Wall-clock deadline and steady-clock arrival | Establish steady deadline and request identity | Expired budget |
| [evaluate_deadline_feasibility](sources/tests/unit/phase2_test.cc.html#L108) | Snapshot service estimates plus margin | Decision only; no queue entry | Infeasible completion estimate |
| [AdmissionGate::try_acquire](sources/src/control/phase2.cc.html#L229) | Live accepting flag, limit, inflight | Increment logical inflight; return move-only permit | Closed gate or concurrency limit |
| Method policy lookup | Exact full RPC name | Copy resolved conservative/explicit policy | Invalid configuration is rejected at startup |
| `State::reserve` / selector | Current snapshot, health, live attempt inflight | Acquire [ReplicaLease](sources/tests/unit/phase2_test.cc.html#L740) | No eligible target; release permit |
| Predispatch check | Remaining time and cancellation | Mark admitted only after prerequisite checks | Deadline elapsed during router work |
| `AttemptManager::start` / dispatch fence | Policy, deadline, closure, hard bounds | Allocate attempt; increment primary/total/active counters | Deadline, cancellation or shutdown before commit |
| Backend client reactor | Static stub; propagated remaining deadline | Start unary RPC to A | Transport/status failure |
| [ServiceA::Execute](sources/src/app/services.cc.html#L1925) | Work bounds; failure injection; optional dependency | Optional B RPC, then work alarm | UNAVAILABLE, dependency failure, cancellation |
| [ServiceB::Execute](sources/src/app/services.cc.html#L1973) | Requested work/configured delay | Work alarm and response | Deadline/cancellation |
| [backend_done](sources/src/app/services.cc.html#L885) / [finish_locked](sources/src/app/services.cc.html#L832) | Status, current decision time, logical state | Select winner once; cancel timers/losers; terminal accounting | Late success may lose to expired deadline |
| Replica observation | Elapsed time, status, cancellation reason | Bounded samples, EWMA, failure/censoring state | Late observations remain safe and accounted |
| [execute_plan](sources/src/app/services.cc.html#L845) / completion state | Copied winning response and terminal plan | TryCancel losers; metadata; one [Finish](sources/tests/integration/attempt_management_test.cc.html#L119) | Delivery can still be affected by caller cancellation |
| Callback tail | Active attempt accounting and owned state | Release attempt lease; permit when terminal + no active attempts; drain callback | Shutdown waits for safe tail completion |

The primary request does not wait for the controller's next tick before returning. Attempt state updates happen directly under each replica's observation lock; the controller periodically reads those observations. There is no asynchronous observation queue.

**Trace — lifecycle.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) ([OwnedServerReactor](sources/src/app/services.cc.html#L201), `ManagerCompletionState`, [BackendReactor](sources/src/app/services.cc.html#L994), [backend_done](sources/src/app/services.cc.html#L885), [finish_locked](sources/src/app/services.cc.html#L832), [execute_plan](sources/src/app/services.cc.html#L845)); [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) ([make_request_context](sources/tests/unit/phase2_test.cc.html#L49), [AdmissionGate](sources/tests/unit/phase2_test.cc.html#L173)). Tests: [CallbackDrainWaitsThroughBackendOnDone](sources/tests/integration/attempt_management_test.cc.html#L340), [AdmissionPermitStaysHeldUntilLoserAttemptCallbackAccounts](sources/tests/integration/attempt_management_test.cc.html#L383), [LateLoserBackendCompletionCannotWinAgain](sources/tests/integration/attempt_management_test.cc.html#L1802) in [tests/integration/attempt_management_test.cc](sources/tests/integration/attempt_management_test.cc.html#L1). Evidence: primary-only healthy soak and attempt-management summaries; those validate different configurations.

## 4. DEADLINE + ADMISSION

[Open admission diagram](admission.html)

![admission diagram](admission.svg)

The caller's wall-clock deadline becomes a steady-clock deadline. Remaining budget is `max(0, steady_deadline − now)`, using saturating arithmetic. The downstream wall deadline is the smaller of the original caller deadline and current wall time plus the remaining monotonic budget. With no caller deadline, the configured default is 5 seconds; an explicit longer deadline is not capped to that default.

**Current predictor:** per eligible non-Unavailable replica, use rolling successful p95 when available, otherwise positive latency EWMA. Choose the **second-fastest** finite estimate when at least two exist; fastest if only one exists; cold fallback 1 ms if none exist. Queue prediction is **zero**. Censored hedge-loser lower bounds do not enter this deadline estimate. Recovery-state estimates can participate even though ordinary selection treats recovery specially.

Admit only when `estimated service + safety margin < remaining budget`—strict inequality. Then independently check the live concurrency gate.

| Decision | Meaning | gRPC status |
|---|---|---|
| `REJECT_DEADLINE_EXPIRED` | No remaining budget | DEADLINE_EXCEEDED |
| `REJECT_DEADLINE_INFEASIBLE` | Prediction plus margin cannot fit | DEADLINE_EXCEEDED |
| `REJECT_CONCURRENCY_LIMIT` | Logical inflight already reaches current limit | RESOURCE_EXHAUSTED |
| `REJECT_NO_HEALTHY_REPLICA` | Selector cannot reserve an eligible target | UNAVAILABLE |
| `REJECT_SHUTDOWN` / cancellation paths | Closure/cancellation wins the current fence | UNAVAILABLE or CANCELLED depending on path |

**CONCEPTUAL EXAMPLE:** 20 ms caller deadline; ARTC has spent 8 ms, leaving 12 ms. Service estimates are 4, 6 and 150 ms. Second-fastest 6 + margin 1 = 7 ms < 12 ms, so feasibility passes. If elapsed time becomes 15 ms, remaining 5 ms makes the same request infeasible. Even a feasible request is rejected when inflight is 64 and limit is 64. Reducing the limit below current inflight does not evict admitted work; new work is rejected until existing work drains.

Rejecting a doomed request preserves capacity for a later request that can finish. The gate is fail-fast: **no router admission queue is implemented**. Estimates are heuristics, not guarantees; the retained deadline comparison includes a negative goodput result.

**Trace.** Implementation: [include/artc/control/phase2.h](sources/include/artc/control/phase2.h.html#L1), [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1), [src/app/services.cc](sources/src/app/services.cc.html#L1). Symbols: [RequestContext::remaining_budget](sources/src/control/phase2.cc.html#L89), [evaluate_deadline_feasibility](sources/tests/unit/phase2_test.cc.html#L108), [AdmissionGate::try_acquire](sources/src/control/phase2.cc.html#L229). Tests: [HandlesExpiredEqualityNanosecondDefaultAndOverflow](sources/tests/unit/phase2_test.cc.html#L61), [IncludesServiceQueueAndMarginWithStrictBoundary](sources/tests/unit/phase2_test.cc.html#L98), [OneStragglerDoesNotPoisonFastReplicaEstimates](sources/tests/unit/phase2_test.cc.html#L126), [CensoredHedgeLosersDoNotChangePhase2ServiceEstimate](sources/tests/unit/phase2_test.cc.html#L153), gate move/concurrency tests in [tests/unit/phase2_test.cc](sources/tests/unit/phase2_test.cc.html#L1). Evidence: [artifacts/evidence/phase4/scenarios/deadline-feasibility-analysis.json](sources/artifacts/evidence/phase4/scenarios/deadline-feasibility-analysis.json.html#L1), `scenarios/all-replicas-slow/manifest.json`.

## 5. ADAPTIVE CONTROLLER

[Open controller diagram](controller.html)

![controller diagram](controller.svg)

[ReplicaState](sources/tests/unit/phase2_test.cc.html#L25) stores atomically readable live inflight and mutex-protected observations. Bounded storage includes 128 rolling successful latency samples, 128 current-window successes, and 128 recent censored lower bounds. Censored entries expire after 5 seconds. Counters use bounded/saturating handling.

Successful latency feeds EWMA: the first sample initializes it; later samples are capped at `max(previous × 4, previous + 100,000 μs)` before smoothing (default alpha 0.2). A failed RPC is a failure signal rather than a successful latency sample. A late OK can count as success and deadline failure while contributing no useful success. Caller/shutdown/winner-induced CANCELLED is neutral health information; unsolicited backend CANCELLED is a failure. Deadline cancellation is a timeout.

A hedge loser cancelled because its sibling succeeded provides a **lower bound** on how long it had run, not a completed latency. Recent censored p95 becomes a routing floor when at least four samples exist. It does not fabricate a successful p95 or poison failure health.

[Phase2Controller](sources/tests/unit/phase2_test.cc.html#L335) owns a periodic [std::jthread](sources/src/app/services.cc.html#L2298). Its default 100 ms tick reads bounded observations, updates health, computes a process-wide logical concurrency limit, updates the gate and publishes `shared_ptr<const ControllerSnapshot>` through an atomic release/acquire operation. A snapshot has a version. It is immutable once published, but counters across separately sampled replicas are not one global transactional instant.

**Actual AIMD:** with at least 16 samples in the control window, overload is failure fraction ≥ 0.1 **or** maximum EWMA among Healthy replicas > 50 ms (fallback to non-Unavailable replicas if no Healthy replica exists). Overload multiplies the limit by 0.7 with flooring and minimum 1. Otherwise add 2, capped at 512. Undersampled windows hold the limit. There is no utilization gate; a sufficiently sampled low-load window can increase the limit.

This keeps request reads cheap and makes publication coherent without a global controller lock on every selector read. Requests still use live inflight and the locked live admission gate for freshness. It does not prove universal controller stability.

**Slow A2:** successful latency rises; its score worsens; relative-health evidence may mark it Degraded; sparse real probes keep evidence flowing. **Recovered A2:** useful probes and healthy latency windows can restore it. Shared slowness needs absolute latency/error feedback because relative comparisons may remain approximately equal.

**Trace.** Implementation: [src/routing/selector.cc](sources/src/routing/selector.cc.html#L1) (`ReplicaState::observe`), [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) ([Phase2Controller::tick](sources/src/control/phase2.cc.html#L607), health/AIMD transitions), corresponding headers. Tests: [BoundsSamplesAndLimitsOutlierImpactOnEwma](sources/tests/unit/phase2_test.cc.html#L288), [SeparatesAttemptHealthFromLogicalGoodput](sources/tests/unit/phase2_test.cc.html#L548), [IncreasesOnlyOnControlWindowAndReducesOnOverload](sources/tests/unit/phase2_test.cc.html#L332), [SnapshotPublicationAndShutdownCanRaceWithTick](sources/tests/unit/phase2_test.cc.html#L717). Evidence: [artifacts/evidence/phase4/scenarios/oscillation/](sources/index.html), full-policy straggler, overload and recovery manifests. The oscillation record also exposes continued growth toward the cap.

## 6. ROUTING

[Open routing diagram](routing.html)

![routing diagram](routing.svg)

| Available policy | Actual primary choice | Admission/control scope |
|---|---|---|
| [round_robin](sources/src/routing/selector.cc.html#L255) | Atomic circular sequence | Baseline, no Phase 2 gate |
| [least_inflight](sources/src/routing/selector.cc.html#L267) | Minimum live attempt inflight; stable tie | Baseline |
| [ewma_latency](sources/src/routing/selector.cc.html#L290) | Cold replicas first; otherwise EWMA × (1 + inflight) | Baseline; not latency alone |
| [p2c_latency_inflight](sources/src/routing/selector.cc.html#L336) | Seeded SplitMix64 draws two distinct candidates; lower same latency/load cost; first-draw tie | Baseline |
| [artc_selector_only](sources/src/routing/selector.cc.html#L377) | Adaptive ranking and exploration | Fixed-max logical gate; no adaptive limit or feasibility |
| [adaptive_concurrency_only](sources/src/routing/selector.cc.html#L378) | Round-robin primary | Adaptive limit; no deadline feasibility |
| [artc_adaptive_no_deadline](sources/src/routing/selector.cc.html#L379) | Adaptive selection | Adaptive limit; no feasibility gate |
| [artc_adaptive](sources/src/routing/selector.cc.html#L380) | Adaptive selection | Adaptive limit and deadline feasibility |

Adaptive ranking is explicit; it is not machine learning. Define:

- `lat = max(success EWMA, recent censored p95 floor)`, with positive/cold safeguards; default cold latency is 1,000 μs.
- `best` = minimum sufficiently sampled ordinary Healthy/Degraded latency; fallback cold estimate. Unavailable and Recovering replicas are excluded from ordinary ranking.
- `L = clamp(lat / max(best, 1), 1, 16)`.
- `Load = 1 + min(live_inflight / max(snapshot_route_limit, 1), 16)`.
- `E = 1 + 4 × clamp(error_EWMA, 0, 1)`.
- `H = 1` Healthy, `2` Degraded, `4` Recovering, infinity Unavailable.
- `score = L × Load × E × H`; minimum score wins with stable replica-index ties.

Eligibility and exploration happen before ordinary score selection. Cold exploration starts at `request_id % pool_size` and seeks an ordinary eligible replica lacking sufficient successful/censored information. A bounded primary-probe sequence periodically prefers Recovering, then Degraded replicas; probes can override ranking. The default period is 16 and the initial zero sequence is not a periodic recovery probe.

Secondary hedge/retry selection is Healthy-only. A hedge excludes the primary; retries exclude previously used targets unless an explicit same-replica retry option permits fallback. Secondary selection does not advance the primary round-robin/probe cursor. Baseline duplicate configurations are rejected because speculative work requires the logical admission permit.

**Why retain baselines?** They provide comparators and ablations: is a change attributable to routing, admission or deadlines? A descriptive single-trial table cannot prove a general ranking.

**Trace.** Implementation: [src/routing/selector.cc](sources/src/routing/selector.cc.html#L1), [include/artc/routing/selector.h](sources/include/artc/routing/selector.h.html#L1), [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) ([AdaptiveSelector::select](sources/src/control/phase2.cc.html#L352), secondary selection), [src/app/services.cc](sources/src/app/services.cc.html#L1) (`State::reserve`). Tests: [tests/unit/selector_test.cc](sources/tests/unit/selector_test.cc.html#L1); [ExcludesUnavailableAndExplainsNormalizedScores](sources/tests/unit/phase2_test.cc.html#L422), [PeriodicallyExploresEveryHealthyReplica](sources/tests/unit/phase2_test.cc.html#L661), [SecondarySelectionIsHealthyOnlyAndDoesNotAdvancePrimaryProbes](sources/tests/unit/phase2_test.cc.html#L475); integration [SecondarySelectionDoesNotAdvancePrimaryRoundRobin](sources/tests/integration/attempt_management_test.cc.html#L1277). Evidence: [artifacts/evidence/phase4/benchmarks/policy-matrix-single-trial.csv](sources/artifacts/evidence/phase4/benchmarks/policy-matrix-single-trial.csv.html#L1) and corresponding policy manifests.

## 7. ATTEMPT MANAGER

[Open attempts diagram](attempts.html)

![attempts diagram](attempts.svg)

A **logical request** is the single RPC visible to the caller. A **backend attempt** is one outbound RPC to an A replica. One admitted logical request holds one permit but can create multiple attempts, each holding its own replica lease. More attempts can reduce completion latency while increasing backend load.

The central [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711) owns a fixed three-slot attempt array, terminal state, timers, policy, attempt counts and admission permit. Hard runtime caps are **three total, two active**; method and runtime configuration may reduce them. At most one hedge is allowed. Up to two retries can be permitted when no hedge uses the extra slot: P→R→R is possible, as is P+H→R. Historical wording “at most one retry” is not the final general rule.

A primary starts under the dispatch fence. A hedge timer may add one overlapping attempt. A retry waits until the active group has failed. A successful in-time attempt wins. If no success and no permitted work remains, a failure/deadline/cancellation/shutdown result wins. Permanent non-retryable failure precedence follows earliest attempt ID; an all-retryable group uses the latest failed attempt as the retry basis.

Process-wide [HedgeBudget](sources/tests/unit/phase2_test.cc.html#L567) and [RetryBudget](sources/tests/unit/phase2_test.cc.html#L586) are separate locked fractional-refill token buckets. Defaults: capacity 10, refill 1 token/s each. Tokens are consumed only at committed extra dispatch and are not refunded. For a horizon T seconds, a bucket permits at most initial capacity + refill × T extras, additionally constrained by request bounds. These limits are local to one router process.

[Open idempotency diagram](idempotency.html)

![idempotency diagram](idempotency.svg)

**Idempotency safety:** the enum has only `NonIdempotent` and `Idempotent`; there is no UNKNOWN enum state. An unknown method lookup receives the conservative default: one primary, no duplicate work. Invalid idempotency configuration fails startup. ARTC matches explicit full RPC policy entries; method names do not imply safety.

**CONCEPTUAL EXAMPLE:** reading a balance may be safely repeated if the application contract says so. Charging a card usually cannot be duplicated without an application-level idempotency mechanism. ARTC does not implement application deduplication or transactional exactly-once side effects. Merely labelling a method idempotent is a contract supplied by the operator.

**Trace.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) ([AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711), [start_attempt_locked](sources/src/app/services.cc.html#L839), [finish_locked](sources/src/app/services.cc.html#L832)); [include/artc/rpc/attempt_policy.h](sources/include/artc/rpc/attempt_policy.h.html#L1) ([MethodPolicy](sources/tests/integration/attempt_management_test.cc.html#L266), lookup, validation); [include/artc/rpc/attempt_budget.h](sources/include/artc/rpc/attempt_budget.h.html#L1). Tests: attempt-budget unit tests; [NonIdempotentUnavailableDoesNotRetryOrHedge](sources/tests/integration/attempt_management_test.cc.html#L1617), [PrimaryAndHedgeFailuresUseOnlyFinalBoundedRetry](sources/tests/integration/attempt_management_test.cc.html#L672), seeded event-sequence tests. Evidence: [artifacts/evidence/phase4/attempts/](sources/index.html) and clean-checkout attempt rows.

## 8. HEDGING

[Open hedge diagram](hedge.html)

![hedge diagram](hedge.svg)

**CONCEPTUAL EXAMPLE:** A1/A3 healthy, A2 a straggler. Primary goes to A2 at 0 ms. A configured 10 ms hedge alarm fires while A2 remains active. A3 is Healthy, distinct, can fit the deadline, and a hedge token is available. A3 starts and returns at 12 ms. It becomes the winner; the caller sees one response. ARTC calls [TryCancel](sources/tests/integration/attempt_management_test.cc.html#L311) on A2. If A2 ignores cancellation it may continue working remotely.

The usual hedge delay is the primary replica's rolling successful p95 clamped to the method's configured min/max (defaults 10–100 ms). Unknown latency uses the maximum delay. Scheduling requires delay plus predicted useful secondary completion to fit strictly in the remaining deadline. Timer firing rechecks active primary, terminal state, target health, distinctness, deadline, attempt bounds, overload and token availability. Budget is consumed at actual committed dispatch, not timer creation.

**Global suppression:** suppress when the live admission gate is closed/zero or under pressure (`inflight > 1` and `inflight >= limit`), or when all relevant **Healthy** known-latency replicas exceed the target latency. Unknown estimates do not establish that all are slow. Recovering replicas cannot be hedge targets and do not invalidate the all-Healthy-slow conclusion. Recheck suppression after selecting the secondary. Selection may independently fail when no Healthy secondary exists.

A hedge reduces tail latency when a different replica can finish sooner. It adds backend work and can worsen correlated overload. Bounded tokens, active/total caps, deadline checks and overload suppression contain that risk. A hedge-launch exception keeps the primary alive when it is the sole active attempt; the manager handles other failure states explicitly.

**Accounting:** manager “wasted work” is elapsed attempt time associated with losers, including post-terminal callback delay. It is not measured backend CPU or remote execution time. The laboratory separately reports backend post-cancellation work.

**Trace.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) (hedge scheduling/timer, `hedge_suppressed`, cancellation plan), policy/budget headers. Tests: [HedgeWinsOnDistinctTargetAndCancelsLoser](sources/tests/integration/attempt_management_test.cc.html#L519), [ZeroHedgeBudgetDeniesSpeculation](sources/tests/integration/attempt_management_test.cc.html#L801), [HedgeOverloadUsesLiveAdmissionPressure](sources/tests/integration/attempt_management_test.cc.html#L1186), [HedgeIsSuppressedWhenOnlyFastReplicaIsRecovering](sources/tests/integration/attempt_management_test.cc.html#L955), [MeasuresCancellationAwareAndIgnoringWork](sources/tests/integration/attempt_management_test.cc.html#L1656). Evidence: clean reproducibility straggler manifests, `attempts/cancellation-aware-backend-summary.txt`, `attempts/cancellation-ignoring-backend-summary.txt`.

## 9. RETRIES

[Open retry diagram](retry.html)

![retry diagram](retry.svg)

**CONCEPTUAL EXAMPLE:** primary A2 returns UNAVAILABLE. If all active attempts are now finished and the method is explicitly idempotent with retries enabled, the manager checks retryable status, method/runtime attempt ceilings, remaining useful deadline, backoff and retry token. It schedules a replacement on unused Healthy A3. The timer repeats the live checks before consuming a token and starting A3.

Default retryable status is UNAVAILABLE; the configured allowlist can include others. A backend DEADLINE_EXCEEDED status can be retryable only if policy allows it **and the logical deadline still has enough time**. Exhausted logical deadline is terminal regardless of that classification.

Backoff is `min(max_backoff, base × 2^retry_index + uniform_jitter[0,jitter_max])`, with defaults base 10 ms, max 100 ms, jitter max 10 ms. The seeded jitter RNG is protected. Retrying requires no active attempts; a pending hedge is cancelled when transitioning to retry. Every retry timer can become stale, so it checks pending generation/state and the dispatch fence again.

| Hazard | Concrete prevention |
|---|---|
| Retry loop | Fixed total-attempt ceiling and max-retries policy |
| Retry storm | Router-wide RetryBudget plus logical admission and backoff |
| Retry past deadline | Fit check before scheduling and at dispatch |
| Retry after success/cancel | Logical state under manager mutex; stale timer no-op |
| Retry unsafe operation | Explicit Idempotent policy required |
| Retry same failed target | Used-target exclusion; fallback only with explicit configuration |
| Retry during shutdown | Closed dispatch fence and stop callback |

**Trace.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) (retry scheduling/classification/timer/dispatch); [include/artc/rpc/attempt_policy.h](sources/include/artc/rpc/attempt_policy.h.html#L1), [include/artc/rpc/attempt_budget.h](sources/include/artc/rpc/attempt_budget.h.html#L1). Tests: [RetryableUnavailableUsesRetryBudgetAndAnotherReplica](sources/tests/integration/attempt_management_test.cc.html#L611), [ZeroRetryBudgetDeniesReplacement](sources/tests/integration/attempt_management_test.cc.html#L846), [QueuedRetryCallbackCannotStartAfterCallerCancellation](sources/tests/integration/attempt_management_test.cc.html#L2315), [DeadlinePreventsQueuedAndDispatchingRetry](sources/tests/integration/attempt_management_test.cc.html#L2405), [RetryBudgetDenialPreservesDeadlineExceededSemantics](sources/tests/integration/attempt_management_test.cc.html#L1436). Evidence: retry-only and retry-cluster-outage records in [artifacts/evidence/phase4/attempts/](sources/index.html) and reproducibility.

## 10. OVERLOAD SHEDDING

[Open overload diagram](overload.html)

![overload diagram](overload.svg)

**CONCEPTUAL EXAMPLE:** offered traffic jumps to 5,000 RPS while useful backend capacity is 1,000 RPS. Accepting every request can accumulate queues, expire deadlines and encourage retries, increasing load further. ARTC instead checks deadline feasibility and the adaptive logical concurrency gate before creating primary work. It sheds work quickly, holds bounded admitted requests, suppresses hedges under pressure and limits replacement retries.

Concurrency is not a rate limit: 64 inflight at 2 ms can sustain far more RPS than 64 at 100 ms. AIMD uses completion feedback; it takes windows to respond. The deadline predictor can be wrong. Bounded work is the concrete invariant; optimal goodput is not guaranteed.

Goodput counts successful on-time work. A fast rejection raises completed-response RPS but creates no useful success. Pooled latency can become very low under rejection-heavy overload, so latency alone is misleading. Report goodput, rejection fraction, status mix and attempts alongside percentiles.

**MEASURED narrow case:** with B configured 50 ms, 2,000 offered RPS for 20 seconds produced 40,000 logical responses: 3,378 successes and 36,622 rejections. Goodput 168.9 RPS; rejection rate 91.555%; 3,378 backend attempts. This demonstrates shedding in that run, not superiority over a matched unprotected baseline.

**Trace.** Implementation: [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) (AIMD/gate/feasibility), [src/app/services.cc](sources/src/app/services.cc.html#L1) (suppression/budgets). Tests: gate/AIMD unit tests and live-pressure hedge test. Evidence: [artifacts/evidence/phase4/scenarios/overload/manifest.json](sources/artifacts/evidence/phase4/scenarios/overload/manifest.json.html#L1) plus retained HDR/lag files.

## 11. FAILURE + RECOVERY

[Open recovery diagram](recovery.html)

![recovery diagram](recovery.svg)

Health is **controller evidence**, not the Docker Health RPC.

| Transition | Current trigger |
|---|---|
| Healthy → Degraded | p95 relative to eligible baseline ≥ 2.0 for two slow windows, with required samples/current-window successes |
| Degraded → Healthy | Ratio ≤ 1.5 for two healthy windows |
| Ordinary/recovery → Unavailable | Default three consecutive failures; a recovery-window failure returns recovery to Unavailable |
| Unavailable → Recovering | Default 500 ms cooldown from last failure |
| Recovering → Healthy | Three useful successful recovery observations |

Relative baseline is the minimum sufficiently sampled non-Unavailable window p95. Slow success alone becomes Degraded, not automatically Unavailable. Failures and deadline timeouts are separate signals. Cancellation caused by caller, shutdown or a winning sibling does not classify a replica as faulty.

Unavailable replicas stop ordinary traffic. Recovering replicas receive bounded **real primary request probes**, not synthetic background health RPCs. Degraded replicas also receive sparse exploration. Primary probe period defaults to 16. An all-Recovering pool can reject most ordinary requests until a probe becomes due; recovery is not instant or free.

Old fast EWMA can make a replica look promising, but health eligibility and probe gates prevent flooding recovery. Successful traffic brings recovered capacity back. Retained faulted-soak recovery shows A2 getting primary traffic again; it does not establish recovery bounds for every fault type.

**Trace.** Implementation: [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) health update and [AdaptiveSelector](sources/tests/unit/phase2_test.cc.html#L436); [src/routing/selector.cc](sources/src/routing/selector.cc.html#L1) observations. Tests: [RequiresEvidenceAndRecoversAfterCooldown](sources/tests/unit/phase2_test.cc.html#L362), [SparseSlowProbesMarkDegradedAndRestoreHealthy](sources/tests/unit/phase2_test.cc.html#L389), [RecoveringReplicasReceiveOnlyBoundedProbeTraffic](sources/tests/unit/phase2_test.cc.html#L524), successful/neutral failure classifications. Evidence: [artifacts/evidence/phase4/soaks/faulted/recovery-manifest.json](sources/artifacts/evidence/phase4/soaks/faulted/recovery-manifest.json.html#L1), recovery and chaos records.

## 12. SHARED DEPENDENCY FAILURE

[Open dependency diagram](dependency.html)

![dependency diagram](dependency.svg)

A1, A2 and A3 may all call B. If B becomes slow, all three A completion times rise. Moving a request from A2 to A3 still reaches B. Duplicate A attempts can create duplicate B attempts as well; this is correlated failure, not an isolated straggler.

The laboratory A forwards the same request with remaining deadline to B. A performs its own configured work delay **after** B succeeds. B errors propagate through A. Cancellation-aware A cancels its downstream work/alarm; ignoring cancellation can continue. gRPC reconnection and controller recovery are distinct mechanisms.

Relative health comparisons alone can miss all-slow conditions because ratios remain near one. Absolute AIMD latency/error targets, deadline admission and all-Healthy-slow hedge suppression help contain shared slowness. Retry budgets bound replacement work but cannot repair B. There is no dependency-specific distributed circuit breaker or distributed B admission controller.

**Trace.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) ([ServiceA::Execute](sources/src/app/services.cc.html#L1925), dependency callback state, [ServiceB::Execute](sources/src/app/services.cc.html#L1973), `hedge_suppressed`); Compose B address/configuration. Tests: RPC dependency/cancellation integration and all-slow hedge suppression. Evidence: [artifacts/evidence/phase4/scenarios/downstream-slow/manifest.json](sources/artifacts/evidence/phase4/scenarios/downstream-slow/manifest.json.html#L1), overload, all-replicas-slow, shared-dependency chaos rows.

## 13. CONCURRENCY + OWNERSHIP

[Open threads diagram](threads.html)

![threads diagram](threads.svg)

### Exactly one logical completion

[Open race diagram](race.html)

![race diagram](race.svg)

Primary completion, hedge completion, deadline alarm, caller cancellation, retry timer and shutdown can run concurrently. A manager mutex serializes transitions from Active to Completed. [finish_locked](sources/src/app/services.cc.html#L832) is the sole logical terminal transition: it accounts once, cancels alarms, copies a winning response, records loser cancellation reason/time and builds an action plan. [execute_plan](sources/src/app/services.cc.html#L845) runs potentially reentrant cancellation/Finish actions outside that lock. Completion state additionally uses atomic compare-exchange to guard one server [Finish](sources/tests/integration/attempt_management_test.cc.html#L119).

Late [backend_done](sources/src/app/services.cc.html#L885) callbacks cannot choose another winner. Each attempt accounts once, updates observations, records loser waste and releases its lease. A deadline decision uses current time at the decision fence, not a stale callback-entry timestamp. Exactly-one completion means one logical result/Finish attempt; it does not guarantee exactly-once remote side effects or successful network delivery.

### Ownership and shutdown

[Open ownership diagram](ownership.html)

![ownership diagram](ownership.svg)

| Object | Owner / lifetime | Concurrent access and destruction |
|---|---|---|
| Router service and shared router State | Service is stack-owned; active managers retain State | Shutdown closes State; state survives callbacks |
| Controller/selectors/stubs | Owned by router State; replicas shared | Controller thread is stopped/joined before owned state destruction |
| [RequestContext](sources/tests/unit/phase2_test.cc.html#L48) / logical request | Value inside manager; protobuf request copied | Manager state serialized; no borrowed request lifetime |
| [ReplicaState](sources/tests/unit/phase2_test.cc.html#L25) | Shared pool entries | Inflight atomic; observations mutex; snapshots read copies |
| [ReplicaLease](sources/tests/unit/phase2_test.cc.html#L740) | Move-only RAII per backend attempt | Increment on reserve, decrement once on release |
| Admission permit | Move-only RAII inside manager | Held until logical terminal **and active-attempt count zero** |
| [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711) | Shared by backend reactors; owns attempts/timers | Manager mutex; weak timer/stop callbacks avoid cycles |
| Backend attempt | Shared fixed slot/reactor; owns client context/request/response/lease | Survives logical result until late completion accounting |
| Server reactor/completion state | Reactor retains shared completion state; self-delete OnDone | [OnCancel](sources/tests/integration/attempt_management_test.cc.html#L156) enters cancellation path; one Finish guard |
| Backend reactor | Holds manager + attempt; self-delete OnDone | Destructor drops attempt/manager before marking callback drain complete |
| Three gRPC alarms | Manager-owned deadline, hedge, retry alarms | Closures lock weak manager; cancelled callbacks may still run safely |
| Snapshot | Atomic shared immutable pointer | Readers retain old version safely; replaced snapshots die after last reader |
| Budgets / RNG | Router State | Dedicated synchronization; process-local |

The permit can release during final attempt accounting before the remaining callback tail/observation/reactor destruction. A separate [BackendCallbackDrain](sources/src/app/services.cc.html#L48) condition variable waits for the whole callback tail. These are intentionally different boundaries.

Request paths can hold manager lock then dispatch fence. Shutdown acquires the dispatch fence to close dispatch, releases it, then requests stop; stop callbacks may acquire manager locks. Calling stop callbacks while still holding the dispatch lock would invert that order.

Process signals are blocked before gRPC starts. A signal jthread polls [sigtimedwait](sources/src/app/services.cc.html#L2301), closes router dispatch, requests manager stop and initiates server shutdown. Main waits for server termination, stops/joins the signal thread, then waits for outbound callback drain. Server grace and drain each have a 5-second budget; this is not one total 5-second guarantee. Drain timeout makes process exit nonzero. Heavy-load process SIGTERM validation is **NOT RUN** in final readiness; deterministic manager shutdown tests are available.

No gRPC worker-thread count is assumed here: callbacks are scheduled by gRPC and may overlap. Controller jthread and signal jthread are explicitly created by ARTC. Backend service delay is asynchronous alarms, not one sleep thread per request.

**Trace.** Implementation: [src/app/services.cc](sources/src/app/services.cc.html#L1) (`ManagerCompletionState`, [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711), [BackendReactor](sources/src/app/services.cc.html#L994), [BackendCallbackDrain](sources/src/app/services.cc.html#L48), shutdown fence), [src/app/lab_main.cc](sources/src/app/lab_main.cc.html#L1) signal/server lifecycle, [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1) lifecycle/tick locks; lease/permit headers. Tests: [SimultaneousPrimaryAndHedgeSuccessCompletesOnce](sources/tests/integration/attempt_management_test.cc.html#L1783), [CallerCancellationRacesWithBothAttemptCompletions](sources/tests/integration/attempt_management_test.cc.html#L1919), queued timer and shutdown fence tests, [CallbackDrainWaitsThroughBackendOnDone](sources/tests/integration/attempt_management_test.cc.html#L340), controller concurrent start/stop tests. Evidence: sanitizer/repro logs and final fault catalog; process-shutdown limitations remain explicit.

### Important configuration map

All names below are literal Compose environment settings; startup parsing/validation is in [src/app/lab_main.cc](sources/src/app/lab_main.cc.html#L1) and policy/control validators.

| Group | Settings and default meaning |
|---|---|
| AIMD | `ARTC_AIMD_INITIAL_LIMIT=64`, `MIN_LIMIT=1`, `MAX_LIMIT=512`, `ALPHA=2`, `BETA=0.7`, `INTERVAL_MS=100`, `MIN_SAMPLES=16`, `TARGET_LATENCY_US=50000`, `OVERLOAD_ERROR_FRACTION=0.1` (all with `ARTC_AIMD_` prefix) |
| Health | `ARTC_HEALTH_MIN_SAMPLES=4`, `FAILURES=3`, `RECOVERY_SUCCESSES=3`, `RECOVERY_COOLDOWN_MS=500`, `DEGRADED_RATIO=2.0`, `RECOVERED_RATIO=1.5`; `ARTC_RECOVERY_PROBE_PERIOD=16` |
| Deadline | `ARTC_DEADLINE_MARGIN_US=1000`; `ARTC_DEFAULT_DEADLINE_MS=5000` |
| Attempts | `ARTC_ATTEMPT_MAX_TOTAL=3`, `MAX_ACTIVE=2`, `MINIMUM_BUDGET_US=1000`, `JITTER_SEED=1` |
| Separate buckets | `ARTC_HEDGE_BUDGET_CAPACITY=10`, `ARTC_HEDGE_BUDGET_REFILL_PER_SECOND=1.0`; equivalent `ARTC_RETRY_` settings |
| Method safety | `ARTC_EXECUTE_IDEMPOTENCY=non_idempotent`, `HEDGING_ENABLED=false`, `RETRY_ENABLED=false`, `MAX_TOTAL_ATTEMPTS=1`, `MAX_RETRIES=0`, `ALLOW_SAME_REPLICA_RETRY=false` |
| Method timing | `ARTC_EXECUTE_HEDGE_DELAY_MIN_US=10000`, `MAX_US=100000`; `RETRY_BACKOFF_BASE_MS=10`, `MAX_MS=100`, `RETRY_JITTER_MAX_MS=10`, `RETRYABLE_STATUSES=UNAVAILABLE` |
| Observability | `ARTC_DECISION_SAMPLE_EVERY=0` disables sampled decision trailers; run identity fields accompany generator configuration |
| Service faults | `ARTC_SERVICE_A1_DELAY_US`, A2/A3 equivalents; per-replica UNAVAILABLE_FIRST_N and HONOR_CANCELLATION overrides; `ARTC_SERVICE_B_DELAY_US` |

Enabling hedging alone does not overcome NON_IDEMPOTENT or a one-total-attempt policy. Correct configuration must satisfy every layer. Evidence: startup/config matrix reports 31 expected configuration rejections and 20 restart cycles.

## 14. DOCKER FAULT LAB

[Open lab diagram](lab.html)

![lab diagram](lab.svg)

[lab/compose.yaml](sources/lab/compose.yaml.html#L1) places B on port 50052, A replicas on 50051, router on 50050, and a loadgen container in the optional `tools` profile on the implicit project-default Docker bridge network. Ports are internal; there are no published host ports. B/A/router each have a 1-CPU quota, not fixed CPU affinity. Loadgen has no equivalent quota. A1–A3 have NET_ADMIN for in-container network faults; the router does not need it. Loadgen binds `artifacts/runs` to `/artifacts`.

Health checks run every 2 seconds, timeout 2 seconds, 15 retries, 2-second start period. The custom Health RPC reports ready identity. Compose starts A after B is healthy and router after A is healthy. This is startup ordering, not continuous adaptive health feedback.

| Fault | Injection point | Proof / cleanup |
|---|---|---|
| `tc netem delay` / packet loss | Verified A2 container's `eth0` root **egress** qdisc | Inspect qdisc; delete it and verify removal |
| `stress-ng` | A2 container process | Track intended process and verify termination |
| pause/unpause | Identified Compose service container | Verify Docker paused state and unpause |
| SIGKILL/restart/flapping | Identified A or router container | Verify identity, state, recovery; compare fault timeline |
| Shared B delay | Configured B delay/recreate | Restore configuration/container and verify recovery |
| Burst/load step | Generator schedule | Validate issue lag and manifests |

A2 egress delay affects outgoing A2 traffic, including A2→B requests and A2 responses/TCP traffic. It is **not** a clean one-way router→A2 link experiment. Phase 4 chaos verifies Compose project/service labels and exact container IDs before destructive operations. Compose-scoped exec runs tc in container namespaces; scripts do not target arbitrary host interfaces. Older phase scripts are Compose-scoped but have less elaborate label verification.

Cleanup is evidence: no residual pause, stopped unexpected service, qdisc or stresser; project containers/networks removed where applicable. An injected fault that failed or a cleanup that failed cannot be called a valid intended experiment.

**Trace.** Implementation: [lab/compose.yaml](sources/lab/compose.yaml.html#L1), [lab/Dockerfile](sources/lab/Dockerfile.html#L1), [lab/run_phase1_gates.sh](sources/lab/run_phase1_gates.sh.html#L1), Phase 2 scenario/soak/chaos runners, [lab/run_phase3_gates.sh](sources/lab/run_phase3_gates.sh.html#L1), [lab/run_phase4_chaos.sh](sources/lab/run_phase4_chaos.sh.html#L1). Tests/evidence: retained chaos campaign/events and startup checks. Fault campaign revisions and failures are preserved in section 22.

## 15. OPEN-LOOP GENERATOR

[Open loadgen diagram](loadgen.html)

![loadgen diagram](loadgen.svg)

For scheduled arrival `s`, actual issue timestamp `i`, and completion `c`:

- **Scheduled latency = c − s**: the client-visible delay relative to when work should have arrived.
- **Issue/service interval = c − i**: delay after the defined issue point.
- **Scheduler lag = i − s**.
- With the same timestamps, scheduled latency = scheduler lag + issue interval.

A closed loop that does “send → wait → send → wait” stops offering traffic while the server stalls. It omits the arrivals that would have queued during that stall: coordinated omission. ARTC precomputes independent arrival offsets and issues against `sleep_until(start + offset)` rather than waiting for each response.

Schedules include constant, Poisson, step, integrated ramp and burst. Scripted schedules exist in the API, but the CLI does not load a scripted schedule file; selecting scripted without populating it produces an empty schedule. Do not present that as a complete user-facing scripted-input feature.

**Timing nuance in current code:** [ClientCall](sources/src/bench/loadgen_main.cc.html#L302) construction records its internal issue time and sets the wall RPC deadline **before** waiting for a generator inflight-cap slot. Scheduler lag is recorded after that cap wait, immediately around issue/accounting. Therefore the internal elapsed time used for deadline goodput includes cap waiting, and its origin is not identical to the lag issue timestamp. Scheduled histogram includes all delay; there is no separately persisted service-only histogram. This distinction matters under generator pressure.

Bounds: at most 2 million scheduled arrivals, at most 100,000 generator inflight and configured deadline at most 60 seconds. One RunState mutex protects histograms/counters/active-call bookkeeping; completion erases active state and notifies capacity waiters. Files are written after outstanding callbacks drain. Rates divide by configured schedule duration; total wall duration includes drain separately. The recorded process CPU belongs to **loadgen**, not router CPU.

[Open validity diagram](validity.html)

![validity diagram](validity.svg)

### Validity is layered

1. Generator measurements: scheduled/issued/completed counts, histogram success, accounting invariants, maximum scheduler lag threshold and attempt metadata coverage.
2. [measurement_valid](sources/src/bench/loadgen_main.cc.html#L608) requires no generator saturation and correct measurement/accounting. The default lag limit is 5,000 μs; lab scenarios override it, often 20 ms or 50 ms.
3. `valid` additionally requires zero errors unless [allow_errors](sources/src/bench/loadgen_main.cc.html#L57) is enabled. Thus valid does **not** mean every request succeeded.
4. Artifact validator checks schema, run identity/provenance fields, raw HDR counts, attempt categories and per-request bounds. Direct-backend runs have explicit uninstrumented handling.
5. Campaign validity separately requires fault application, recovery and cleanup proof. Unexpected restart analysis compares events/logs with intent; no generic continuous automatic restart watcher is implemented.

Missing artifacts or unknown identity can prevent canonical promotion even if a process printed success. A generator-saturated run cannot fairly describe requested-load behavior. A fault-window metadata gap can make performance measurement invalid while a separately observed recovery assertion remains useful.

**Trace.** Implementation: [src/bench/arrival_schedule.cc](sources/src/bench/arrival_schedule.cc.html#L1), [src/bench/loadgen_main.cc](sources/src/bench/loadgen_main.cc.html#L1) ([ClientCall](sources/src/bench/loadgen_main.cc.html#L302), [RunState](sources/src/bench/loadgen_main.cc.html#L304), `issue_lag.record`, manifest validity), [src/bench/histogram.cc](sources/src/bench/histogram.cc.html#L1); [lab/validate_artifacts.py](sources/lab/validate_artifacts.py.html#L1). Tests: arrival/histogram unit tests, metadata/accounting integration; HDR p999 sample guard. Evidence: each retained manifest's validity fields; invalid deadline/chaos windows and clean-checkout summary.

## 16. LOGS + ARTIFACTS

[Open artifacts diagram](artifacts.html)

![artifacts diagram](artifacts.svg)

| Location / file | What it proves | Debug use |
|---|---|---|
| Docker logs | Process startup/errors and shutdown output | Did a service launch, crash or reconnect? Copy before compose down |
| `artifacts/runs/<run-id>/manifest.json` | Workload, identity, outcome/rate/attempt totals, validity | Start here for experiment interpretation |
| `latency.hdr.csv` | Scheduled latency bucket distribution, pooled outcomes | Inspect slow tail and sample count |
| `issue-lag.hdr.csv` | Generator scheduling delay | Rule out a saturated driver |
| `decision-samples.csv` | Sampled response decision metadata | Admission, selection, snapshot/limit clues |
| `resources.csv` | Soak process RSS/FD/thread/socket/PID samples | Leak-growth or unexpected restart clues |
| `router-resources.csv` | Scenario Docker resource samples | Rough process/container behavior; not causal profiling |
| `fault-event.json`, `events.csv`, `campaign.json` | Intended/applied fault timeline and episode outcomes | Correlate bad periods with actual fault/cleanup |
| `router-summary.txt` / captured stdout | Shutdown attempt/decision/control counters | Bound amplification and cancellation accounting |
| Backend summaries | Work/cancellation/post-cancel time | Did cancellation actually stop simulated remote work? |
| [artifacts/evidence/phase4/](sources/index.html) | Selected checked-in, scoped retained record | Cite final claims and limitations |

`summary.json`, `outcomes.csv` and `controller_events.jsonl` are **not default implemented output files**. Some observability documentation sketches desirable files; do not hunt for them as mandatory current artifacts. Controller observability is snapshots/decision metadata and emitted counters, not an implemented event-stream collector.

[responses_by_replica](sources/src/bench/loadgen_main.cc.html#L713) records the **primary selected replica** when attempt metadata exists; it is not winner distribution or every backend attempt distribution. Winning attempt kinds are separate. A hedge-winning request can still count under its primary A2 selection.

Router metrics are Prometheus-style text emitted on shutdown. There is no HTTP scrape endpoint, external telemetry collector, dashboard or production tracing stack. Raw runs are ignored scratch space; selected Phase 4 evidence is tracked. Some retained selections omit raw files intentionally, so fresh full artifact validation cannot be claimed for every retained manifest.

**Debug order:** manifest validity → status/rejection mix → issue lag → fault timeline → selected/winning attempt metadata → router summary → backend cancellation/work → resources/logs → relevant source/test. Preserve the run directory before cleanup.

**Trace.** Implementation: [src/bench/loadgen_main.cc](sources/src/bench/loadgen_main.cc.html#L1), [src/app/lab_main.cc](sources/src/app/lab_main.cc.html#L1), [src/app/services.cc](sources/src/app/services.cc.html#L1), all lab runners and [lab/validate_artifacts.py](sources/lab/validate_artifacts.py.html#L1); [.gitignore](sources/.gitignore.html#L1). Evidence: [docs/architecture/15_PRODUCTION_READINESS_REVIEW.md](sources/docs/architecture/15_PRODUCTION_READINESS_REVIEW.md.html#L1) and retained subdirectories. Documentation intent: [docs/architecture/06_BENCHMARK_METHODOLOGY.md](sources/docs/architecture/06_BENCHMARK_METHODOLOGY.md.html#L1), `07_OBSERVABILITY_AND_OPERATIONS.md` where present; source is authoritative for emitted filenames.

## 17. TESTING + SANITIZERS

[Open tests diagram](tests.html)

![tests diagram](tests.svg)

| Layer | Scope and important limits |
|---|---|
| Unit | Request time arithmetic, strict feasibility, gates/RAII, samples/EWMA, health/AIMD, selectors, budgets, schedules and HDR |
| Deterministic lifecycle | Held backends, barriers/checkpoints, manual timer generations and forward fake-clock jumps force race boundaries |
| State/property tests | Reproducible admission events and manager event sequences check counts/terminal invariants after transitions |
| Live integration | Loopback gRPC validates actual reactors, metadata, cancellation, dependency and attempts |
| GCC/Clang debug/release | Compiler/build portability and current test suite |
| Sanitizers | Instrumented targeted suites; each tool has its own defect model |
| Compose E2E/fault | Real network/process fault behavior, recovery and cleanup |
| Soak/resources | Bounded growth in narrow sustained workloads |
| Performance | Open-loop rates/latency plus validity; single-trial comparisons remain descriptive |
| Startup/shutdown | Configuration failures, restart cycles, deterministic shutdown; heavy process SIGTERM coverage incomplete |
| Reproducibility | Clean checkout/base revision, dirty patch record, image/build environment and rerun logs |

The lifecycle fake clock advances forward relative to real steady time; it is not a wholly frozen replacement clock. Cancelled timer closures are retained by test generations so stale callbacks can be invoked deliberately. A dedicated `artc_rpc_testing` build exposes test hooks; production library does not include those hooks.

The state campaign uses scripted/shuffled scenarios and seeds—32 seeds in the retained final campaign—not exhaustive state-space exploration or libFuzzer. Existing race tests are stronger than hoping random threads happen to collide, but they cannot prove every possible interleaving.

| Tool | What it catches | What it does not establish |
|---|---|---|
| ASan | Invalid memory accesses, use-after-free, buffer overruns | Race freedom or distributed correctness |
| UBSan | Selected undefined behavior such as invalid shifts/overflow/type misuse | All undefined behavior in every dependency |
| LSan | Unreleased allocations at process exit | Absence of bounded caches or every long-run growth pattern |
| TSan | Instrumented shared-memory data races | Logical race correctness or clean uninstrumented third-party code |

**Retained final code gates:** GCC and Clang debug/release each 98 tests; focused ASan/UBSan/LSan 47; focused TSan 49. These are retained results, not fresh runs for this guide. Fully instrumented pinned dependencies avoid the mixed-instrumentation TSan trap described in section 25.

CMake uses C++23, minimum CMake 3.28/Ninja, generated protobuf, `artc_core`, RPC libraries, lab node/loadgen/control benchmark and GTest. gRPC v1.84 is pinned to a commit with module dependencies; GTest v1.14 and HDR v0.11.10 are pinned. Docker's Ubuntu 24.04 tag itself is mutable; clean-repro evidence records the image/digest. CI runs code-only gates/configuration checks on Ubuntu 24.04, with scheduled seeded state campaign and retained uploads; privileged fault/long-soak experiments are not ordinary CI coverage.

**Trace.** Implementation/configuration: [CMakeLists.txt](sources/CMakeLists.txt.html#L1), [CMakePresets.json](sources/CMakePresets.json.html#L1), [tests/](sources/index.html), [.github/workflows/](sources/index.html), [lab/run_phase3_gates.sh](sources/lab/run_phase3_gates.sh.html#L1), Phase 4 fuzz/startup scripts. Evidence: [artifacts/evidence/phase4/reproducibility/clean-checkout-validation.txt](sources/artifacts/evidence/phase4/reproducibility/clean-checkout-validation.txt.html#L1), `fuzz/state-sequence-campaign.json`, startup matrix and failure catalog.

## 18. PHASE 1 → 4 EVOLUTION

[Open evolution diagram](evolution.html)

![evolution diagram](evolution.svg)

| Phase | Introduced / established | Final interpretation |
|---|---|---|
| 1 | Unary RPC A/B/router lab, baseline routing, open-loop workload, network/process faults, sanitizer dependency investigation | Lab and baselines remain; old TSan pending language is historical |
| 2 | Bounded replica evidence, health transitions, adaptive selection, AIMD logical admission, deadline feasibility, snapshot publication | Available adaptive modes; not Compose default |
| 3 | Central AttemptManager, safe method policy, separate hedge/retry buckets, hard bounds, terminal/cancellation ownership, deterministic races | Extra attempts still opt-in |
| 4 | Startup validation, source/race hardening, chaos/soaks, reproducibility, validity discipline and readiness disposition | PASS_WITH_LIMITATION, not universal production certification |

ADRs 001–003 record dependency/control/attempt decisions. Phase 4 final readiness is the production-readiness review and review disposition; there is no separate numbered Phase 4 ADR to invent.

**Trace.** [docs/architecture/ADR-001_PINNED_GRPC_DEPENDENCIES.md](sources/docs/architecture/ADR-001_PINNED_GRPC_DEPENDENCIES.md.html#L1), `ADR-002_PHASE2_ADAPTIVE_CONTROL.md`, `ADR-003_ATTEMPT_MANAGEMENT.md`, `15_PRODUCTION_READINESS_REVIEW.md`; Phase gate scripts, current tests and retained Phase 4 evidence. Historical explanatory comments lose to final implementation.

## 19. TEN END-TO-END FAILURE EXAMPLES

All timings below are **CONCEPTUAL EXAMPLES** unless explicitly linked to a measured result. Adaptive and safe-duplicate configuration are assumed where those features are discussed.

### 1 — Everything healthy

**Sees:** positive budget, eligible replicas, low latency/error feedback, permit available. **Decision/owner:** feasibility/gate pass ([Phase2Controller](sources/tests/unit/phase2_test.cc.html#L335)/gate); selector chooses healthy target; manager starts primary. **Work:** one A attempt and optionally one B call. **Client:** one successful result. **Record:** status/goodput/primary count, selected replica, sampled decision, successful latency observation. Existing healthy soak is primary-only; it is not a hedge test.

### 2 — A2 suddenly becomes 150 ms slower

**Sees:** longer successful A2 samples and possibly censored loser bounds. **Decision/owner:** adaptive score rises; health windows may degrade A2; manager may hedge if safe, deadline-fitting, not globally suppressed and funded. **Work:** primary A2 plus at most one healthy alternate hedge; sparse later A2 probes. **Client:** alternate may win sooner; one result, not two. **Record:** hedge/attempt/winner counters, loser elapsed/censoring, A2 primary distribution and fault event. See straggler/routing/hedge tests and retained repro straggler manifests.

### 3 — A2 returns UNAVAILABLE

**Sees:** failed attempt with retryable configured status. **Decision/owner:** manager classifies group outcome; safe method/limits/time/bucket determine replacement; ReplicaState records failure and controller may remove A2 after enough failures. **Work:** zero retry by default; configured safe path can issue A3 after backoff. **Client:** successful replacement or final failure. **Record:** status, retry budget/grant/denial, total attempts and health evidence. [RetryableUnavailableUsesRetryBudgetAndAnotherReplica](sources/tests/integration/attempt_management_test.cc.html#L611) covers the permitted path.

### 4 — B slows every A

**Sees:** correlated A latency, possibly deadline/errors; relative ratios can remain equal. **Decision/owner:** absolute AIMD reduces limit; feasibility sheds; all-Healthy-slow suppresses hedge. **Work:** bounded admitted primaries, occasional permitted bounded retries; no magic reroute fixes B. **Client:** on-time successes mixed with fast rejects/deadlines depending on budget. **Record:** B fault config, all-replica estimates, limit/decisions, goodput and attempts. Downstream-slow/overload evidence applies narrowly.

### 5 — Traffic increases 5×

**Sees:** increasing live inflight, then completion-window latency/errors. **Decision/owner:** live gate rejects at limit immediately; controller reacts on ticks; manager suppresses pressure hedges. **Work:** admitted logical requests bounded; each has separately bounded attempts. **Client:** accepted success/failure or RESOURCE_EXHAUSTED. **Record:** offered vs issued/admitted/goodput, rejection fraction, lag, limit/inflight and resource samples. Load-step evidence has no failures in its particular configuration; do not assume every 5× step overloads capacity.

### 6 — Almost-expired deadline

**Sees:** near-zero remaining monotonic budget. **Decision/owner:** expired gate or strict feasibility rejects; dispatch fences recheck if time expires later. **Work:** zero backend attempts when rejected before admission. **Client:** DEADLINE_EXCEEDED with rejection metadata if observable. **Record:** expired/infeasible reason, zero attempt count and latency histogram. Unit equality/overflow and queued retry deadline tests prove boundary handling.

### 7 — Hedge and primary finish together

**Sees:** concurrent successful callbacks. **Decision/owner:** manager mutex permits one Active→Completed transition; completion atomic guard permits one Finish. **Work:** two already-started attempts; loser accounted and best-effort cancelled if still active. **Client:** one logical result with winner identity; no guaranteed replica wins the race. **Record:** one terminal/winner, two attempts, possible loser waste/censoring. [SimultaneousPrimaryAndHedgeSuccessCompletesOnce](sources/tests/integration/attempt_management_test.cc.html#L1783) is the deterministic regression.

### 8 — Caller cancels with hedge active

**Sees:** server-reactor OnCancel while two backend attempts may run. **Decision/owner:** completion/manager cancellation chooses terminal once and cancels both contexts/timers. **Work:** no further timer dispatch; existing attempts can continue remotely if cancellation is ignored. **Client:** cancellation semantics, possibly no deliverable payload. **Record:** logical cancellation, neutral caller-cancel health, backend cancellation/post-cancel work and callback drain. [CallerCancellationRacesWithBothAttemptCompletions](sources/tests/integration/attempt_management_test.cc.html#L1919) and aware/ignoring tests apply.

### 9 — Router shuts down with active work

**Sees:** signal or shutdown path closes shared dispatch. **Decision/owner:** State closes fence, requests stop, manager terminalizes/cancels; server and callback-drain lifecycle wait for owned work. **Work:** committed attempts cancelled; uncommitted queued timers cannot consume tokens or dispatch. **Client:** cancellation/unavailability or an earlier already-winning result. **Record:** shutdown counters, process exit/drain status and deterministic checkpoint tests. Heavy-load real SIGTERM final validation is NOT RUN; do not upgrade in-process evidence into that claim.

### 10 — A2 recovers

**Sees:** cooldown expires then real successful probes. **Decision/owner:** health becomes Recovering; selector bounds probe traffic; useful successes restore Healthy or degraded latency improves through windows. **Work:** controlled primary probes then ordinary traffic. **Client:** some probes may fail during partial recovery; after enough evidence ordinary traffic returns. **Record:** sampled health/selection, A2 primary count, recovery manifest and fault cleanup. No permanent poison from winner/caller cancellation; no fixed universal reintegration-time guarantee.

Common source reference for scenarios: [src/app/services.cc](sources/src/app/services.cc.html#L1), [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1), [src/routing/selector.cc](sources/src/routing/selector.cc.html#L1). Matching tests are in [tests/integration/attempt_management_test.cc](sources/tests/integration/attempt_management_test.cc.html#L1) and [tests/unit/phase2_test.cc](sources/tests/unit/phase2_test.cc.html#L1). The event/resource/manifest evidence comes from the directories cited in sections 21–22.

## 20. METRICS EXPLAINED

| Metric | Definition / arithmetic | Why it matters |
|---|---|---|
| p50 | 50% of recorded samples at or below this value | Typical request |
| p95 / p99 | 95% / 99% at or below | Slow 5% / 1%; tail behavior |
| p999 | 99.9th percentile | Very sparse tail; current reporting requires ≥1,000,000 samples |
| Offered/requested RPS | Schedule's intended arrivals / duration | Demand you intended to apply |
| Issued RPS | Actual issued count / configured duration | Did driver supply demand? |
| Admitted RPS | Requests creating admitted logical work / duration | Load accepted by router |
| Completed RPS | All terminal responses / duration | Includes errors/rejections; not useful throughput |
| Goodput | Successful completions within configured deadline / duration | Useful client work |
| Scheduler lag | Issue timestamp − scheduled arrival | Driver validity and omission risk |
| Inflight | Currently active logical requests or attempts, specify which | Admission occupancy vs per-replica load |
| Concurrency limit | Current maximum logical admissions | Controller output, not request rate |
| Attempt amplification | Backend attempts / admitted logical requests, or /issued if explicitly labelled | Extra backend load; denominator is essential |
| Hedge rate | Hedge attempts / admitted requests (state denominator) | Speculation frequency |
| Retry rate | Retry attempts / admitted requests | Failure replacement frequency |
| Wasted work | Local elapsed loser-attempt time, including post-terminal accounting delay | Extra work proxy, not CPU |
| Deadline miss rate | Configured deadline-miss count / stated issued/completed denominator | Timeliness; separate transport status interpretation |
| Rejection rate | Router rejected logical requests / issued requests | Shedding; rejected work creates no primary |

**CONCEPTUAL EXAMPLE:** 1,000 issued requests, 100 rejected, 900 admitted, 90 hedges and 10 retries gives 1,000 attempts. Amplification per admitted = 1,000/900 = 1.111×; attempts per issued = 1.0×. With 850 on-time successes in one second, goodput = 850 RPS. Saying only “1× amplification” hides the admitted denominator.

**Percentile caution:** histograms pool all outcomes. In the overload run, 91.555% are fast rejects; pooled p50 therefore describes a rejection-dominated population. A low p50 does not prove backend performance improved. HDR buckets are quantized (three significant figures); percentiles are distribution summaries, not exact individual request durations. Do not average run percentiles to produce a combined percentile.

**Trace.** [src/bench/histogram.cc](sources/src/bench/histogram.cc.html#L1), [src/bench/loadgen_main.cc](sources/src/bench/loadgen_main.cc.html#L1), [src/app/services.cc](sources/src/app/services.cc.html#L1) metrics/trailers and [lab/validate_artifacts.py](sources/lab/validate_artifacts.py.html#L1). Tests: histogram sample-count guard and attempt/accounting invariants. Evidence: raw HDR and manifest pairs, with some retained manifest-only comparisons.

## 21. FINAL VERIFIED RESULTS

**MEASURED.** These are retained records, not claims of universal improvement. Values below use scheduled pooled latency unless specified. No sub-million-sample p999 is promoted.

| Retained experiment | Outcome / work | p50 / p95 / p99 | Interpretation |
|---|---|---|---|
| Healthy soak, 3,600 s × 250 RPS | 900,000/900,000 successes, 250 goodput RPS, no rejects/misses, amplification 1 | 1.123 / 1.529 / 1.732 ms | Primary-only healthy workload |
| Faulted soak, 1,200 s × 250 RPS | 300,000 successes, amplification 1; A2 egress 75 ms for 60 s | 1.234 / 2.339 / 2.683 ms | 934 samples >100 ms preserved; not tail elimination |
| Clean repro straggler, unhedged | 450 successes, 450 attempts | p99 154.751 ms | Baseline for matched short hedge case |
| Same short repro, fixed 5 ms hedge | 450 successes, 600 attempts, 150 hedges, 1.333333× | p99 9.519 ms | Tail win costs 33.3% extra attempts |
| Full-policy straggler | 4,000 successes, 88 hedges, 4,088 attempts, 1.022× | 2.089 / 2.685 / 24.639 ms | Different policy/workload; not the matched comparison above |
| B 50 ms overload, 2,000 RPS × 20 s | 3,378 successes, 36,622 rejects, 168.9 goodput RPS, 3,378 attempts | 0.394 / 53.567 / 56.703 ms | Rejection-dominated pooled histogram |
| All-A egress slow with warmed 100 ms deadline | 4,000 infeasible rejects; zero attempts/goodput | 0.862 / 1.143 / 1.258 ms | Fast shedding, not successful service latency |
| Load step | 60,000 successes at 2,000 RPS for 30 s | p99 78.271 ms | Particular capacity/workload, not general overload proof |
| Load-step recovery | 6,000 successes | p99 2.821 ms | Scoped post-step recovery |

**Sources:** [artifacts/evidence/phase4/soaks/healthy/manifest.json](sources/artifacts/evidence/phase4/soaks/healthy/manifest.json.html#L1), `soaks/faulted/manifest.json`, `scenarios/full-policy-straggler/manifest.json`, `scenarios/overload/manifest.json`, `scenarios/all-replicas-slow/manifest.json`, `scenarios/load-step/manifest.json`, `scenarios/load-step-recovery/manifest.json`; [artifacts/evidence/phase4/reproducibility/straggler_unhedged/manifest.json](sources/artifacts/evidence/phase4/reproducibility/straggler_unhedged/manifest.json.html#L1) and [artifacts/evidence/phase4/reproducibility/straggler_hedge_5ms/manifest.json](sources/artifacts/evidence/phase4/reproducibility/straggler_hedge_5ms/manifest.json.html#L1).

**Soak resources:** healthy 325 samples: first/last-decile RSS change +1,076 KiB, FD 12, threads 21, sockets 5 and PID 22 stable. Faulted 108 samples: RSS +2,360 KiB with stable FD/thread/socket/PID; recovery 200/200 OK with p99 3.523 ms and A2 primary traffic. These support bounded growth under those workloads, not proof of no leaks. Both long soaks disable hedge/retry and retain older dirty revision `15d08f4`; the exact dirty build cannot be reconstructed. They are **not final-HEAD multi-attempt churn soaks**.

**Cancellation comparison:** 200 logical requests, 67 hedges each (1.335×). Backend post-cancel work was 532 μs cancellation-aware versus 9,389,720 μs ignoring cancellation. Local manager wasted elapsed time was 865,752 versus 830,823 μs; different measurement domains, so do not infer CPU saving from those manager numbers. Sources: [artifacts/evidence/phase4/attempts/cancellation-aware-backend-summary.txt](sources/artifacts/evidence/phase4/attempts/cancellation-aware-backend-summary.txt.html#L1), ignoring counterpart and router summaries.

**Retry outage:** 200 logical failures across four short windows created only three extra retry attempts total (1.015× aggregate). The first 50-request manifest has all three, so 1.06× for that window; those are different horizons. Bounded retries contain load; they do not make a dead cluster succeed.

**Reproducibility:** base `f6d93491` plus recorded final test/TSan-runner changes; GCC/Clang debug/release 98 each, focused sanitizers 47/49, 23 validated unsaturated Compose rows. A later debug-preconfigure runner correction was rerun code-only; Compose evidence was reused. This is not an exact clean rebuild-and-soak of final `e883eb6`.

**Microbenchmarks:** 100,000 iterations reported mean clock 416 ns, selector 2,221 ns, admission 1,494 ns, snapshot 588 ns and controller tick 26,198 ns. These are focused operation costs, not end-to-end overhead or CPU attribution. Source: [artifacts/evidence/phase4/profiles/control-microbenchmark-summary.txt](sources/artifacts/evidence/phase4/profiles/control-microbenchmark-summary.txt.html#L1) and `control-measurements.json`.

## 22. NEGATIVE RESULTS / LIMITATIONS

Keep these when explaining the project; they determine which conclusions are defensible.

- **Deadline gate negative comparison:** an earlier valid pair had 90,652 successful requests without feasibility versus 71,842 with feasibility, both with zero recorded deadline misses. The heuristic rejected useful work in that scenario. A later window with 158,876 deadline failures/missing trailers was invalid and excluded. Source: [artifacts/evidence/phase4/scenarios/deadline-feasibility-analysis.json](sources/artifacts/evidence/phase4/scenarios/deadline-feasibility-analysis.json.html#L1).
- **Healthy overhead single trial:** 15,000-request runs reported p99 direct A1 1.416 ms, RR 11.159 ms, least-inflight 7.087 ms, adaptive 14.983 ms. No isolated router CPU attribution or repeated confidence intervals; do not market negligible overhead. Source: `benchmarks/healthy-routing-overhead-single-trial.csv`.
- **Policy matrix:** 5,000 samples per fixed-order row, no independent warmups, adaptive decision sampling every 100 while baselines sampling off. p99 RR 2.189 ms, least 2.237, EWMA 2.249, P2C 2.283, selector-only 2.163, concurrency-only 2.239, no-deadline adaptive 2.951, full adaptive 2.217. Descriptive only.
- **Oscillation:** three 200→1,000 RPS pairs all succeeded with amplification 1, but limit increased even in low periods and reached 512 by the second high period. No subsequent retuned stability claim.
- **Chaos is not one clean 15-episode campaign.** r2: 1–7 pass, 8 fails, later pending. r4 changes episode 8 to 500 ms deadline/75 ms delay from 100 ms/150 ms; 8–12 pass, 13 fails. r9: 15 passes. r10: revised episode 4 long-deadline case passes. r11: 13 router restart passes with limitation due expected fault-window metadata gap/invalid measurement, 14 packet loss passes. Recovery and cleanup assertions do not turn an invalid window into canonical latency evidence. See [artifacts/evidence/phase4/chaos/](sources/index.html).
- **Final failure catalog:** 120 rows: 41 PASS, 28 PASS_WITH_LIMITATION, 39 NOT_RUN, 12 N/A. Readiness is PASS_WITH_LIMITATION. Six-hour-plus soaks, heavy active-request process SIGTERM and some malformed/security/production workload validations remain unrun.
- **CPU attribution unavailable:** hardware perf profiling was blocked by `perf_event_paranoid=4`; focused Callgrind/raw dumps do not supply a whole-router production CPU attribution. Loadgen CPU is not router CPU.
- **p999:** long-soak historical raw fields exist below the current million-sample minimum; they are not reported as valid tail claims here.

### Documentation conflicts / historical traps

| Documentation tendency | Current source/evidence correction |
|---|---|
| Observability schema suggests richer output files | Current emitter has manifest/HDR/lag/decision samples; no default summary/outcomes/controller-event files |
| Phase 3 “one retry” shorthand | Final max three total permits two sequential retries when no hedge consumes a slot |
| ADR-001 old pending TSan exit criteria | Later investigation and fully instrumented pinned gates supersede that historical status |
| Final retained evidence sounds like final-source provenance | Long soaks are older dirty builds; clean repro has its own base/diff |
| Adaptive name suggests enabled out of box | Compose defaults RR and conservative one-primary method policy |
| Routing distribution suggests winners/all attempts | Generator map is selected primary; winner-kind counters separate |
| Deadline test name mentions queue | Predictor currently supplies zero queue time |

Use source, tests and final scoped evidence before prose. A limitation does not negate a tested invariant; a passing invariant does not fill an unrun environment scenario.

**Trace.** [docs/architecture/15_PRODUCTION_READINESS_REVIEW.md](sources/docs/architecture/15_PRODUCTION_READINESS_REVIEW.md.html#L1), final review disposition, [docs/failures/](sources/index.html) catalog, retained deadline/chaos/overhead evidence, emitter and attempt code.

## 23. SUPPORTED VS UNSUPPORTED

[Open boundary diagram](boundary.html)

![boundary diagram](boundary.svg)

| SUPPORTED / IMPLEMENTED | NOT IMPLEMENTED |
|---|---|
| Linux, C++23, unary gRPC | Streaming RPC |
| Static pool and static addresses | Dynamic service discovery |
| Single router process, in-memory controller | Distributed controller or multi-instance coordination |
| Explicit full-method idempotency policy | Automatic semantic inference or application deduplication |
| Bounded local retries/hedge, best-effort cancellation | Exactly-once remote side effects |
| Local lab artifacts and shutdown metrics | External production telemetry stack |
| Compose laboratory | Kubernetes integration |
| Insecure laboratory channels | Production mTLS/authentication policy |
| Single topology/local network | Cross-region routing |

“Production-readiness” in the project names a validation/hardening phase. Its recorded conclusion is scoped PASS_WITH_LIMITATION; it is not a claim that these unsupported capabilities exist.

**Trace.** [proto/traffic.proto](sources/proto/traffic.proto.html#L1), current service/control code, Compose/configuration, [docs/architecture/15_PRODUCTION_READINESS_REVIEW.md](sources/docs/architecture/15_PRODUCTION_READINESS_REVIEW.md.html#L1). Evidence is scoped to the implemented laboratory boundary.

## 24. TOP DESIGN DECISIONS

| # / problem | Alternatives → decision and reason | Tradeoff | Source / test / evidence |
|---|---|---|---|
| 1 Demand measurement | Closed loop vs independent open-loop schedule → preserve intended arrivals and reveal lag | Driver can saturate; must invalidate | arrival/loadgen source; schedule/HDR tests; lag/manifests |
| 2 Overload | Accept/queue all vs fail-fast adaptive logical gate → bound useful-work occupancy | Rejects may include useful work | phase2 gate/AIMD; permit/AIMD tests; overload and negative deadline result |
| 3 Read/update contention | Global mutable read lock vs immutable versioned snapshot → safe cheap concurrent reads | Snapshot staleness and per-replica sampling skew | Phase2Controller; publication race tests; microbenchmarks |
| 4 Retry/hedge lifecycle | Scattered reactor paths vs central AttemptManager → one terminal machine and bounded counts | Manager synchronization/lifetime complexity | services manager; deterministic races; phase3 evidence |
| 5 Amplification | One combined budget vs separate hedge/retry buckets → independently bound speculation and replacement | Local budgets do not coordinate routers | budget header/tests; outage/hedge records |
| 6 Semantic safety | Infer from names vs explicit conservative MethodPolicy → operator must assert duplicate safety | Policy mistakes remain application risk | policy header; non-idempotent test; config matrix |
| 7 Occupancy accounting | Permit per attempt vs one logical permit + separate leases → logical request safety and actual replica load both visible | Up to two active attempts per permit; late drain matters | lease/permit manager tests; attempt summaries |
| 8 Slow-loser learning | Treat CANCELLED as failure or completed sample vs censored lower bound → retain slowness without false fault/success | Needs enough fresh censored evidence; separate deadline estimator | ReplicaState tests; straggler behavior |
| 9 Cancellation | Assume synchronous stop vs best-effort TryCancel + owned callback drain → remote cooperation not assumed | Remote work may persist; two-phase shutdown | aware/ignoring, drain tests; post-cancel evidence |
| 10 Reproducibility/fault safety | System dependencies/unverified injections vs pinned instrumentable sources and verified container cleanup | Build cost, dependency overhead, lab restrictions | ADR-001; TSan positive control; clean repro and chaos cleanup |

These decisions are defended by contracts and counterexamples, not by claiming every benchmark improved. AIMD's simple additive/multiplicative rule is understandable and bounded, but target/error thresholds and deadline prediction need workload-specific validation.

## 25. IMPORTANT BUG STORIES

These are recorded investigations/review repairs; do not present all of them as deployed production incidents.

| Story | Symptom → root cause → repair | Regression / lesson |
|---|---|---|
| Recovering replica bypassed all-slow suppression | A stale fast Recovering estimate could prevent suppression despite being ineligible as hedge target → suppression and selection candidate sets differed → Healthy-only suppression scan | [HedgeIsSuppressedWhenOnlyFastReplicaIsRecovering](sources/tests/integration/attempt_management_test.cc.html#L955); predicates must use compatible eligibility sets |
| Late callback / borrowed reactor lifetime review | Logical completion can precede loser callback tail → borrowed server state must not be accessed after finish → owned request/response/completion state plus callback-drain protocol | late-loser/drain tests; logical terminal is not object destruction |
| Stale decision-time deadline | Callback entry time could allow success after budget expired at decision → check current time at terminal/dispatch fence | [DeadlineDecisionUsesCurrentTimeBeforeLatePrimarySuccess](sources/tests/integration/attempt_management_test.cc.html#L2573); time checks belong at commit points |
| Secondary disturbed primary sequence | Hedge/retry selection could advance primary round-robin/probe behavior → independent secondary selection path | [SecondarySelectionDoesNotAdvancePrimaryRoundRobin](sources/tests/integration/attempt_management_test.cc.html#L1277); speculative choices must not silently perturb primary policy |
| Unsupported p999 reporting | Sparse historical tails looked precise → current threshold raised to one million samples | [P999IsOmittedUntilTailHasEnoughSamples](sources/tests/unit/histogram_test.cc.html#L53); sample size is part of a metric contract |
| Cleanup evidence gaps | Older fault cleanup could ignore qdisc/stresser failures → verify removal and scoped identity | Phase4 cleanup events/review; attempted cleanup is not verified cleanup |
| Clean runner bootstrap omission | Canonical runner expected debug dependency build already configured → add debug configure step | Retained code-only rerun; a gate must work from its stated starting state |
| Sanitized timing fixture | “Fast” replica under ASan reached ~30.7 ms p95 above old 20 ms threshold → fixture target widened to 60 ms with 100 ms slow replica and diagnostics | Five retained ASan passes; test timing assumptions differ from production invariants |
| TSan build address mapping | Instrumented protoc encountered unexpected memory mapping → apply process-level `setarch` ASLR handling to build and tests | No global sysctl mutation; investigate tool environment separately from data races |

### gRPC / Abseil TSan investigation

Original system gRPC 1.51.1 / Abseil 20220623 / protobuf 3.21.12 startup reports occurred around [BuildAndStart](sources/src/app/services.cc.html#L2277), before ARTC callbacks. A standalone reproduction without ARTC produced reports in 30/30 runs: 22 GraphCycles, 8 epoll. This established dependency/runtime involvement, not an ARTC handler race.

The system dependency mixture was not fully instrumented. Fully instrumented old-source trials produced 124/130 clean runs and six **different** Waiter::Post/LowLevelAlloc signatures. That does not prove the exact original GraphCycles report was a particular source bug; mapping/interceptor/instrumentation conditions matter.

Pinned fully instrumented gRPC 1.84 / Abseil 20250512 / protobuf 35.1 ran 130/130 clean trials. An intentional-race positive control was detected (exit 66), health startup ran 30/30 clean, and the historical Phase 1 26-test gate passed. Final focused suite is now 49 TSan tests. No blanket suppression is used to manufacture clean results.

There was a measured tradeoff in a historical matched 10-second 1,000-RPS comparison: router p99 system 1.065 ms versus pinned 1.736 ms; generator CPU 20.92% versus 27.89%. That generator CPU is not dependency/router CPU attribution. The decision improved testability/reproducibility; it was not a free performance win.

**Trace.** [docs/failures/](sources/index.html), [docs/architecture/ADR-001_PINNED_GRPC_DEPENDENCIES.md](sources/docs/architecture/ADR-001_PINNED_GRPC_DEPENDENCIES.md.html#L1), pinned CMake/bootstrap configuration, retained TSan investigation/repro logs and [artifacts/evidence/phase4/reproducibility/](sources/index.html). Review files record which reports were confirmed/repaired versus clarified contracts. The permit-accounting callback-tail discussion clarifies a contract; do not invent an additional fix.

## 26. INTERVIEW MODE

### 30 seconds

“ARTC is a C++23 unary gRPC router for tail latency and overload experiments. It routes across three static replicas using bounded latency/health/load evidence, optionally controls logical concurrency with AIMD, and rejects requests unlikely to fit their deadlines. Explicitly idempotent methods can use budgeted hedges or retries under a central attempt manager capped at three total and two active attempts. I validated lifecycle races, instrumented dependencies, open-loop load and container faults, and kept negative results and readiness limitations visible.”

### 2 minutes

“An RPC gets a monotonic remaining budget, optional deadline-feasibility check and one logical admission permit. Selection uses an immutable controller snapshot plus live replica inflight. The manager starts a primary; safe opt-in policies can add one hedge or sequential retries with separate process-wide buckets. One mutex-protected terminal transition chooses the result, cancels losers and stops timers; late callbacks still own state, record observations and release leases. A separate callback drain protects shutdown.

“Replica observations are bounded, success latency uses EWMA/rolling p95, and cancelled hedge losers provide recent lower bounds rather than false failures. A controller tick updates health, probes recovery through real requests and publishes AIMD limits. Local stragglers can be routed around; a shared B slowdown needs admission and hedge suppression because every A depends on B.

“My load generator schedules independently, measures scheduled latency and driver lag, and invalidates saturated/accounting-broken runs. A matched short straggler experiment cut p99 from 154.751 to 9.519 ms with 1.333× attempts. The long healthy soak is primary-only and from an older dirty build, so I do not claim final multi-attempt leak proof. Deadline admission also reduced goodput in one valid comparison. The system is a single-process static unary lab, not a distributed production controller.”

### 5-minute whiteboard

1. **0–45 s:** client → router → A1/A2/A3 → optional B; draw deadline and one logical result.
2. **45–105 s:** inside router: context → feasibility → permit → snapshot/live-inflight selector → manager. Explain no admission queue, strict fit and second-fastest estimate.
3. **105–165 s:** draw P/H/R branches; three-total/two-active, explicit idempotency, distinct Healthy secondaries, separate token buckets; winner/cancel/late callback.
4. **165–225 s:** feedback loop: bounded observations → health/AIMD tick → immutable snapshot/gate. Draw local A2 straggler versus shared B bottleneck.
5. **225–270 s:** ownership: manager shared with backend reactors, weak timers, RAII leases/permit, terminal guard and callback drain; deterministic race tests.
6. **270–300 s:** scheduled arrivals/lag validity, measured tradeoff, negative deadline outcome and unsupported boundaries. Use a claim's exact artifact, not a README headline.

### 20 likely deep questions

| # / Question | Short answer | Deep answer / exact reference / evidence |
|---|---|---|---|
| 1 Why not round robin? | It ignores health/latency/load. | Adaptive score combines normalized latency, live load, error EWMA and health, plus exploration. [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1), selector tests, policy matrix is single-trial only. |
| 2 Why logical permits? | Bound admitted user work independently of attempts. | One permit with per-attempt leases; permit persists through active loser accounting. [src/app/services.cc](sources/src/app/services.cc.html#L1), permit/drain tests and attempt summaries. |
| 3 How are deadlines propagated? | Monotonic remaining budget with caller wall cap. | Saturating conversion, strict feasibility and live dispatch rechecks. [src/control/phase2.cc](sources/src/control/phase2.cc.html#L1), RequestContext boundary tests, negative deadline evidence. |
| 4 What is the feasibility estimator? | Second-fastest successful p95/EWMA plus margin. | Fastest if one; cold 1 ms; queue zero; censored floors excluded. Feasibility tests; all-slow zero-attempt manifest. |
| 5 Why AIMD? | Simple bounded feedback with quick reduction. | ≥16 samples, error or latency threshold: ×0.7 else +2, 1–512. [Phase2Controller](sources/tests/unit/phase2_test.cc.html#L335); AIMD tests; oscillation shows limitations. |
| 6 How does selection learn a cancelled straggler? | Recent censored lower bounds. | Cancellation latency is lower bound, not success/failure sample; p95 floor needs four fresh entries, 5 s TTL. `ReplicaState::observe`, censored tests. |
| 7 Hedge versus retry? | Hedge overlaps; retry replaces failed active group. | One hedge; retries only with active count zero; hard total/active ceilings. [AttemptManager](sources/tests/integration/attempt_management_test.cc.html#L2711), primary/hedge/final-retry tests. |
| 8 How prevent storms? | Admission, independent buckets and hard caps. | Process-wide continuous refill, committed-dispatch token consumption, no refund, deadline/suppression fences. Budget concurrent tests; outage 1.015× aggregate. |
| 9 Why explicit idempotency? | Duplicate effects need application permission. | Exact full-method policy; unknown conservative; no dedup or semantic inference. `attempt_policy.h`; non-idempotent integration/config matrix. |
| 10 Exactly once how? | One terminal transition and one Finish guard. | Manager mutex serializes Active→Completed; atomic completion CAS; late callbacks account only. [finish_locked](sources/src/app/services.cc.html#L832), simultaneous/stale callback tests; not exactly-once backend effects. |
| 11 Does cancellation stop backend work? | Only best effort. | TryCancel transport cooperation; ignoring server may continue after client callback. aware/ignoring backend evidence 532 vs 9,389,720 μs. |
| 12 How do replicas recover? | Cooldown then bounded real probes. | Unavailable→Recovering; useful successes restore Healthy; failure sends back. `phase2.cc`, probe/health tests; recovery manifest. |
| 13 Why immutable snapshots? | Safe coherent reads without mutable-controller read locks. | Atomic shared ownership release/acquire, versions, old-reader lifetime; live inflight separate; no global sample transaction. Publication race test; microbenchmarks. |
| 14 Shared B slowdown? | Rerouting cannot remove shared bottleneck. | Absolute AIMD, feasibility and all-Healthy-slow hedge suppression contain work. A dependency source; downstream/overload evidence. |
| 15 How shutdown avoids UAF? | Closure fence, owned callbacks and drain. | Stop requested outside dispatch lock; shared manager/attempt owners, weak timers, reactor destruction before drain-complete. services/lab_main; shutdown/drain tests; real heavy SIGTERM unrun. |
| 16 What is coordinated omission? | Waiting before sending hides intended arrivals. | Independent schedule, scheduled latency and lag; constructor/cap timing nuance. loadgen/arrival source, lag validity and hist tests. |
| 17 Can pooled p99 mislead? | Yes: rejection population changes it. | Report status/goodput/attempts, not just pooled percentile; no success-only histogram retained. Overload 91.555% rejects. |
| 18 What does TSan clean mean? | No detected races in instrumented covered runs. | Fully instrument dependencies, positive control, distinguish original/different signatures; logical invariants require deterministic tests. ADR/failure logs; final 49 focused tests. |
| 19 Strongest result and strongest caveat? | Matched straggler hedge win costs extra work. | 154.751→9.519 ms p99, 1.333×; primary-only dirty-build soaks and negative deadline goodput prevent universal claims. Exact manifests section 21. |
| 20 What next before broader deployment? | Close recorded validation gaps and define deployment contracts. | Real workloads/idempotency, active-load process shutdown, long multi-attempt soak, repeated comparisons, telemetry/security/discovery/fleet design. NOT IMPLEMENTED/NOT RUN; readiness/failure catalog. |

## 27. ONE FINAL “HOW EVERYTHING CONNECTS” DIAGRAM

[Open connects diagram](connects.html)

![connects diagram](connects.svg)

The mental model is **protect → select → execute bounded work → complete once → learn → verify**.

A deadline bounds time. A permit bounds admitted logical occupancy. A lease tracks actual replica occupancy. Policy bounds semantic safety. Tokens and attempt caps bound amplification. A manager terminal transition bounds externally visible completion. Shared ownership and callback drain bound lifetime hazards. Bounded observations and snapshots connect past outcomes to future decisions. Open-loop artifacts and fault cleanup distinguish intended experiments from valid evidence.

When debugging, ask in order: **Was the run valid? Was the request rejected or admitted? Which primary was selected? Which attempts actually started? What terminal event won? Did cancellation stop remote work? What did the controller learn? Does the artifact support the claim?** Follow the diagram's source links and the matching tests before concluding.

---

### Audit and navigation

- [Recursive scan ledger](scan-ledger.json): tracked authored files, hashes and scan scope.
- [Source index](sources/index.html): frozen, line-numbered repository snapshots with GitHub revision links.
- [Evidence index](evidence-index.html): retained manifests and raw-file availability.
- [Diagram delivery index](delivery-index.json): individual validation/render/browser-check results.
- [Master diagram](master.html): source-linked runtime map.

This guide adds explanatory artifacts only. It does not modify ARTC implementation, configuration or tests.
