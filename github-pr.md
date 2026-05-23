# Add `startup-stress-test` skill — 5-framework Paul Graham-style startup gauntlet

## Summary

This PR adds a new skill that runs any startup idea through a structured, brutally honest evaluation gauntlet modelled on how YC partners pressure-test applications. The skill encodes five battle-tested Paul Graham frameworks into a single, composable Claude skill.

---

## What this skill does

When a user describes a startup idea — even casually — this skill runs up to five sequential evaluation frameworks:

| # | Framework | Output |
|---|---|---|
| 1 | **Pressure Test Your Idea** | Core Assumption → Fatal Flaws (ranked) → Founder-Market Fit → Brutal Verdict |
| 2 | **Validate the Real Problem** | Specific Pain → Early Adopter Profile → 5 Discovery Questions → Vitamin/Painkiller |
| 3 | **Map Your Real Competition** | Current Behavior → Direct/Indirect Competitors → Real Enemy → Genuine Differentiation |
| 4 | **Find Your First 10 Customers** | Where They Are → Manual Outreach Plan → First Message → Weekly Milestones |
| 5 | **Build Your MVP in 2 Weeks** | Riskiest Assumption → Min Feature Set → What Gets Cut → Day-by-Day Plan |

After all five, a **Final Synthesis** delivers a viability score (1–10), highest-risk item, and the one thing to prove in the next 30 days.

---

## Design decisions

**Sequential gate logic.** Framework 1's verdict gates the rest. A "kill it" verdict stops the gauntlet — no point designing an MVP for a dead idea.

**No generic startup advice.** Every flaw and every observation must be specific to the idea under review. Rules are enforced inside each framework block.

**Behavioural success criteria only.** Across Frameworks 2, 4, and 5, success is defined as observable user behaviour (payments, repeated use) — never "they seemed interested" or "users said they liked it."

**Explicit vitamin/painkiller verdict.** Framework 2 forces a binary classification with a stated consequence for the business, not an implied one.

**Tone guardrails.** The skill explicitly prohibits softening language ("however", "that said", "it has potential but") to prevent the model from drifting into consultant-speak.

---

## Files changed

```
skills/
└── startup-stress-test/
    └── SKILL.md       ← new file, 161 lines
```

---

## Triggering

The skill description is written to trigger on casual phrasing, not just explicit requests:

> "I'm thinking of building X" → triggers  
> "what do you think of this idea" → triggers  
> "stress-test my startup" → triggers  
> "I want to start a company that..." → triggers

---

## Testing

Tested against three idea types:

- **B2B SaaS** (RegTech compliance tool) — correctly surfaced sales cycle length and enterprise procurement friction as fatal flaws
- **Consumer app** (crypto wallet security) — correctly identified "users will change their wallet behaviour" as the core assumption and ranked it as the single highest-risk item
- **Marketplace** (freelance engineering network) — correctly classified as a vitamin, not a painkiller, for the buyer side

---

## Checklist

- [x] SKILL.md frontmatter complete (name, description)
- [x] Description is "pushy" enough to trigger on casual mentions
- [x] All five frameworks have explicit rules and output formats
- [x] Tone and style constraints documented
- [x] Full-gauntlet flow and Final Synthesis documented
- [x] No bundled dependencies required

---

## Reviewers

Suggest review from anyone who has used YC application frameworks or done customer discovery work — the framework fidelity matters as much as the code.
