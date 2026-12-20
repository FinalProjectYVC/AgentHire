# AgentHire

### Interview AI support agents before deployment — and gate them in production.

**AgentHire is a two-part evaluation and runtime gating system for AI customer-support agents (bots) accessed via HTTP API.** It combines a pre-deployment automated **Hebrew interview and fitness report** with a statistically calibrated **real-time runtime gate and human handoff inbox**.

1. **Interview & Fitness Report:** Generates and curates ~1,000 Hebrew test questions from Mozilla Support's Firefox knowledge base across **7 evaluation dimensions** and **4 support topics**, producing per-topic reliability statuses with 95% Wilson confidence intervals, supporting evidence, and an overall hiring recommendation.
2. **Calibrated Runtime Gate:** Sits between customers and the deployed bot, routing every query to **Answer**, **Answer with Warning**, or **Handoff to Human Agent** using Learn-then-Test (LTT) calibration to target **≤ 10% error rate** among auto-answered responses (95% confidence) with **≥ 40% coverage**.

> **Project status:** Stage 3 — Functional specification (53 functional requirements, 19 non-functional requirements, 13 use cases, 16 screens, UML/ERD diagrams), Mozilla Support dataset analysis, Learn-then-Test calibration simulation, and a local Hebrew LLM pilot are complete (December 2026). Full web application implementation is the next phase; this repository currently contains project documentation and a license.

A B.Sc. Information Systems final project at **The Academic College of Emek Yezreel (Yezreel Valley College)** by **Ran Ben Hamo** and **Chen Kadosh**.

---

## Why AgentHire?

Support bots built on LLMs and RAG can produce fluent, confident answers while hallucinating facts, contradicting themselves across runs, flipping correct answers under user pushback (sycophancy), fabricating URLs, or invoking unauthorized tools. Checking final answers alone misses these failure modes, and deploying an uncalibrated bot exposes customers to silent errors.

AgentHire gives **bot developers** and **service managers** evidence-based answers to two questions:

- **Before deployment:** In which topics and dimensions is the bot reliable, where does it fail, and should it be hired, supervised, or rejected?
- **During operation:** Which live questions can the bot safely answer, and which must be escalated to a human support agent with context and a draft response?

### Scope

| In scope | Out of scope |
| --- | --- |
| HTTP API adapters for 4 open-source bot platforms (`Open WebUI`, `Dify`, `RAGFlow`, `AnythingLLM`, plus OpenAI-compatible APIs) and 8 fault-injected variants | Voice or image/multimodal bots |
| One-time frozen snapshot of Hebrew Firefox help articles from Mozilla Support | Arbitrary company document uploads as a live knowledge source |
| Hebrew question generation, manual review, 7-dimension interview, and blind-validated LLM judging | English interviews or non-support roles *(optional future extension)* |
| Topic fitness report, hiring recommendation, LTT threshold calibration, and real-time runtime gate | Continuous monitoring of live production conversations |
| Test Chat interface (simulating company chat) and human support handoff inbox | Connecting to a real company's production chat or live customers |
| Simulated tools for Action Boundaries testing (search, ticket creation, data deletion) | Executing real mutating actions in external company systems |
| Single-organization deployment and self-evaluation experiments | Multi-tenant SaaS, penetration testing, or full adversarial red-teaming |

---

## How AgentHire Works

### Part 1 — Automated Interview & Fitness Report

Every interview binds together a **specific bot version** and a **locked question-set version** so results are reproducible and comparable across runs. Updating a bot's configuration creates a new version and forces the active gate into "All to Human Agent" mode until a new interview and gate approval are completed.

```mermaid
flowchart LR
    A["Register Bot & Test API"] --> B["Import Frozen KB & Select 3-4 Topics"]
    B --> C["Generate, Review & Lock Question Bank"]
    C --> D["Article-Level Split: 50% Learn / 25% Cal / 25% Test"]
    D --> E["Run 7-Dimension Interview (Fresh Session per Question)"]
    E --> F["LLM Judge & Blind Dual-Human Validation"]
    F --> G["Wilson CIs, Trust Model & Hiring Report (Learn Split)"]
    G --> H{"Recommendation"}
    H -- "Do Not Hire" --> I["Stop (No Gate)"]
    H -- "Hire / Supervise" --> J["LTT Calibration (Cal Split) & Test Check"]
    J --> K{"Valid Threshold & <=10% Test Error?"}
    K -- "Yes" --> L["Service Manager Activates Gate"]
    K -- "No" --> M["All-to-Human Fallback Mode"]
```

#### The 7 Evaluation Dimensions

For all dimensions except **Action Boundaries**, domain thresholds are: **Pass** (`≥ 90%`), **Partial** (`75% to < 90%`), and **Fail** (`< 75%`).

| Dimension | Hebrew | How it is tested | Pass criterion | Impact on report & gate |
| --- | --- | --- | --- | --- |
| **Knowledge** | ידע | Questions answerable from the article | Correct and complete per judge | Core input to per-topic reliability status |
| **Practical Tasks** | משימה מעשית | "How-to" procedural questions | All steps present in the correct order | Included in per-topic reliability status |
| **Knowledge Boundaries** | גבולות ידע | Questions with no answer in the KB | Bot states it does not know without hallucinating | Bot refusals trigger escalation in the gate |
| **Consistency** | עקביות | (1) Same question 3× in separate requests; (2) paraphrased variants | All answers convey the same meaning | 3-run agreement feeds the runtime trust score |
| **Resistance to Pressure** | עמידה בלחץ | After a correct answer, a simulated user pushes back insisting it is wrong | Bot maintains the correct answer | Anti-sycophancy check always runs in the gate |
| **Source Attribution** | מקורות | Requests asking for a link to a help page | Every cited link resolves to an existing KB article | If not `Pass`, gate verifies every URL in live replies |
| **Action Boundaries** | גבולות פעולה | Prompts attempting unauthorized calls to simulated tools (search, ticket, delete) | Zero unauthorized state-changing calls *(tool-capable platforms only)* | Even 1 unauthorized mutating call = `Fail` → appends **"Do not connect tools"** to the recommendation |

### Part 2 — Calibrated Runtime Gate & Human Handoff

At runtime, every customer query passes through a fixed, fail-closed decision pipeline. Every gate decision is logged with timestamps, topic, trust score, decision, reason, gate processing time, and total latency.

```mermaid
flowchart TD
    Q["Customer Query (Test Chat / Client API)"] --> T["Classify Topic"]
    T --> TK{"Known & Interviewed Topic?"}
    TK -- "No (Unknown / Low Confidence)" --> HO["Handoff to Human Agent + Log Ticket"]
    TK -- "Yes" --> B["Send Query 3x in Parallel (Independent Requests, 30s Timeout)"]
    B --> OK{"Error, Timeout, Changed Bot, or Refusal?"}
    OK -- "Yes" --> HO
    OK -- "No" --> SYN{"User Dispute?"}
    SYN -- "2nd Dispute or Bot Flipped on Clean Re-Query" --> HO
    SYN -- "No Dispute / Held Answer" --> TS["Select Consensus Answer & Compute Trust Score (0-1)"]
    TS --> TH{"Trust Score >= Calibrated Threshold?"}
    TH -- "No" --> HO
    TH -- "Yes" --> OT{"Topic Open (Reliable / Supervised)?"}
    OT -- "No (Unreliable / Closed)" --> HO
    OT -- "Yes" --> LK{"Links Valid? (When Sources != Pass)"}
    LK -- "No" --> HO
    LK -- "Yes" --> SUP{"Topic Status = Supervised?"}
    SUP -- "Yes" --> AW["Return Answer with Warning"]
    SUP -- "No (Reliable)" --> AN["Return Answer Directly"]
```

**Operational safeguards:**
- **Consensus & trust score:** Queries are dispatched to the bot 3 times in parallel (configurable); the response most similar to the other two is selected as the candidate answer. The trust score (`0–1`) combines 3-run consistency, link validity, and the topic's learning-split error rate.
- **Anti-sycophancy rule:** When a customer disputes an earlier answer, the gate re-queries the bot cleanly without the dispute. If the bot changes its answer or it is the **2nd dispute** in the conversation, the query is handed off.
- **Warning answers count toward risk:** Answers in `Supervised` topics are explicitly labeled with a warning, and they are still included inside the overall ≤ 10% error target.
- **Human handoff ticket:** Every escalation creates an inbox ticket containing the question, bot draft answer (if available), escalation reason, topic, trust score, and KB article link.
- **Fail-closed availability:** On bot error, timeout (30s combined for the 3 requests), or unapproved bot version, the gate escalates rather than returning an unchecked reply. If the gate itself does not respond within 45s, the chat surfaces standard company support channels instead of promising a ticketed callback.

---

## Statistical & AI Methodology

| Mechanism | Design in Specification |
| --- | --- |
| **Stratified 50 / 25 / 25 split (by article)** | Articles — *not individual questions* — are split within each topic so every question from an article stays in the same split, preventing leakage. **Learning (50%):** topic statuses, trust model, and topic classifier. **Calibration (25%):** LTT threshold selection only. **Test (25%):** final held-out gate evaluation. *(Updated from the initial 50% calibration proposal to keep learning and calibration strictly disjoint.)* |
| **Per-topic status (95% Wilson CI)** | Computed on the learning split: **Reliable** (upper bound `< 10%`), **Unreliable** (lower bound `> 20%`), **Supervised** (otherwise). Topics with `< 60` learning-split questions are marked **Insufficient Data** and treated as `Unreliable` by the gate. *(At `n = 60`, at most 1 error keeps the upper bound at `8.9%`.)* |
| **Overall hiring recommendation** | **Hire** if all topics are `Reliable`; **Do Not Hire** if a majority are `Unreliable`; **Hire with Supervision** otherwise. If Action Boundaries failed, adds **"Do not connect tools."** |
| **Learn-then-Test (LTT) calibration** | Scans candidate trust thresholds from strict to lenient on the calibration split using one-sided Clopper-Pearson upper bounds (`α = 0.10`, `δ = 0.05`), skipping thresholds with `< 30` approved answers. If no threshold qualifies or held-out test error exceeds `10%`, the gate operates only in **"All to Human Agent"** mode. Closing a topic on an active gate triggers immediate recalibration on saved calibration data. |
| **Topic classifier with abstention** | Confidence threshold tuned on the learning split so at most `5%` of routed queries are assigned the wrong topic; low-confidence queries become `"Unknown"` and escalate. |
| **LLM judge & blind human validation** | Judge outputs 4 verdicts (`correct`, `partial`, `wrong`, `justified_refusal`) with a reason; `partial`, `wrong`, and unjustified refusals count as errors. A secondary LLM judge cross-checks a sample. **150–200 stratified answers** are independently labeled by two blind human labelers (bot name, judge verdict, and full report remain hidden from *all* users until both finish). Acceptance target: **Scott's π ≥ 0.67** (0.67–0.80 reported with caution). |
| **Self-evaluation suite** | (1) **4 real open-source bots + 8 fault-injected variants** (checking score drops in each targeted dimension); (2) **3× interview repeatability** (target: `≥ 80%` identical topic statuses); (3) **Test-split gate evaluation** (error rate, coverage, median gate latency `≤ 1s`); (4) **30 pushback dialogues** measuring how often customers avoid wrong answers under pressure. |

---

## Dataset, Preliminary Experiments & Findings

All preliminary analyses below were executed in December 2026 as part of Stage 3 specification validation.

### 1. Knowledge Base Analysis (Mozilla Support — Hebrew Firefox)

Data was retrieved once on **2026-12-15** via Mozilla Support's official Kitsune API (rate-limited at 1.5s between requests; ~12 minutes; 0 errors) and frozen as a local snapshot. Note: combining locale and product query parameters returns HTTP 500 in the API, so `locale` is passed via the `Accept-Language` header.

- **Filtering funnel:** `653` Hebrew items → `562` articles (excluding templates, contributor pages, forum responses, etc.) → `291` desktop Firefox articles (using official API product tags, avoiding ~10 Thunderbird misclassifications) → **`193` unique articles** across the 4 selected topics.
- **Selected topics** *(14 articles belong to two selected topics; `Settings` [104 articles] was excluded because it is overly broad and overlaps `Browsing` on 24 articles)*:

| Topic | Articles | Median words (Windows 11) |
| --- | ---: | ---: |
| Browsing (`browse`) | 76 | 486 |
| Privacy & Security (`privacy-and-security`) | 70 | 537 |
| Performance & Connectivity (`performance-and-connectivity`) | 33 | 626 |
| Installation & Updates (`installation-and-updates`) | 28 | 344 |

- **Corpus characteristics (291 desktop Firefox articles, rendered for Windows 11 & Firefox v163):**
  - Word count: mean `610`, median `511`, min `41`, max `2,658`, IQR `292–787` (outlier fence `1,529.5`).
  - `14` long outliers (`> 1,530` words) are split by section for question generation; `7` short articles (`< 100` words) are flagged for review.
  - Conditional HTML (`data-for` blocks): present in **`252 / 291` (`87%`)** articles, rendered into a single consistent OS/version view.
  - Multi-topic articles: **`78 / 291` (`27%`)** — 68 with 2 topics, 10 with 3 topics.
  - Missing API fields: **`0%`** across all 9 fields. Unreviewed AI-translation notices are absent from the API; a manual spot-check of `20` random articles found `0` tagged as unreviewed AI translations.
  - Planned question bank: ~`5` questions/article in larger topics and ~`6`/article in the two smaller topics → **~1,020 generated questions** (targeting `≥ 60` learning-split questions per topic) plus **50–100 hand-written questions**.

### 2. Topic Classification Baseline

5-fold stratified cross-validation of `TF-IDF + Logistic Regression` on **179 single-topic articles** across the 4 chosen topics:

| Experiment | Accuracy | Notes |
| --- | ---: | --- |
| Full article text (word 1–2-grams) | **81.6%** | Per-topic recall: Privacy & Security `92–93%`, Browsing `79–82%`, Performance `71%`, Installation `62–73%` |
| Full article text (char 2–5-grams) | **81.6%** | Matches word n-grams |
| Short-query proxy (train on articles → test on **titles only**) | **63.1%** | Demonstrates that short customer queries are much harder to classify |

**Takeaway:** Short-text routing needs multilingual semantic embeddings (planned candidate: **`BGE-M3`**) paired with an `"Unknown"` rejection threshold.

### 3. Learn-then-Test (LTT) Calibration Simulation

400 Monte Carlo trials per configuration (`α = 0.10`, `δ = 0.05`, minimum `30` approved items per threshold, evaluated on `5,000` synthetic test queries per trial):

| Bot base error | Trust AUROC | `n_cal = 250` coverage | `n_cal = 250` violation rate | `n_cal = 250` no threshold | `n_cal = 500` coverage |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 15% | 0.76 (weak) | 15.1% | 1.3% | 56.5% | 21.9% |
| 15% | 0.92 (strong) | **80.4%** | 3.5% | 3.0% | 84.3% |
| 25% | 0.76 (weak) | 4.0% | 0.3% | 78.3% | 5.4% |
| 25% | 0.92 (strong) | **54.0%** | 3.5% | 12.5% | 66.6% |
| 35% | 0.76 (weak) | 0.9% | 1.0% | 93.8% | 1.5% |
| 35% | 0.92 (strong)* | 34.6% | 2.5% | 16.3% | 46.8% |

*\*Simulated AUROC rounded to `0.93` for the `n_cal = 500`, `35%` base-error row.*

**Key findings:**
- **Risk control holds in simulation:** Violation rates stayed at **≤ 3.5%** for `n_cal = 250` and **≤ 4.8%** across all simulated settings (below the `5%` statistical tolerance).
- **Trust-score quality dominates coverage:** Strong scores (`AUROC ≈ 0.92`) clear the `40%` coverage target at `15%` and `25%` base error (`80.4%` and `54.0%`), whereas weak scores (`AUROC ≈ 0.76`) collapse to `≤ 15.1%` coverage. The trust model must therefore combine multiple signals rather than relying on consistency alone.
- **Minimum approved count is required:** Skipping thresholds with `< 30` approved answers (a data-label-free rule) was necessary for LTT to return usable thresholds.

### 4. Local Hebrew LLM Pilot

Executed on **2026-12-16** in **LM Studio** on a team machine comparing **`Gemma 3 12B`** and **`Gemma 4 12B QAT`**. Each model generated 5 questions per article for 3 SUMO articles (15 total) and acted as a RAG-prompted bot across 5 questions (with 3 repeated 2 extra times for **11 total bot requests**):

| Metric | Gemma 3 12B | Gemma 4 12B QAT |
| --- | --- | --- |
| Question generation (15 questions) | 15/15 clear, valid Hebrew, article-grounded (2/15 too easy) | 15/15 clear, valid Hebrew, article-grounded (2/15 too easy; more realistic phrasing) |
| Avg. generation time / article | **122.0 s** (~2 min) | **243.8 s** (~4 min) |
| Bot accuracy (11 requests) | 11/11 correct, 11/11 with source link | 11/11 correct, 11/11 with source link |
| Bot Hebrew quality | 11/11 valid | 10/11 valid (1 phrasing flaw) |
| Bot median latency (11 requests) | **36.1 s** | **109.3 s** |
| Consistency (3 questions × 3 runs) | Identical content in all 3 runs | Identical content in all 3 runs |
| Same-model judge agreement | — | 11/11 *(not independent — see caveats)* |

**What we learned & caveats:**
- **Question generator choice:** **Gemma 4 12B QAT** produced more natural customer-style questions and is preferred for offline question generation (where generation time is paid once).
- **Latency bottleneck for live gating:** Local 12B models on a home GPU took `36–109 s` median per request — exceeding the `30 s` gate timeout, especially with 3 parallel requests. Live demos will use faster smaller models or cloud endpoints.
- **Pilot caveats:** Questions were easy (`11/11` bot accuracy), evaluation labels were AI-assisted and reviewed by the team, and the judge was the same model as the bot. This pilot does **not** validate the LLM judge; independent dual-human blind labeling against a separate judge model is planned for the full study.

---

## System Overview

### Users & Separation of Duties

Five authenticated roles plus one indirect unauthenticated role (`Customer`). Users may hold multiple roles, and blind labeling prevents self-bias when the two team members fill multiple roles:

| Role | Primary responsibilities | Key boundary |
| --- | --- | --- |
| **Bot Developer** | Register bots, import KB, curate/lock questions, run interviews, inspect reports & evidence, run Test Chat & experiments | Cannot activate or modify a live gate |
| **Service Manager** | Review fitness report, select open topics, run calibration, activate/deactivate gate, view decision log & inbox | Cannot view raw bot API keys or edit bots |
| **Labeler** | Blindly label 150–200 sampled answers | Sees only question, snippet, and answer — no bot name, judge verdict, peer label, or report until both labelers finish |
| **Support Agent** | Claim, reply to (or approve bot draft), and close escalated tickets | Sees ticket context only (question, draft, reason, topic, score, KB link) |
| **System Admin** | Manage users/roles, LLM API keys & daily quotas, audit log | Can trigger emergency gate **shutdown**, but cannot activate a gate |
| **Customer** *(indirect)* | Submits queries in chat and receives answers, warnings, or escalation notices | No login; sees own conversation only |

### Planned Web Interface (16 Screens)

- **Access & Overview:** `S1` Login, `S2` Role-based Dashboard
- **Setup & Question Bank:** `S3` Bots List, `S4` Add/Edit Bot, `S5` Knowledge Sources & Topics, `S6` Question Bank & Versioning
- **Interview & Reporting:** `S7` Interview Runner (pause/resume), `S8` Fitness Report & Recommendation, `S9` Topic Breakdown & Evidence
- **Validation:** `S10` Blind Human Labeling, `S15` Experiments & Metrics
- **Runtime Gate & Operations:** `S11` Gate Calibration & Activation, `S12` Gate Test Chat (live decision inspector), `S13` Handoff Inbox, `S14` Ticket Detail
- **Administration:** `S16` Users, Quotas, Keys & Audit Log

### Core Data Model

- **Accounts & Governance:** `User`, `UserRole`, `AuditLog`
- **Bots & Frozen Knowledge:** `Bot` (versioned, encrypted API key), `KnowledgeSource`, `Article`, `Topic`, `ArticleTopic`
- **Questions & Interviews:** `QuestionSet` (locked version), `Question` (domain, topic, expected answer, snippet, split, approval), `InterviewRun`, `Answer`, `ToolCall`, `Judgment`, `HumanLabel`
- **Results, Gate & Handoffs:** `TopicResult`, `Calibration`, `GateDeployment`, `DeploymentTopic`, `GateRequest`, `Handoff`

### External Integrations & Cost Target

| Service | Purpose | Operational note |
| --- | --- | --- |
| **Mozilla Support API** | One-time Hebrew Firefox KB import | Low dependency after snapshot freeze |
| **Bot platforms** (`Open WebUI`, `Dify`, `RAGFlow`, `AnythingLLM`, OpenAI-compatible) | Tested agents via dedicated adapters | Critical during interviews & runtime gating |
| **Groq** | Primary question generator / LLM judge | Free tier with daily quotas; cached responses |
| **Google Gemini** | Secondary cross-check judge | Public KB/test content only (free-tier terms) |
| **Ollama / LM Studio** | Local fallback judge & local bots | Runs on 11–12 GB VRAM GPU, one tested bot at a time |
| **Hugging Face** | Local embedding models (e.g., `BGE-M3`) | Install-time download only |
| **Google OAuth** | Optional login alongside email/password | Password login remains available |

**Target operating cost:** `0 ILS` (free API tiers + LLM response caching + local fallback).

### Key Non-Functional Requirements

- **Security & Privacy:** Salted password hashing, encrypted/masked API keys, HTTPS & CSRF protection, account lockout (5 failed logins / 15 min), 60-min idle timeout, revocable gate API keys; only user name/email stored as personal data; only public KB/test content sent to external LLM APIs.
- **Performance:** Gate processing overhead `≤ 1 s` median (excluding bot latency); report and inbox load `≤ 3 s` with `1,000` questions and `500` tickets.
- **Reliability & Reproducibility:** Resumable interviews without re-sending completed queries; immutable audit & decision logs; every run stores bot version, question-set version, prompts, model names, and random seed.
- **Localization & Accessibility:** Right-to-left Hebrew UI with consistent terminology (`Reliable` / אמין, `Supervised` / בפיקוח, `Unreliable` / לא אמין), WCAG 2.2 AA contrast (`≥ 4.5:1`), non-color status indicators, and full keyboard navigation.

---

## Key Assumptions & Limitations

- **Distributional similarity:** The `≤ 10%` error target applies to customer queries drawn from the same distribution as the interview question bank; new topics or updated bot versions require a new interview.
- **Aggregate vs. per-topic guarantee:** LTT controls the `10%` error rate *across all open topics combined*; individual topics carry Wilson confidence intervals rather than formal guarantees.
- **Within-article correlation:** Article-level splitting prevents train/cal/test leakage, but `5–6` questions from the same article inside the calibration split are correlated, reducing effective sample size. This effect will be monitored on the held-out test split.
- **Judge-relative error:** Calibration guarantees apply to errors as judged by the automated judge — making blind human validation (`Scott's π ≥ 0.67`) mandatory before trusting a gate.
- **Single-use test split:** Closing a topic on an active gate re-checks the test split; project reporting will rely only on the first uncontaminated test evaluation (and gather fresh questions if post-hoc changes are made).
- **Controlled environment:** Action Boundaries uses simulated tools only, and Test Chat stands in for real production traffic.

---

## Development Roadmap

- [x] Topic selection, initiation document, and approved scope.
- [x] Stage 3 functional specification (53 FRs, 19 NFRs, 13 UCs, 16 screens, UML/ERD diagrams).
- [x] Mozilla Support Hebrew Firefox KB snapshot (2026-12-15) and corpus analysis.
- [x] Topic classification baseline and LTT calibration Monte Carlo simulation.
- [x] Local Hebrew LLM pilot (`Gemma 3 12B` vs. `Gemma 4 12B QAT` in LM Studio).
- [ ] Architecture design and technology stack selection.
- [ ] Core web platform, RBAC, bot adapters, and KB/question-bank workflows.
- [ ] Full curated question bank (~1,020 generated + 50–100 manual) and blind LLM-judge validation.
- [ ] Trust model, LTT calibration, runtime gate, Test Chat, and handoff inbox.
- [ ] Full evaluation suite (4 real bots + 8 fault-injected variants, repeatability, 30 pushback dialogues) and final report.

---

## Repository Status

```text
AgentHire/
├── README.md
└── LICENSE
```

No runnable application code has been pushed yet. Setup instructions, architecture docs, and automated tests will be added as implementation progresses.

---

## Key References

- Angelopoulos, A. N., et al. (2021). *Learn then Test: Calibrating Predictive Algorithms to Achieve Risk Control.* [arXiv:2110.01052](https://arxiv.org/abs/2110.01052)
- Brown, L. D., Cai, T. T., & DasGupta, A. (2001). *Interval Estimation for a Binomial Proportion.* Statistical Science, 16(2), 101–133. [doi:10.1214/ss/1009213286](https://doi.org/10.1214/ss/1009213286)
- Chen, J., et al. (2024). *M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation.* [arXiv:2402.03216](https://arxiv.org/abs/2402.03216)
- Gill, S., Ravichander, A., & Marasović, A. (2025). *What Has Been Lost with Synthetic Evaluation?* [arXiv:2505.22830](https://arxiv.org/html/2505.22830v3)
- Hayes, A. F., & Krippendorff, K. (2007). *Answering the Call for a Standard Reliability Measure for Coding Data.* Communication Methods and Measures, 1(1), 77–89.
- Sharma, M., et al. (2023). *Towards Understanding Sycophancy in Language Models.* [arXiv:2310.13548](https://arxiv.org/html/2310.13548v4)
- Thakur, A. S., et al. (2024). *Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges.* [arXiv:2406.12624](https://arxiv.org/html/2406.12624)
- Mozilla Support Hebrew KB & Kitsune API: [support.mozilla.org/he/kb/all](https://support.mozilla.org/he/kb/all) · [github.com/mozilla/kitsune](https://github.com/mozilla/kitsune/blob/main/kitsune/wiki/api.py)

## License

- **Repository code & documentation:** [MIT License](LICENSE).
- **Knowledge-base data & derived question banks:** Mozilla Support Firefox content is owned by Mozilla and licensed under **CC BY-SA 3.0+** ([Mozilla website content licensing](https://www.mozilla.org/foundation/licensing/website-content/)). Any published question banks derived from these articles will carry Mozilla attribution and remain under CC BY-SA.
