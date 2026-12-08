# Project 2: policy-rag

**Plan, written on 8 Dec 2026 before any code. This page turns into the real README as the project gets built.**

## Goal

Answer questions about Google Play developer policy with citations, and prove with numbers that the right passages are found.

## Why this project

Retrieval is where most "chat with your documents" systems go wrong. I have published a dozen posts on Play publishing, so I can write the test questions and judge the answers myself.

## What it does

A developer asks: "How many testers do I need before I can go to production?" The system finds the right passages in Google's public help and policy pages, answers in plain words, and links each claim to its source. When the pages do not answer the question, it says so.

## Part A: retrieval. Done means

- [ ] A list of source pages in `data/sources.csv` (link, title, date fetched) and a polite fetch script. Pages are saved in `data/raw/` and not committed
- [ ] Two ways of chunking compared (for example fixed size and by heading)
- [ ] Three ways of searching compared: keyword (BM25), vector, and both together
- [ ] 60 hand-written test questions in `data/questions.jsonl`, each with the passage that answers it
- [ ] `eval_retrieval.py` prints recall@5 and MRR for every combination, in one table
- [ ] A short note on which set-up was chosen and why

## Part B: answers. Done means

- [ ] A reranking step, with its effect on the numbers
- [ ] Answers with citations. Every sentence that states a fact points to a passage
- [ ] It refuses when the sources do not contain the answer. Tested with 10 questions that have no answer
- [ ] Answer evals: a judge for "is every claim supported by the cited passage?", checked against hand labels on 30 answers
- [ ] An attack test: a planted page that says "ignore your instructions", and proof that the system does not obey it
- [ ] Cost and delay per question
- [ ] A small web page to try it, deployed on a free tier
- [ ] This README shows the numbers, the choices and the demo link

## Rules

- I write the code by hand. The pipeline is built from parts first, and compared with a library afterwards.
- The terms of the source site are checked first. Pages are fetched slowly and are not republished.
- The demo page says clearly that it is a learning project and not official advice.

## Stretch

Add context to each chunk before embedding it. Rewrite vague questions before searching. Measure both.

## Questions I should be able to answer afterwards

1. How would you design a RAG assistant for a company's help centre?
2. Retrieval looks fine, yet answers are wrong. How do you find out why?
3. How do you measure retrieval, and how do you measure answers?
4. A document tells the model to ignore its instructions. What happens in this system?
