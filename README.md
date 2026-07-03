# startup-stress-test

A Claude skill that runs a startup idea through five sequential, Paul Graham-style evaluation frameworks — modeled on how YC partners pressure-test applications.

## What it does

Given a startup idea (even described casually), the skill works through five frameworks in order:

| # | Framework | Output |
|---|---|---|
| 1 | Pressure Test Your Idea | Core assumption → fatal flaws (ranked) → founder-market fit → brutal verdict |
| 2 | Validate the Real Problem | Specific pain → early adopter profile → 5 discovery questions → vitamin/painkiller call |
| 3 | Map Your Real Competition | Current behavior → direct/indirect competitors → real enemy → genuine differentiation |
| 4 | Find Your First 10 Customers | Where they are → manual outreach plan → first message → weekly milestones |
| 5 | Build Your MVP in 2 Weeks | Riskiest assumption → minimum feature set → what gets cut → day-by-day plan |

It's designed to trigger automatically whenever a startup idea, side project, or new venture comes up in conversation — not just when explicitly asked to "evaluate" or "validate" something.

## Contents

- `README.md` — this file
- `github-pr.md` — the original PR description written when this skill was proposed; kept for context on scope and intent

## Status

This repo tracks the skill's design and rationale. The skill itself is distributed and run as a Claude skill/plugin, not as standalone application code.
