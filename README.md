# AI Evaluation & Agent Reliability ? Applied AI Evals Coursework

**A product case study in evaluating a synthetic commerce support agent.**  
[@anusheelp](https://github.com/anusheelp)

## Executive overview

I explored the full evaluation lifecycle across **nine exercises**, from
defining expected tool behavior and capturing traces to calibrating graders,
building regression gates, monitoring coverage, and making cost?quality
trade-offs. The baseline covered **250 synthetic scenarios** and yielded
**269 exported traced turns**. The final focused offline verification suite
had **84 passing tests**.

The product objective was to make release and operating decisions traceable
to evidence. The coursework shows where deterministic gates helped, where
human review was still needed, and why some apparent improvements did not
justify a rollout decision.

## Technical implementation across HW1?HW9

| Exercise | Implementation | Experiment and finding | Product implication |
|---|---|---|---|
| HW1 ? Agent foundations | Five commerce tools and a revised support prompt | Saved 12 manual evaluation records to inspect tool selection and responses | Define expected behavior and tool boundaries before scoring an agent. |
| HW2 ? Observability | Session and message endpoints, authorization tests, and permission attributes on tool spans | Local implementation and tests established the instrumentation path. The official live tracing demonstration remains unverified. | Capture permission decisions at the tool boundary so failures can be investigated. |
| HW3 ? Synthetic baseline | Scenario generation and review, baseline execution, and Langfuse trace export | All 250 scenarios completed, yielding 269 traced turns | Establish a reproducible baseline spanning roles and intents before changing the agent. |
| HW4 ? Error analysis | Annotation UI, chronological evidence review, and provisional failure taxonomy | AI-assisted discovery covered 100 turns. Eight traces had human notes, limiting evidence for consequential actions. | Use automation to surface review candidates and preserve human judgment provenance. |
| HW5 ? Judge validation | Frozen preamble grader with numbered evidence and citation validation | On six independent human-labeled cases it caught 1 of 3 failures and correctly passed 3 of 3 passes | Measure failure sensitivity before using a grader to block releases. |
| HW6 ? Regression evaluation | Harbor replay, deterministic checks, and a GitHub Actions evaluation definition | A local store-filter regression blocked the gate. Restoring the original prompt passed it. The hosted confirmation remained outstanding. | Separate regression gates from capability tracking and expose incomplete runs. |
| HW7 ? Monitoring | Random and risk-based sampling, local Langfuse scores, and coverage-aware reporting | Both random samples produced four flags. Valid denominators changed from six to five, so population estimates and alerts were suppressed. | Show eligibility and invalid verdicts beside flag rates. |
| HW8 ? Agent optimization | Frozen 7/5 split, manual and automated prompt experiments, and a held-out frontier | On the same five held-out cases, GPT-4o mini moved from 3/5 to 4/5 after the prompt change | Freeze test cases before choosing a configuration and report the sample size with the score. |
| HW9 ? Cost and reliability trade-offs | Call-site profiling, compact tool results, matched cache arms, and a locked judge cascade | Compact JSON had the lowest observed development inference cost. Neither caching arm hit the cache, and the cascade failed its development gate. | Make cost decisions conditional on observed quality and coverage. |

## Selected optimization experiments

| Decision | Measured result | What the evidence supports |
|---|---|---|
| Remove redundant narration before routine reads | GPT-4o mini improved from **3/5 to 4/5** on the frozen HW8 held-out suite | A targeted prompt change was worth retaining in this synthetic exercise. The five cases and single trials limit generalization. |
| Reduce order lookup payload size | HW9 development stayed at **6/7** while observed inference cost fell **0.69%** to **$0.038447 per 100 conversations** | Compact JSON reduced token counts for tested payloads. End-to-end cost differences also reflected shorter outputs, and client settings differed. |
| Reorder variable context for prompt caching | The estimated shared prefix grew **325 tokens**. Both live arms recorded **zero cached tokens** | The change increased estimated prefix reuse opportunity. The live runs provided no evidence of cache savings. |
| Gate a lower-cost judge with model confidence | **0 of 21** numeric thresholds met the **95%** development agreement gate. The locked fallback resolved **44/45** test cases at **50.47% higher** projected operating cost than oracle-only | Reject the cascade. Confidence saturated and failed to distinguish reliable judgments from errors. |

![HW8 GPT-4o mini held-out comparison, 3 of 5 original and 4 of 5 optimized](assets/hw8-held-out.png)

![HW9 development accuracy, inference cost and median latency](assets/hw9-frontier.svg)

The accuracy–cost frontier selected compact order lookup JSON. Adding observed
latency to the comparison also retained the HW8 baseline. The latency figures
come from different client conditions and are descriptive.

## System and evaluation architecture

```mermaid
flowchart LR
    U["Synthetic shoppers, merchants, support staff"] --> A["Python support agent<br/>CLI and HTTP"]
    A --> T["Role-scoped commerce tools"]
    T --> D["Seeded SQLite + policy corpus"]
    A --> L["OpenTelemetry traces → Langfuse"]
    L --> R["Trace review + failure taxonomy"]
    R --> E["Regression and capability cases"]
    E --> J["Deterministic checks + citation-validated LLM judge"]
    J --> G["Local CI gates, exploratory monitoring, cost / quality decisions"]
```

The stack uses Python, an OpenAI Agents SDK tool loop, SQLite, OpenTelemetry,
Langfuse, pytest, Harbor replay, and GitHub Actions workflow definitions.
Tool authorization and business-rule checks are separate from the model
evaluation. The experiment harness uses seeded state and versioned cases
to keep comparisons traceable.

## Product decisions and learning

- **Start with observable failures.** The synthetic baseline completed
  **250 conversations**, producing **269 traced turns**. Human notes and
  AI-assisted discovery informed a provisional taxonomy. The narrower
  lookup-narration rubric could then be tested against ordered evidence.
- **Measure the evaluator before using it as a gate.** The frozen judge
  caught **1 of 3** human-identified failures in an independent six-case HW5
  sample. It was suitable for exploration with evidence review. The result
  was too limited to support automatic blocking or prevalence estimates.
- **Keep uncertainty visible.** The exploratory monitoring periods each
  flagged four random-sample cases, while valid denominators changed from
  six to five. Incomplete coverage suppressed unconditional population
  estimates and alerts. A dashboard should expose both flags and coverage.
- **Price quality and coverage together.** A cheap scorer can make the
  system more expensive when it fails to route correctly. Track accepted
  disagreements, unresolved outcomes, fallback spend, and human alignment
  alongside headline agreement.

For an enterprise product, I would use these methods to define an evidence
standard for rollout decisions, assign ownership for critical failures, and
budget representative human calibration before setting automated gates.
Refund and cancellation paths warrant explicit action-safety coverage and
escalation review. The HW8/HW9 optimization work did not establish write
reliability.

## Scope and AI-assisted development

This is accelerated technical coursework in a fictional environment.
Small development and held-out suites, sparse human calibration, and
single-trial comparisons limit inference. Hosted workflows and submission
recordings were deferred or unverified in parts of the coursework. The
metrics describe synthetic tests, with no production adoption or customer
impact claim.

I directed scope, reviewed results, and made the keep-or-reject decisions.
AI assistance supported implementation, documentation, test authoring, and
analysis. AI-generated reference labels are distinct from human judgments.
The findings above come from saved measurements and local audits.
Detailed implementation may be available upon request, subject to course
permissions and evidence-sharing constraints.

Course and starter project credit goes to **Hamel Husain**, **Shreya
Shankar**, and **ai-evals-course/cartwheel-homeworks**. This portfolio presents
my coursework and product analysis. [Course](https://maven.com/parlance-labs/evals) ·
[Upstream starter repository](https://github.com/ai-evals-course/cartwheel-homeworks)
