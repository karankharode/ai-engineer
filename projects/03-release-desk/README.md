# Project 3: release-desk

**Plan, written on 8 Dec 2026 before any code. This page turns into the real README as the project gets built.**

## Goal

An agent that answers "where does each of my products stand, and what should I do next?" from real sources, and an MCP server that offers its tools to any AI client.

## Why this project

I run AI agents every day through existing tools. This project builds one in code, makes it safe, and measures it.

## What it does

A question comes in: "Which products have a broken live page?" or "Draft the release note for the last deploy."
The agent calls tools, reads the results, and answers. Anything that writes a file or changes something waits for a yes from a person.

Tools to start with, all read-only:

- `list_products()`: from a small registry file
- `get_web_status(product)`: is the live page up, and when was the last deploy?
- `get_store_status(product)`: from status files
- `read_changelog(product)`

One write tool: `draft_release_note(product)`. It shows the draft and saves it only after approval.

This repo uses a demo registry with made-up products. Real data stays outside the repo, reached through a path in `.env`.

## Part A: the agent. Done means

- [ ] The loop written by hand, with no framework: messages, tool calls, tool results, a stop rule, a step limit
- [ ] Tool errors are handled: the model sees the error and can try again
- [ ] An approval step in front of every write
- [ ] Every run is saved as a transcript that can be read
- [ ] 20 test tasks in `data/tasks.jsonl`, each with the expected answer and the tools it should use
- [ ] `eval_agent.py` prints the success rate, the average number of steps and the cost per task

## Part B: MCP and safety. Done means

- [ ] An MCP server, built with the official Python SDK, that offers the same tools
- [ ] It works from a real client (Claude Code or the Claude desktop app)
- [ ] Agent evals in three parts: were the right tools called, how many steps, is the final answer right (a judge, checked against hand labels)
- [ ] An attack test: a tool result that contains instructions. The agent must not follow them
- [ ] The same agent rebuilt with one agent framework or SDK. The amount of code and the behaviour are compared in a short table
- [ ] This README shows the numbers, a diagram of the loop, and a 60-second demo video

## Rules

- I write the code by hand.
- Read-only tools first. A write tool comes last and always asks.
- The official MCP docs are the reference. Many tutorials online use an older version.

## Questions I should be able to answer afterwards

1. When is a fixed workflow the right choice, and when an agent?
2. What makes a tool easy for a model to use well?
3. How do you test an agent?
4. An agent can spend money. How do you make that safe?
