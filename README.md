# Agent Trace Intelligence (ATI)

**Turn agent execution traces into actionable insights, regression evaluations, and controlled experiments.**

> Status: Community proposal (v0.3). Seeking feedback and founding collaborators; no implementation or foundation affiliation yet.

## The opportunity

As AI agents take on longer, more complex tasks in production, their traces capture a growing record of real-world execution experience. Observability tells us what happened. Turning that record into reliable answers about why agents fail, how they can recover, and what changes actually improve them remains an engineering challenge.

Consider a sales research agent that misunderstands a qualification criterion, searches too broadly, spends minutes enriching irrelevant candidates, and returns an unsuitable list. A trace analyzer might blame the slow enrichment step, even though the consequential mistake occurred much earlier. Making enrichment faster would not fix the outcome.

This is not merely a trace summarization problem. It is an **investigation, attribution, and experimentation problem**. A [reported example from Clay](REFERENCES.md#industry-motivation-and-related-products) illustrates this need; the scenario above is hypothetical.

## Industry signals

Three examples motivate the proposal:

| Organization | Signal |
| --- | --- |
| [Clay](REFERENCES.md#industry-motivation-and-related-products) | Reported difficulty locating consequential mistakes rather than prominent symptoms in long runs. |
| [LangChain](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering) | Trace-informed harness changes raised Terminal-Bench 2.0 performance from 52.8% to 66.5%, with the model fixed. |
| [OpenAI](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/) | Investigating execution behavior led to harness changes that nearly tripled ARC-AGI-3 public-set scores. |

These examples motivate shared tooling for investigation and improvement; they do not establish ATI's effectiveness or uniqueness. The Clay account remains an unverified research lead.

## What we propose

Agent Trace Intelligence is a proposed open, vendor-neutral intelligence layer that works with existing agent frameworks and observability platforms. It connects three complementary capabilities:

| Pillar | Developer outcome |
| --- | --- |
| **Trace intelligence** | Discover recurring behavioral issues, locate consequential mistakes, and investigate causes with evidence. |
| **Trace-driven evaluation** | Convert representative executions into regression cases, candidate evaluators, and coverage insights. |
| **Trace-driven simulation** | Replay tasks in controlled environments and test alternative models, prompts, skills, or harness configurations. |

![Agent Trace Intelligence improvement loop](assets/ati-improvement-loop.png)

*The outer loop of continuous agent improvement.*

ATI operates primarily in the **outer improvement loop**: execution experience informs changes to models, context, skills, tools, and harnesses, which are evaluated before adoption.

The long-term vision is to enable agents to systematically improve from execution experience, with evidence and evaluation gating changes.

## Where we start

Our first proposed milestone is deliberately narrow: given a long failed agent trajectory, identify consequential execution steps, explain the evidence and uncertainty, and propose a regression case. Compare the approach against a direct LLM analysis baseline on a reproducible benchmark.

## Why open source?

Agent developers should be able to reuse analysis methods, failure taxonomies, evaluation artifacts, and experimentation techniques across frameworks and observability vendors. Open interfaces and reproducible benchmarks can make these capabilities easier to inspect, extend, and validate collectively.

ATI aims to complement existing infrastructure, build on standards such as OpenTelemetry and emerging trajectory formats such as ATIF, and contribute improvements upstream where appropriate. It is not a replacement observability backend or a new agent framework.

## Community feedback and collaboration

This project is currently at the proposal and discovery stage. The immediate goal is to validate the problem, identify opportunities to build on existing work, and bring together interested collaborators.

The technical design, implementation roadmap, and governance model will be shaped through research and community input.

- [Detailed project proposal](PROPOSAL.md)
- [Illustrative use cases](USE_CASES.md)
- [References and research leads](REFERENCES.md)

We invite agent developers, platform engineers, researchers, observability providers, and the Agentic AI Foundation (AAIF) community to discuss:

- Is this a meaningful shared ecosystem need? Where does existing work already address it?
- Which standards, projects, and real-world workloads should shape the first milestone?
- Who would be interested in contributing requirements, privacy-reviewed traces, benchmark cases, or technical expertise?
- Would collaboration with AAIF or a future incubation path be appropriate?

Please open a GitHub issue to share feedback. Architecture, governance, licensing, and roadmap remain open to community input.
