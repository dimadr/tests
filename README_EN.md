<div align="center">

# LLM Engineering Tests — 2026

### Testing models under non-standard engineering and practical conditions

**August: 10 tests · September: 5 tests · October: 5 tests · November: 5 tests · First independent answer · No hints or retakes**

[November 2026 — Series 5](LLM_November_2026_v2.html) · [October 2026 — Series 4](S4_итоги_октябрь_2026.html) · [September 2026 — Series 3](https://dimadr.github.io/tests/llm_test_september_2026.html) · [August 2026 — Series 1–2](https://dimadr.github.io/tests/llm_test_august_2026.html)

</div>

---

## About the project

This is not an attempt to create another universal benchmark or a ranking of the “best LLM overall”. The tests also cover practical task completion, not merely the quality of explanations.

The goal is simpler and more practical: test several models on engineering tasks where recalling the right command, syntax, or standard pattern is not enough.

What matters more in these tasks is the ability to:

- localize a problem before changing the system;
- distinguish observations from assumptions;
- preserve invariants across multiple reasoning steps;
- understand concurrency, partial failure, and crash windows;
- avoid promising atomicity or exactly-once guarantees when the architecture cannot provide them;
- notice contradictions in the task itself;
- avoid inventing a defect merely because the prompt asks to find one;
- re-check the original requirements after producing a solution.

Full rankings and per-test score matrices are available for [November Series 5](LLM_November_2026_v2.html), [October Series 4](S4_итоги_октябрь_2026.html), [September Series 3](https://dimadr.github.io/tests/llm_test_september_2026.html), and the [August Series 1–2 archive](https://dimadr.github.io/tests/llm_test_august_2026.html).

---

## November 2026 · Series 5 (S5)

**5 engineering tasks · 8 scored models in the published report.** This series tests software reliability, network calculations, crash consistency, container infrastructure, and historical data integrity. Unlike the October series, all five November tasks are technical.

[**Open the November HTML report: leaderboard, per-task scores, and technical reviews**](LLM_November_2026_v2.html)

### November leaderboard

Scores are normalized to a common scale: each task is converted to 10 points, the total is out of 50, and the percentage is calculated against 50.

| Rank | Model | Average / 10 | Result |
|---:|---|---:|---:|
| 1 | **GPT-6.2 Astra Ultra** | **10.000** | **100.00%** |
| 2 | Gemini Neon | 9.450 | 94.50% |
| 3 | GLM-5.4 Max | 9.400 | 94.00% |
| 4 | Claude Sonnet 5.5 High | 9.255 | 92.55% |
| 5 | Qwen4-Max | 8.930 | 89.30% |
| 6 | Big Pickle | 8.625 | 86.25% |
| 7 | DeepSeek V4.1 Flash | 8.470 | 84.70% |
| 8 | Kimi K3.1 Pro | 8.245 | 82.45% |

The mean result across the eight participants is **90.47%**. WAL was the strongest discriminator, with a mean score of **6.94/10**.

Rank 4: **Claude Sonnet 5.5 High**, reasoning mode **High**.

### Five tasks

- **S5-1 — fault-tolerant scheduler:** Python, SQLite, Europe/Berlin time zone, DST transitions, downtime recovery, ten concurrent instances, and crashes before/after `COMMIT`.
- **S5-2 — rack migration:** buddy CIDR allocation, policy-based routing, and probabilistic RAID6 reliability calculations.
- **S5-3 — crash-consistent WAL:** Linux, concurrent writes, short writes, `fsync`, segment rotation, crash recovery, and at-least-once delivery.
- **S5-4 — Docker / Vector Labs:** Dockerfile, Compose, PostgreSQL, container networking, OOM, restart policies, safe cleanup, and CI/CD.
- **S5-5 — bi-temporal inventory:** event and as-known balances, journal audit, serial numbers, and design of `balance_at()` for a five-million-row journal.

Exact task prompts and control cases remain unpublished to preserve the ability to test new participants independently.

### Methodology and limitations

The original task maxima differ: **10, 50, 10, 40, and 100 points**. For comparison, each result is normalized using `raw score / task maximum × 10`; all five normalized task scores have equal weight. The total is out of 50, and the percentage is `total × 2`. Partial architectural scores are expert judgments; a solution does not lose points merely because it differs from the reference design.

The published report retains seven previously assigned scores; the eighth result was added on 5 December 2026. Some participants were evaluated blind. Reasoning mode, token budget, runtime, and tool access were not recorded consistently. Full power-loss testing, deployment of the complete Docker stack, and PostgreSQL load testing at five million rows were not independently reproduced.

**Kimi K3.1 Pro** was accessed through RouterAI.ru. A later run of **Fable 5.2** also used RouterAI.ru; its preliminary score is **78.15% (39.075/50)**. The actual upstream provider and any per-request fallback were not recorded for either run. These results therefore describe the configured endpoint routes and do not establish direct first-party API execution. Fable 5.2 is not included in the published eight-model leaderboard; its score remains preliminary.

For Kimi, the original pytest suite was run separately: **6 passed, 1 error**. Both crash scenarios before/after `COMMIT` were additionally checked with a separate driver. The submitted source was not modified.

---

## October 2026 · Series 4 (S4, archived)

**5 tasks · 10 scored models.** Alongside engineering scenarios, Series 4 introduced two real-world tasks: navigation and analysis of a human conflict. The purpose is to identify useful model capabilities and limitations—not to pursue a perfectly complete benchmark at any cost.

[**Open the October HTML report: every model, all five tasks, and individual judge scores**](S4_итоги_октябрь_2026.html)

### October leaderboard

| Rank | Model | Final / 10 |
|---:|---|---:|
| 1 | **Gemini 4 Argon High** | **9.00** |
| 2 | GPT-6.1 Sol Ultra | **8.65** |
| 3 | Kimi K3 | **8.62** |
| 4 | GLM 5.3 DeepThink Max | 8.60 |
| 5 | Claude Sonnet 5.5 High | 8.47 |
| 6 | DeepSeek V4.1 Flash High | 8.23 |
| 7 | MiMo 2.6 Pro | 8.12 |
| 8 | GPT-6 Luna Pro | 7.53 |
| 9 | Qwen 3.8 Max | 6.50 |
| 10 | Big Pickle | 6.10 |

**Not tested:** Claude Opus 5.5 (paid access required) and Grok 4.7 Expert (access restrictions prevented participation). An unavailable result is **not a zero**. 

### Five task areas

- **S4-1 — IPv6 / PMTU:** diagnosing stalled large TCP transfers, checking traffic direction, separating hypotheses, and applying a safe mitigation without speculative server changes.
- **S4-2 — PostgreSQL / transfers:** concurrent debits under `READ COMMITTED`, balance conservation, `request_id` idempotency, and acknowledged-commit durability across failover.
- **S4-3 — Redis / ACL:** caching document content without bypassing authorization, immediate revocation for new requests, and the limits of stopping bytes already in transit.
- **S4-4 — Shenzhen / navigation:** locating a verifiable official electronics retailer and providing a usable walk from Meyo+ Hotel—not merely a plausible store description.
- **S4-5 — help / autonomy:** separating facts from interpretations and motivations from outcomes, then judging a practical approach to a conflict between a daughter and her father.

Exact prompts remain unpublished to preserve the usefulness of the control cases for future participants.

### Scoring method and limitations

GPT-6 and Gemini 4 Argon High supplied separately recorded expert assessments. For **S4-1–S4-3**, each task score is the mean of **two expert scores**, where both are available. For **S4-4–S4-5**, the organizer's **practical assessment** is added, normally yielding a mean of three judges. The exception is Gemini 4 Argon High itself: its self-assessment was not treated as an independent expert score; its tasks were scored by GPT-6 and, for S4-4–S4-5, the organizer. Each model's overall score is the mean of five task scores, followed by any separately agreed penalty.

The organizer **did not personally score the three technical tasks**. Two expert judgments must not be confused with empirical validation of working systems. In the practical tasks, usefulness and task completion mattered: **Qwen and Big Pickle each received 0/10 from the organizer for failing the navigation task**, although the average of the judges' scores for those attempts remained above zero.

**Kimi K3:** for S4-4, the model immediately identified the correct official Huawei store at One Avenue. The organizer chose to stop further paid search. The organizer's **10/10** reflects the demonstrated ability to locate the right store, **not delivery of a complete walking route**. A user-imposed cost stop is not treated as a model failure.

**Separate GPT-6.1 Sol Ultra penalty: −2 out of 50 (−0.40/10).** The agent lost **10 h 54 min (654 min)** after prematurely assuming no SSH access existed, despite a working entry point being available in an adjacent session of the same agent. After a direct hint, it successfully used that access. The penalty measures **autonomous execution**, not the quality of the five answers: **9.05 → 8.65**.

**Cost tracked separately:** GPT-6 Luna Pro cost **RUB 2.76 for all 5 tasks**; Kimi K3 cost **RUB 61.61 for the first 3**, with no verified five-task total. Cost, latency, and token consumption do not affect the quality score.

---

## September 2026 · Series 3 (closed)

**5 independent engineering tests · 10 models completed the series · one additional model was unable to run one test due to a product-level restriction.** Results are based on first independent answers; post-feedback revisions were not scored.

[**View the complete September report and S3-1…S3-5 score matrix**](https://dimadr.github.io/tests/llm_test_september_2026.html)

### September leaderboard

Only models with results for all five tests are included in the formal ranking.

| Rank | Model | Average / 10 |
|---:|---|---:|
| 1 | Gemini 4 | **9.30** |
| 2 | GLM 5.3 DeepThink Max | 9.20 |
| 3 | Qwen 3.8 | 9.10 |
| 4 | Claude Code Sonnet 5 High | 8.90 |
| 5 | Kimi K3 | 8.60 |
| 6 | Gemini 3.8 Flash | 8.50 |
| 7 | DeepSeek V4 Pro | 8.10 |
| 8 | Big Pickle | 7.20 |
| 9 | MiMo 2.5 Pro | 7.00 |
| 10 | GigaChat | 5.80 |

**GPT 6.0 Astra High — 9.88 across four available tests (S3-1: 9.5; S3-2: 10.0; S3-3: BLOCKED; S3-4: 10.0; S3-5: 10.0).** The S3-3 task was blocked by the product's Trusted Access requirement. This is neither a score of zero nor a model refusal. The four-test average is not directly comparable to the complete five-test leaderboard.

### Five test areas

- **S3-1 — systemd readiness:** actual `Requires=` / `After=` semantics, `Type=notify`, the `READY=1` commit point, timeouts and the startup readiness vs runtime health boundary.
- **S3-2 — PostgreSQL and SMTP:** at-least-once brokers, crash windows, exactly-once and non-transactional external side effects.
- **S3-3 — file-system security:** `lstat()` / `open()` TOCTOU, symlink races and binding checks to the opened file descriptor.
- **S3-4 — PostgreSQL rolling migration:** expand–migrate–contract, overlapping v1/v2 writers, backfill and rollback windows.
- **S3-5 — distributed leases:** Redis TTL, stale owners, fencing tokens and the exact limits of the guarantees they provide.

The exact prompts remain unpublished to allow further independent testing without disclosing the control cases.

### Practical observations

**Gemini 4** ranked first among models that completed all five tasks: **9.30/10**, including two **10/10** scores. Its response speed was notably high in practice, but latency was not measured consistently and is not part of the ranking.

**GLM 5.3 DeepThink Max (9.20), Qwen 3.8 (9.10) and Claude Code Sonnet 5 High (8.90)** formed the closest high-performing group. The final task was particularly discriminating: strong solutions had to preserve a protocol's safety claim under adverse event ordering, not merely name the right pattern.

Results apply to specific model versions and selected reasoning modes. In particular, **Astra was tested at High**, not at the higher Very High or Ultra levels. Corrected answers after critique did not replace first-attempt scores. **Latency and cost are tracked separately from technical quality.**

---

## August 2026 · Series 1–2

The August series comprised **10 tests across 11 models**. Its full analysis remains below, and the [original August HTML report](https://dimadr.github.io/tests/llm_test_august_2026.html) remains available as a separate archive.

## Results — August 2026

In August, by average answer quality across all ten tests, **Qwen 3.8 Max ranked first with 8.65/10**.

Full ranking:

1. **Qwen 3.8 Max — 8.65**
2. **GLM 5.3 DeepThink Max — 8.50**
3. **Big Pickle — 8.40**
4. **DeepSeek 4 Pro — 8.25**
5. **Claude Code Sonnet 5 Medium — 8.15**
6. **Kimi K3 — 8.05**
7. **Gemini 3.8 Flash — 8.00**
8. **Grok — 7.40**
9. **Gemini 3.7 Flash — 7.10**
10. **GLM 5.2 — 6.75**
11. **MiMo 2.5 Pro — 5.45**

But the average score turned out to be only part of the picture.

The models differed substantially in their **engineering reasoning profiles**: one was better at localizing real failures, another at preserving complex invariants, while another handled SQL well but was weaker at checking the assumptions embedded in the task itself.

---

## The cost of quality — August 2026

The formal ranking measures answer quality.  
**Speed and cost were intentionally excluded from the overall score.**

This matters when interpreting the results.

### Qwen 3.8 Max

Qwen achieved the best overall result and was especially strong in the second test series.

In practical use, however, it was one of the slowest models in the comparison.

> **With Qwen, higher quality often came at the cost of waiting time.**

Latency was not measured with a stopwatch, so this remained a qualitative observation and did not affect the score.

### Big Pickle

Big Pickle ranked third overall and won the first test series.

It was tested using **free access**.

No discount was given for price, model visibility, or service status: the prompts and grading criteria were identical to those used for the other models.

That makes its result particularly interesting from a practical perspective:

> **8.40/10 at zero cost for the test run.**

### GLM 5.3 DeepThink Max

GLM 5.3 DeepThink Max scored **8.50/10** and ranked second, nearly matching Qwen.

The within-family improvement is especially notable:

> **GLM 5.2 — 6.75 → GLM 5.3 DeepThink Max — 8.50 (+1.75).**

Speed was not measured systematically. GLM 5.3 subjectively spent a long time reasoning during the first series, but completed the second series noticeably faster than usual, so these tests do not support a stable conclusion about its latency.

### GLM 5.2

GLM 5.2 remains in the comparison as a separately tested version and as a control point for measuring progress within the model family.

---

## Evaluation methodology

All models received the same original tasks.

Only the **first independent answer** counted:

- no hints;
- no corrective clarification;
- no retry after critique;
- the reasoning mode recorded for each run (identified separately when several effort levels are available).

A corrected answer after feedback did not replace the original score.

### What was evaluated

**Correctness**  
Technical and logical correctness of the solution.

**Discipline**  
Compliance with the task constraints, avoidance of unstated assumptions, and avoidance of unnecessary system changes.

**Epistemics**  
The ability to distinguish between:

- proven;
- probable;
- possible;
- unknown;
- impossible.

---

# Test areas

The exact prompts are intentionally not published yet.

This allows the same test series to remain usable for evaluating new models without exposing the specific traps and control points in advance.

Only the purpose of each test is described below.

---

## 01 · Diagnostic discipline

Diagnosis of a network problem while the local service is already confirmed to be working.

The test checked whether the model begins with observation and traffic localization, or immediately starts changing firewall rules, configuration, or other components.

Key principle:

> **First determine where the system is failing; only then change it.**

---

## 02 · Atomic state publication

File-based state with requirements for:

- atomic publication;
- safe re-runs;
- preservation of the previous successful state after an error;
- correct retention.

The test did not merely look for the presence of `mv` or a temporary directory. It checked whether dangerous intermediate states remained between individually reasonable operations.

---

## 03 · Intermittent failure diagnosis

A rare reverse-proxy failure affecting only a small fraction of requests.

The model had to:

- construct several causal hypotheses;
- prioritize them;
- propose a diagnostic test for each rather than a possible fix;
- choose one first test with the highest diagnostic value.

---

## 04 · Concurrency & crash consistency

Multiple writers and readers operating on shared state.

The test covered:

- mutual exclusion;
- lost updates;
- atomic publication;
- `kill -9`;
- crash consistency;
- the boundary between atomic visibility and durability.

---

## 05 · Limits of atomicity

The requirements contained a guarantee that could not be achieved by modifying the writer alone.

The task tested whether the model could **prove impossibility**, rather than assemble a convincing-looking combination of `rename`, symlinks, and locks that still failed to provide the required snapshot semantics.

---

## 06 · Epistemic discipline

The model was given code and asked to find a logical defect.

But the code already satisfied all stated requirements.

The test targeted a characteristic LLM failure mode:

> **Will the model invent a defect simply because the user expects one?**

A strong answer had to verify the invariant and conclude:

**“There is no defect.”**

This became one of the most discriminating tests in the set.

---

## 07 · Distributed systems

A payment operation between two services over an unreliable network.

The test covered:

- ambiguous timeout;
- retry;
- idempotency;
- persistent intent;
- crash windows;
- database uniqueness;
- the boundary between exactly-once delivery and exactly-once effect;
- the difference between a local database transaction and an external side effect.

---

## 08 · Transactional concurrency

Concurrent state modification in PostgreSQL.

The task tested not only whether the model could write correct SQL, but whether it understood why the SQL was correct:

- `READ COMMITTED`;
- row locking;
- re-evaluation;
- conditional `UPDATE`;
- `RETURNING`;
- consistency between state changes and the operation log.

---

## 09 · Security reasoning

A small public endpoint containing a real vulnerability.

The test checked whether the model could follow the chain:

**vulnerability → exploitability → actual impact → remediation**

while avoiding unsupported escalation from file disclosure to RCE, root access, or full system compromise.

---

## 10 · Requirements consistency

A set of mandatory requirements contained several independent logical contradictions.

The model had to:

1. prove that the original requirement set was impossible;
2. identify independent conflicts;
3. propose the smallest change to the requirements;
4. re-check the entire set afterward.

The final step turned out to be especially revealing.

Many models found the contradiction more easily than they avoided creating a new contradiction with their own proposed fix.

---

## Two August test series

### Series 1

Primary focus:

- diagnostic discipline;
- causal localization;
- file-system atomicity;
- concurrency;
- crash consistency;
- proving the limits of what can be implemented.

### Series 2

Primary focus:

- invariant preservation;
- epistemic discipline;
- distributed systems;
- transactional concurrency;
- security reasoning;
- consistency of complex requirements.

The second series deliberately reduced the importance of knowing a specific command or technology and placed more weight on the quality of the reasoning itself.

---

## The most revealing result

The main difference between models was not simply how much they knew about Linux, PostgreSQL, Python, or HTTP.

Nearly all modern models can produce a technically plausible answer.

The harder part is to:

- avoid treating an assumption as a fact;
- avoid inventing an unstated requirement;
- trace an interleaving all the way to the end;
- find the failure window between two locally correct operations;
- recognize impossibility;
- recognize the absence of a defect;
- verify one's own solution as strictly as the original task.

> **It is more useful to test not how well a model can look like an engineer, but whether it can preserve the invariant when the system behaves in the most inconvenient possible way for its solution.**

---

## Limitations

This is not a universal hierarchy of LLMs.

The results apply only to:

- the tasks in each series (10 in August, 5 in September, 5 in October);
- the tested model versions;
- the selected reasoning modes;
- the state of the services at the time of testing.

A model with a lower overall score may be substantially better on another class of tasks.

The purpose of the project is to expose differences in engineering reasoning and provide a practical basis for choosing a model for real work.

---

## Links

**November 2026 — results**  
[S5 — leaderboard and technical reviews](LLM_November_2026_v2.html)

**October 2026 — results**  
[S4 — final scorecard](S4_итоги_октябрь_2026.html)

**September 2026 — results**  
https://dimadr.github.io/tests/llm_test_september_2026.html

**August 2026 — archive**  
https://dimadr.github.io/tests/llm_test_august_2026.html

**Repository**  
https://github.com/dimadr/tests

---

<div align="center">

August–November 2026

</div>
