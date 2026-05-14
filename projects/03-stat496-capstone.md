---
layout: default
title: "STAT 496 Capstone: Stability of LLM-Based Essay Scoring Under Input Reordering and Few-Shot Prompting"
---

# STAT 496 Capstone: Stability of LLM-Based Essay Scoring Under Input Reordering and Few-Shot Prompting

<div class="project-meta">
  <p><strong>Type:</strong> UW Statistics Capstone (STAT 496)</p>
  <p><strong>Status:</strong> Completed</p>
  <p><strong>Collaborators:</strong> Arnav Palkhiwala, Mohit Mohanraj, Maxx Ferrian</p>
  <p><strong>Paper:</strong> <a href="https://github.com/ArnavPalkhiwala/STAT496Capstone/blob/main/Paper%20Final%20Draft.pdf" target="_blank" rel="noopener">GitHub ↗</a></p>
  <p><strong>Code:</strong> <a href="https://github.com/ArnavPalkhiwala/STAT496Capstone" target="_blank" rel="noopener">github.com/ArnavPalkhiwala/STAT496Capstone ↗</a></p>
</div>

## Context

LLMs are increasingly used for open-ended tasks such as grade essays where there is no clear correct answer. But how stable are those grades? This project tests whether small changes to prompt structure - switching from zero-shot to few-shot, or reversing essay order - cause meaningful score shifts, and separates that variation from variation due to actual essay quality.

## My Contribution

- Designed the experimental setup: two prompting strategies (zero-shot vs. few-shot) crossed with two essay orderings (original vs. reversed)
- Built the grading pipeline in `full_run.py` - batching essays, calling the Gemini API, parsing structured JSON scores, and storing results across all conditions
- Ran the full experiment across 300 essays under Gemini-3-Flash-Preview
- Contributed to statistical analysis in R: tests for prompt and ordering effects, variance decomposition
- Co-wrote the final paper

## Outcome & Learning

LLM grading was mostly stable, but small effects were detectable - few-shot prompting produced slightly lower scores, reversed ordering produced slightly higher ones. Most score variation came from actual essay quality, not prompt artifacts, which is reassuring for evaluation pipelines. The main takeaway was that even stable-looking models have bias and organizing your prompts and context you provide the model are crucial to ensure accurate and trustworthy results. 
