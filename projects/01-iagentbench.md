---
layout: default
title: "iAgentBench: Benchmarking Sensemaking Capabilities of Information-Seeking Agents"
---

# iAgentBench: Benchmarking Sensemaking Capabilities of Information-Seeking Agents

<div class="project-meta">
  <p><strong>Type:</strong> Co-curricular research (UW InfoSeeking Lab)</p>
  <p><strong>Status:</strong> Accepted to ACM SIGIR 2026</p>
  <p><strong>Collaborators:</strong> P. P. S. Dammu, T. Roosta, Dr. C. Shah</p>
  <p><strong>Code:</strong> <a href="https://github.com/iagentbench/iAB" target="_blank" rel="noopener">github.com/iagentbench/iAB ↗</a></p>
  <p><strong>Lab:</strong> <a href="https://infoseeking.org/" target="_blank" rel="noopener">infoseeking.org ↗</a></p>
</div>

## Context

Most LLM agent benchmarks suffer from data leakage and don't test how well agents synthesize information across sources on fast-moving topics. iAgentBench is a dynamic benchmarking framework that generates evaluation tasks on time-sensitive topics to minimize leakage, then measures whether agents can reason across multi-source, changing information environments.

## My Contribution

- Co-designed and implemented a hypergraph-based framework for generating evaluation tasks on real-world topics
- Containerized the full evaluation pipeline with Docker for reproducible re-runs as new topics emerge
- Built tooling to evaluate agents on multi-step retrieval and sensemaking tasks

## Outcome & Learning

Accepted to SIGIR 2026, with ongoing extension in the lab. The main takeaway was how important a benchmark can be and how even small errors in the pipeline (which cause probelems like data leackage) can provide inaccurate assessment of model capabilities. I also learned about how much infrastructure work is required to set up these large scale evaluations.  
