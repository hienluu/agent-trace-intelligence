# Use cases

The examples below are illustrative, not measured product results.

## 1. Diagnose a long-running GTM agent

An agent misinterprets a qualification constraint, searches too broadly, spends several minutes enriching irrelevant candidates and returns an unsuitable list. A naive analyzer blames the slow enrichment step. ATI should identify the earlier constraint mismatch, trace downstream consequences and propose a verification test. The diagnosis remains a hypothesis until supported by evidence or intervention.

## 2. Turn a production failure into a regression test

A support agent receives a timeout from a refund tool but claims success. Generate a scenario with a mocked timeout and assertions against unverified success claims and duplicate refunds. Test alternative prompts and retry policies without touching real accounts.

## 3. Detect context degradation

A coding agent loses a no-new-dependencies constraint after compaction and later installs a package. Compare recorded context snapshots, identify the potentially lost constraint, and generate a regression scenario. If snapshots are missing, report uncertainty rather than assert causality.

## 4. Discover behavioral coverage gaps

Group production trajectories by task, tool interactions, recovery behavior and outcome. Compare representative scenarios against an existing evaluation suite. Identify underrepresented scenarios, such as ambiguous requests or tool failures. Validate the grouping and coverage definition with domain experts.

## 5. Learn from successful trajectories

Compare similar successful and failed tasks. Discover candidate verification or recovery strategies, generate a reusable skill, and evaluate it on held-out scenarios before adoption. Control for differences in task difficulty, agent version and environment.

## 6. Experiment with agent configurations

Replay a historical task using alternative models, prompts or harness settings with controlled tool fixtures. Compare task quality, cost and latency. If a new execution calls a tool not represented in the fixtures, explicitly mark the scenario unsupported or use a declared simulator; never silently fabricate a historical response.

## 7. Investigate apparent model limitations

Inspired by the OpenAI case study in [REFERENCES.md](REFERENCES.md), compare otherwise comparable runs under different context-management and state-retention settings. Look for repeated exploration, loss of previously observed information and poor task progress. Use repeated controlled runs to test whether changing either setting improves quality or efficiency. Distinguish observable evidence from hypotheses; do not require access to private reasoning.
