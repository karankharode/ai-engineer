# Project 1: jd-extract

**Plan, written on 8 Dec 2026 before any code. This page turns into the real README as the project gets built.**

## Goal

Turn a raw job description into structured data that can be trusted, and prove how good it is with numbers.

## Why this project

"Text in, clean data out" is inside almost every LLM product, so it is the first skill to get right. Job posts make good test data: they are public, messy, and easy to label by hand.

## What it does

Input: the plain text of one job description.
Output: one `JobPosting` object. About ten fields to start:

`title`, `company`, `seniority` (a fixed list), `location_policy` (remote, hybrid, onsite, unknown), `countries_allowed`, `visa_sponsorship` (yes, no, unknown), `min_years_experience`, `must_have_skills`, `nice_to_have_skills`, `salary` (min, max, currency, or nothing).

"Unknown" is a valid answer. A wrong guess is worse than "unknown".

## Part A: done means

- [ ] A `uv` project on Python 3.12 or newer. `.env` is not in git
- [ ] `extract(text) -> JobPosting` using the provider's structured output and a Pydantic model
- [ ] When validation fails: one retry that shows the model its own error
- [ ] 50 real job descriptions saved as text in `data/raw/` (not committed), with their links in `data/sources.csv`
- [ ] Hand-made labels for all 50 in `data/gold.jsonl`
- [ ] `eval.py` prints accuracy per field and lists every miss. Results are saved under `results/` with the date, the model name and the prompt version
- [ ] A FastAPI `/extract` endpoint, and 5 pytest tests that run with no network (the model is faked)
- [ ] This README shows how to run it, the first numbers, and the cost per 100 job descriptions

## Part B: done means

- [ ] Error analysis: every miss is read, the kinds of failure are named and counted in a table
- [ ] Two versions of the prompt or schema compared on the same 50, in one table
- [ ] An LLM judge for one fuzzy field (for example: do the must-have skills match?), and how often it agrees with the hand labels on 30 examples
- [ ] A holdout: 20 new job descriptions never looked at while improving. Those numbers are reported too
- [ ] GitHub Actions: tests on every push. The eval runs on demand, with a small spending cap
- [ ] Cost and delay per job description, and one saving (caching or a cheaper model) with before and after

## Rules

- I write the code by hand. No agent framework in this project.
- Any provider. The model name and the prompt version are recorded with every result.
- Job descriptions are copyrighted. Only the labels and the links are committed, not the full texts. Tests use short made-up examples.

## Write-up

"What my first eval set taught me": what broke, how it was found, the numbers before and after.

## Questions I should be able to answer afterwards

1. How do you get reliable structured output from an LLM?
2. How do you know a prompt change made things better?
3. When can an LLM judge be trusted, and how do you check it?
4. What does one request cost, and how would you halve it?
