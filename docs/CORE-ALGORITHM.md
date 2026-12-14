# Core algorithm: capability vectors, task weights and matching

This document describes the v0.1.18 implementation. The scoring formula remains unchanged from v0.1.7: convert recorded benchmark components into comparable capability groups, obtain an explicit task-weight profile, and rank configurations while keeping missing evidence visible. Router returns a model/effort recommendation; the main agent owns tool choice, execution and same-model repair with a fresh worker. Earlier execution guards, tickets and admission checks are no longer part of this boundary. A [recorded demonstration](demos/2026-10-30.md) exercised one recommendation-to-plugin delivery workflow, with a user-checked example. It is not a comparative performance experiment or a validation of every execution path.

The benchmark measurements and category proportions come from retained Artificial Analysis (AA) material. The grouping, fixed transforms, missing-data policy, task-profile contract and routing calculation are implemented in this project. Weighted averages, dot products and ridge regression are established methods; they are not claimed as new mathematical algorithms.

The project author proposed replacing the initial nine-dimensional representation with four capability groups. Model-vector construction, task weights and the matching interface were updated around that shared representation. This was an architectural redesign informed by AA's categories, not a learned projection of the old nine-dimensional vectors. No comparative experiment has established that four dimensions outperform nine.

## 1. Model capability vectors

Each exact model/effort configuration has a vector:

$$
\mathbf{m}=(A,C,K,S)
$$

The dimensions are agentic work, coding, knowledge/document work and scientific reasoning. Each observed component lies in $[0,1]$. **A model vector does not need to sum to one:** these are capability scores, not a distribution over abilities.

The builder reads an exact AA model ID from the candidate configuration and its saved benchmark record. It records the source fields and transforms alongside each result. Different efforts have separate records; no cross-effort copying or interpolation is performed.

### Normalize the source components

For Briefcase Elo (and historical GDPval Elo), the implementation uses the fixed project mapping:

$$
e(x)=\min(1,\max(0,(x-500)/2000)).
$$

Other recorded rates must already be fractions in $[0,1]$. The builder does not guess percentage units. The Omniscience non-hallucination component is $1-h$, where $h$ is the recorded hallucination rate.

This is not candidate-pool min-max normalization: adding another candidate does not change the scale. No softmax is used. The saved Intelligence Index is metadata, not an extra input capability.

### Aggregate within the four groups

The current snapshot uses the [AA v5.0.2 benchmark suite](https://artificialanalysis.ai/methodology/intelligence-benchmarking). Its tests are regrouped for this project. The weights below are relative within a group and are divided by the sum in that row. AA’s overall index and group weights are not used as model inputs.

| Dimension | Components and relative weights |
| --- | --- |
| Agentic | AA-Briefcase v1.1 (15), AutomationBench-AA (5) |
| Coding | Terminal-Bench 4.1 (10), FrontierCode-AA 2.0 (15) |
| Knowledge/document | AA-Omniscience v1.1 accuracy (10) and non-hallucination (5), GDP.pdf (5) |
| Scientific reasoning | HLE-Diamond (10), CritPt v2 Hard (10), Terminal-Bench-Science 0.1 (15) |

Elo values are transformed as above; other components are observed fractions. Older snapshots retain their original definitions: scores are not directly comparable across snapshots with different tests. The original v0.1.13 data and formulas remain in [repository history](https://github.com/AshenJyy/GeneralRouter/tree/80b78943fd11cd59e81f0cc3295e281acb281f1b).

If a required component is absent, its entire category remains `null`. The builder records observed weight coverage and neither fills missing values nor renormalizes a partial category. All 19 configurations in the bundled snapshot have the required components.

Implementation: [`profile_vectors.py`](../generalrouter/profile_vectors.py), especially `_normalize`, `_categories` and `build_profiles`; input [`aa-components.v0.1.json`](../data/aa-components.v0.1.json); output [`model-vectors.v0.1.json`](../data/model-vectors.v0.1.json). The offline builder entry point is [`build_model_vectors.py`](../scripts/build_model_vectors.py).

## 2. Task-weight generation and normalization

An ordinary task uses:

$$
\mathbf{t}=(t_A,t_C,t_K,t_S),\qquad t_d\geq0,\quad\sum_d t_d=1.
$$

Unlike a model vector, this vector expresses relative emphasis. The planner generates it using the documented dimension definitions and twelve semantic anchors, records a short rationale and marks the source `planner_estimated`. The profile processor checks the schema, provenance and unit-sum constraint; the matcher divides by the weight sum when forming effective weights. Neither operation deterministically infers the task's true requirements from text.

For the extension repair, the saved profile was:

$$
\mathbf{t}=(0.10,0.85,0.05,0.00).
$$

Most work was DOM/CSS programming. Repairing the display of a scientific paper did not itself require solving a scientific problem. The coding weight of 0.85 is neither a difficulty score nor a predicted success rate. Difficulty is a separate field and is not used by the current scoring function.

The existing four business-task reference fits remain a distinct historical source. They require a matching historical candidate derivation; the current snapshot takes planner-estimated or uncalibrated task profiles. For each reference, the offline implementation fits nonnegative coefficients with an unpenalized intercept:

$$
\min_{b,\,\boldsymbol\beta\geq0}
\frac1n\sum_{i=1}^{n}(y_i-b-\mathbf{x}_i^\mathsf{T}\boldsymbol\beta)^2
+\lambda\sum_d\beta_d^2.
$$

It uses coordinate descent and retains normalized coefficients as reference weights when their sum is positive, with bias and scale recorded separately. The retained setting is $\lambda=0.01$. Four complete model observations per reference are too few to identify general task requirements; these fits are not the source of ordinary coding-task weights and are not evidence of general calibration. No fitting is rerun for this document.

Implementation and contract: [`SKILL.md`](../skills/generalrouter-task-profile/SKILL.md), [`semantic-anchors.json`](../skills/generalrouter-task-profile/references/semantic-anchors.json), [`task-profile.schema.json`](../skills/generalrouter-task-profile/references/task-profile.schema.json), [`normalize_profile.py`](../skills/generalrouter-task-profile/scripts/normalize_profile.py), and the historical [`calibrate.py`](../skills/generalrouter-task-profile/scripts/calibrate.py).

## 3. Effective weights and candidate scores

The current policy blends the task weights with a general prior:

$$
\mathbf{p}=(0.30,0.20,0.30,0.20),\qquad
q_d=(1-\alpha)\frac{t_d}{\sum_jt_j}+\alpha p_d,
\quad\alpha=0.40.
$$

This retains some general capability emphasis even for a concentrated task profile. The 0.40 setting is a fixed project policy, not a learned optimum. The extension example yields:

$$
\mathbf{q}=(0.18,0.59,0.15,0.08).
$$

An `uncalibrated` profile with four `null` weights uses $\mathbf q=\mathbf p$ directly. Partial-null profiles are not treated as ordinary numeric vectors.

For a model with all four observed capabilities, scoring is a dot product:

$$
score(m)=\sum_dq_dm_d.
$$

For incomplete vectors, let $O_m$ be the dimensions with observed capability values. The scorer computes the observed task-weight coverage and a discounted score:

$$
c_m=\sum_{d\in O_m}q_d,
\qquad
score(m)=\frac{\sum_{d\in O_m}q_dm_d}{c_m}
\left[1-\gamma(1-c_m)\right],
\quad\gamma=0.25.
$$

A candidate with $c_m=0$ is skipped. The numerator is averaged only over observed dimensions; the second term applies an explicit uncertainty discount. With full coverage, this reduces to the ordinary dot product. The discount is a configurable heuristic, not a statistical confidence bound. Category-level missing-data handling in the builder and dimension-level scoring coverage are separate operations.

The output includes the observed score, coverage, missing dimensions and each dimension's contribution. Candidates sort by score, then coverage; a configured preference breaks only exact score-and-coverage ties, followed by a stable ID order. No softmax probability or calibrated success estimate is produced.

Implementation: [`matching.py`](../generalrouter/matching.py), `_effective_weights` and `rank_models`; exact configuration loading in [`capabilities.py`](../generalrouter/capabilities.py).

## 4. Selection-only handoff

From v0.1.13 the highest capability-ranked enabled vector is returned as a model/effort recommendation. Enabled candidates come from the capability dataset. Native allowlists, provider mappings, quota admission, execution state and tickets do not filter the ranking. The core scoring formula above is unchanged.

The main agent resolves that identity through its existing native, Codex or Antigravity tools. Fixed efforts allow a disclosed default. Astra Persistent uses a separate measured vector and requires Responses with the hosted clock and no effort. Router does not invoke, authorize or prevent those calls. Dependency order and same-model repair with a fresh worker belong to the main agent. No standalone dispatcher callback remains in the core module.

Quota percentages are optional reference data, not capacity guarantees or scoring terms. Cost, latency and task difficulty are not current scoring terms. A selection does not establish actual invocation or successful acceptance. Passive DSH usage can omit external plugin workers; reports retain unknowns and describe observed subtotals.

The v0.1.7 case retained in the repository used a native-allowlist filter: Argon ranked first, while Flash was the only admitted configuration. That historical result is unchanged. In the [2026-10-30 v0.1.13 demonstration](demos/2026-10-30.md), Router recommended Argon/high and the main agent invoked an Antigravity worker. A delivered HTML example was manually checked; the worker's actual model/effort and complete usage remained unconfirmed. This demonstrates one workflow, supplies no new performance comparison and does not exercise the same-model repair branch.

Implementation: [matching](../generalrouter/matching.py), [selection bridge](../generalrouter/host_bridge.py), [DSH tools and passive observations](../dsh-generalrouter/index.mjs).
