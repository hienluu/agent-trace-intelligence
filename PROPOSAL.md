# Agent Trace Intelligence — Project proposal

> v0.3 · Request for community feedback. Proposed capabilities, not implemented features.

## Executive summary

Agent Trace Intelligence (ATI) proposes an open, vendor-neutral intelligence layer for turning agent execution experience into evidence-backed diagnoses, portable evaluation assets, and controlled experiments. The initial focus is failure localization and investigation in long-running agents; the broader vision is continuous, evidence-driven agent improvement.

ATI would work with existing observability platforms and agent frameworks rather than replace them. Its intended users are agent application engineers, AI platform teams, and reliability engineers; the initial workload and persona remain open for community input.

## Motivation and industry need

As production agents become more stateful, asynchronous, and tool-intensive, a growing volume of execution telemetry becomes available. A technically successful tool call can still advance the wrong goal, and a slow or failed operation can be a downstream symptom of an earlier mistake. Task quality cannot be inferred from span status or latency alone.

For example, a GTM agent may misunderstand a prospect qualification constraint, retrieve too many candidates, spend minutes enriching irrelevant companies, and return a poor result. The slowest operation is not necessarily the most consequential error. This illustrative case captures the difference between performance debugging and behavioral diagnosis.

A [reported account of Clay's experience](REFERENCES.md#industry-motivation-and-related-products) motivates this problem: models analyzing long runs may identify slow operations instead of consequential mistakes, and automatically learning useful skills from failed runs remains difficult. The interview account has not been independently verified; it is a qualitative research lead, not proof of market-wide demand.

**Technical thesis:** trace intelligence is an investigation, attribution, and experimentation problem, not merely summarization.

The opportunity is to connect four engineering questions: did the agent fail, where did it go wrong, what evidence supports a diagnosis, and what intervention prevents recurrence? A diagnosis should be allowed to remain uncertain when the available evidence is insufficient.

## Industry evidence

The following cases illustrate complementary motivations for shared trace intelligence infrastructure.

### Clay: an unmet diagnosis need

The supplied account of Clay's experience highlights difficulty locating consequential mistakes in long GTM agent executions rather than blaming slow operations, and the desire to turn failed executions into better skills. Treat this as a qualitative lead pending verification of the [interview](https://www.youtube.com/watch?v=qjPcaZf_plo).

### LangChain: trace-informed harness improvement

In [February 2026](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering), LangChain reported a Terminal-Bench 2.0 increase from 52.8% to 66.5% using GPT-5.2-Codex throughout. A trace-analysis skill delegated investigations and combined findings to guide changes to verification, environment context, loop recovery and reasoning budgets. The gain reflects combined harness interventions, not an isolated measurement of analyzer effectiveness.

### OpenAI: discovering hidden harness limitations

In [July 2026](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/), OpenAI reported that preserving reasoning state and replacing rolling truncation with compaction increased GPT-5.6 Sol's public ARC-AGI-3 score from 13.3% to 38.3%, with roughly one-sixth the output tokens. Scores measure relative human action efficiency, not task completion. Investigation revealed that apparent model limitations could originate in execution configuration. The combined changes do not isolate each setting's effect.

### Microsoft Foundry — Trace-driven continuous agent improvement**

Microsoft Foundry's continuous improvement approach connects production traces, behavioral insights, evaluation, and agent optimization into an iterative improvement loop. Its capabilities for discovering recurring failures, generating evaluation datasets, and validating candidate improvements illustrate the growing industry demand for turning agent execution data into actionable engineering improvements.

This also motivates investigating opportunities for open, interoperable trace intelligence capabilities that can be reused across agent frameworks, observability platforms, and optimization systems.

### OpenAI Cookbook: Trace-driven agent harness improvement**

OpenAI demonstrates an agent improvement workflow that combines execution traces, human and model feedback, generated evaluations, and harness-aware diagnosis to produce actionable implementation recommendations. This example illustrates the value of connecting execution evidence with agent configuration and behavioral expectations.

It also motivates investigating reusable capabilities for failure attribution, trace-derived evaluation generation, and controlled experimentation across agent frameworks.


### Ecosystem opportunity

These examples motivate three capabilities: locating consequential errors, translating observations into candidate interventions, and validating changes experimentally. They do not prove that a new project is necessary; landscape research and community feedback must establish the remaining gap.

## Role in agent engineering

Context engineering determines what information an agent receives; harness engineering shapes how it executes. ATI proposes the evidence-driven feedback infrastructure for improving both, as well as models, tools and skills.

![Role of Agent Trace Intelligence in agent engineering](assets/ati-role-in-agent-engineering.png)

*ATI provides the evidence-driven feedback loop for agent engineering.*

The inner loop adapts during an individual execution. ATI focuses on the outer loop, improving future executions without requiring a particular agent runtime.

## Goals and scope

### 1. Trace intelligence

Analyze individual and collections of trajectories. Detect structural and semantic anti-patterns, compare successful and unsuccessful runs, identify recurring issues, investigate failure propagation and missed recovery, and produce findings linked to source evidence. Support performance and efficiency analysis alongside task quality.

### 2. Trace-driven evaluation

Curate representative cases, deduplicate examples, derive candidate assertions and evaluators, and identify gaps between observed production behavior and existing test coverage. Preserve provenance and require review of generated labels and assertions. Behavioral coverage is a research direction, not a settled metric.

### 3. Trace-driven simulation

Start with historical inputs and recorded or mocked tool responses. Progress toward checkpoint-based branching and controlled counterfactual experiments where sufficient state is available. Compare agent variants using shared evaluators. Traces alone do not guarantee reproducibility; runtime integration, fixtures and isolated execution may be required.

### Long-term outcome: trace-driven learning

Generate candidate improvements to skills, prompts, workflows, tool usage, memory policies and harnesses. Validate changes on held-out scenarios before human-approved deployment. Autonomous production modification is not an initial goal.

## Proposed conceptual architecture

![Agent Trace Intelligence conceptual architecture](assets/ati-conceptual-architecture.png)

*Proposed conceptual architecture for Agent Trace Intelligence.*

### Foundational abstractions

| Abstraction | Responsibility |
| --- | --- |
| Trace | Original telemetry and evidence |
| Trajectory | Framework-independent execution representation |
| Finding | Evidence-backed observation or diagnosis |
| Scenario | Executable test conditions and expected behavior |
| Evaluation | Assessment of execution or outcome |

A candidate trajectory representation captures task, agent identity, actions, observations, dependencies, optional state, outcomes and metrics. Graph-based relationships may preserve parallelism and delegation better than a linear sequence. ATIF compatibility and the need for extensions must be established through research rather than assumed.

Preserve raw source references and distinguish observed, derived, inferred, hypothesized and experimentally supported information. Missing data must remain explicit. Do not infer private model reasoning from observable outputs. Where available, record context changes, compaction events, harness configuration and supported state-continuity metadata; private chain-of-thought access is not a requirement.

### Investigation harness

Explore specialized tools for trajectory navigation, state reconstruction, dependency traversal, backward slicing, behavioral detectors, contrastive analysis and hypothesis testing. Compare these approaches against direct LLM analysis using the same underlying model and comparable budgets.

### Interoperability

Investigate OTLP, OpenTelemetry GenAI conventions, OpenInference, OpenLLMetry and ATIF. Start with offline imports and representative adapters; consider live ingestion later. Historical export support and semantic completeness vary. Prefer upstream contributions over new competing standards.

## Initial milestone and success criteria

Start with offline analysis of long agent trajectories. Produce a structured finding containing suspected consequential steps, source evidence, alternative explanations, uncertainty, and a candidate regression case. Evaluate on reviewed natural failures and controlled fault-injection cases, including successful runs and misleading slow operations.

Compare direct LLM analysis with structured trajectory analysis and tool-assisted investigation using comparable models and documented compute budgets. Measure localization accuracy, evidence correctness, false positives, appropriate abstention, cost, and latency. An injected fault is not automatically a verified root cause; interventions should establish its effect where feasible. Publish negative results as well as improvements. Broader population analysis, replay, and skill generation follow only as feasibility is established.

## Differentiation and ecosystem fit

Commercial products such as LangSmith Engine demonstrate that automated trace investigation and improvement is an active product area. Existing open-source observability, evaluation and optimization tools are potential building blocks. ATI proposes portable, extensible investigation and experimentation capabilities across vendors. A comprehensive landscape review is needed before claiming unique capabilities.

## Why shared open infrastructure?

The proposed ecosystem contributions are portable trace and trajectory adapters, reusable analysis interfaces and behavioral taxonomies, and reproducible diagnosis benchmarks. These could allow developers and researchers to compare approaches across agent frameworks without requiring a common observability vendor. Existing standards and projects should be reused or extended before new interfaces are introduced.

## Non-goals

- Building a replacement observability backend or general agent framework.
- Mandating a new trace standard or proprietary instrumentation.
- Guaranteeing causal diagnosis from incomplete telemetry.
- Automatically deploying unvalidated changes or replaying production side effects.
- Building a full distributed simulation platform in the first release.

## Trust, privacy and safety

Support redaction, access control boundaries, local processing and configurable model providers. Treat trace contents as untrusted data, including embedded prompt injection. Keep secrets out of exported artifacts. Use isolated simulation with side-effecting tools disabled or mocked by default. Record provenance, uncertainty and evaluation limitations.

## Validation strategy

Build a licensed, privacy-reviewed corpus of successful and failed trajectories. Include controlled fault injection and independently reviewed natural failures. Measure failure localization, evidence accuracy, diagnosis quality, abstention, cost and latency. Where possible, verify hypotheses through controlled interventions. Use held-out tasks and avoid benchmark leakage. No performance claims are made at this stage.

## AAIF alignment and community invitation

ATI could contribute to shared interoperability, observability, reliability and evaluation infrastructure. Potential collaborations include agent frameworks, telemetry standards, tool protocols and isolated execution environments. These are proposed opportunities, not existing partnerships or endorsements.

We seek early feedback on ecosystem need, overlap with existing initiatives, potential contributors and whether a future incubation path is appropriate. Concrete contributions could include representative privacy-reviewed trace datasets, annotated failure cases, standards expertise, domain-specific analyzers, and independent benchmark evaluation. Initial engagement is exploratory, not a formal application or a request for endorsement. Formal governance, maintainership, licensing and admission requirements would be addressed with interested collaborators.

## Open questions

- Which developer personas and workloads should drive the initial release?
- Can existing trajectory standards meet our needs without extensions?
- How can we establish credible ground truth for consequential mistakes?
- Which failure patterns generalize across domains?
- What is the minimum instrumentation needed for useful analysis and safe replay?
- Which evaluation and simulation components should be reused rather than built?
