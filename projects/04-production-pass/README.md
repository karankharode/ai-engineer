# Project 4: production pass

**Plan, written on 8 Dec 2026 before any code. This page turns into the real README as the project gets built.**

## Goal

Take project 2 or project 3 and make it something that could run for real users. Then show the numbers.

## Why this project

Building a demo is the easy half. The harder half is what happens after launch: cost, delay, failures and model changes.

## Done means

- [ ] **Tracing:** every model call and tool call is recorded with tokens, cost and time. One request can be opened to see each step
- [ ] **Caching**, with the hit rate measured
- [ ] **Retries** with waiting between tries, **timeouts**, and a **fallback model** when the first one fails
- [ ] **Limits:** a cap on requests per user and on spend per day
- [ ] **Secrets** are outside the code and outside the image
- [ ] A **Dockerfile**, and a deploy on one cloud's free tier
- [ ] A **load test** (for example 50 users at once) with the results
- [ ] An **eval gate:** the deploy stops when the eval score drops below a set line
- [ ] A **model change drill:** swap the model, run the evals again, write down the decision
- [ ] A **runbook:** one page on what to do when it is slow, wrong, down or expensive
- [ ] A **cost and delay report** in this README: before and after the changes

## Rules

- I write the code by hand.
- One tracing tool is enough. The README says which one and why.
- Spending stays small. The load test can run against a fake model.

## Questions I should be able to answer afterwards

1. An LLM feature got twice as slow overnight. What do you check?
2. How do you roll out a new model safely?
3. How do you keep the bill under control?
4. What do you log, and what must never be logged?
