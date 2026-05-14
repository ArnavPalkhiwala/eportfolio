---
layout: default
title: "FastBreak: Personalized AI Sports Newsletter"
---

# FastBreak: Personalized AI Sports Newsletter

<div class="project-meta">
  <p><strong>Type:</strong> Co-curricular, solo project</p>
  <p><strong>Status:</strong> Live at <a href="https://www.joinfastbreak.com" target="_blank" rel="noopener">joinfastbreak.com ↗</a> (20+ daily active users)</p>
  <p><strong>Code:</strong> <a href="https://github.com/ArnavPalkhiwala/sports-newsletter" target="_blank" rel="noopener">github.com/ArnavPalkhiwala/sports-newsletter ↗</a> (private)</p>
</div>

## Context

Sports fans get flooded with news daily, most of it irrelevant to the teams they actually follow. FastBreak is a personalized newsletter where users get a clean daily digest based on their selected favorite teams and leagues. 

## My Contribution

Solo project, built and deployed end to end:

- Multi-source ingestion pipeline from NewsAPI and other public feeds
- Relevance ranking using embedding-based similarity to filter by user preferences
- LLM summarization via the Gemini API with per-sport prompt templates
- TypeScript/Node backend, Firebase for user data, automated delivery on Google Cloud

## Outcome & Learning

Live with 20+ daily active users and currently working on growing the offerings. The most interesting lesson was around relevance ranking - small changes to how I thought about user preferences had large effects on what made it into each digest. I also learned the value of having a strong sample size of users to test the product rather than relying on single, one-off feedback that might not be reflective of the true population.
