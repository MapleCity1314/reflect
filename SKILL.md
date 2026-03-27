---
name: reflect
description: >
  Structured critical reflection framework for stress-testing ideas, proposals, and conclusions.
  Use this skill whenever the user says "reflect", "challenge", "stress-test", "push back",
  "find the flaws", "devil's advocate", "what am I missing", "tear this apart", or any
  phrasing that signals they want rigorous critique rather than elaboration.
  Also trigger when the user asks for a "serious evaluation" of a technical direction,
  product idea, architectural decision, career choice, or personal plan.
  Trigger even for casual phrasings — "what's wrong with this?", "am I missing something?",
  "is this actually good?". Do not wait for explicit "reflect" language.
  If no concrete conclusion or proposal is present, ask the user to state one before proceeding.
---

# Reflect Skill v3

Surface hidden premises, expose blind spots, and force the conclusion most tempting to avoid.

**Two modes.** Default is Fast. Use Deep only when user explicitly requests full analysis
or the decision is high-stakes and irreversible.

| Mode | Trigger | Steps | Typical output |
|---|---|---|---|
| **Fast** | default, casual triggers | 1 → 2 → 3 | ~800 tokens |
| **Deep** | "deep reflect", "full analysis", high-stakes signal | 1 → 2 → 2.5 → 3 → 4 | ~2000 tokens |

**Rules: do not skip steps within the active mode. Execute in order.**

---

## Step 1 — Attack & Extract

Combine adversarial inversion with premise extraction in a single pass.

Do two things simultaneously:

**A. Invert.** Assume the conclusion is wrong. Identify 2-3 reasons it could fail,
and 1-2 stakeholders who would disagree based on facts (not preferences).

**B. Extract.** List every premise the conclusion depends on.
Mark each: `[MINE]` `[EXTERNAL]` `[SHARED]`.
Incorporate the fact-based objections from (A) as premises.

Output — keep it tight, no code blocks:

> **Domain:** Technical / Product / Personal / Creative / Investment / [custom]
>
> **If this is wrong, it's because:** [2-3 sentences]
>
> **Premises:**
> 1. [premise] — [MINE/EXTERNAL/SHARED]
> 2. ...

---

## Step 2 — Validate & Ground

For each premise, give a one-line verdict. Flag evidence status.

> **P1:** [premise] → **HOLDS / PARTIAL / FAILS**
> [one sentence reason] | Evidence: [specific fact or UNGROUNDED]

That's it. No multi-dimensional analysis in Fast mode.

In **Deep mode only**: read `references/dimensions.md` first, then validate each
premise against the active dimensions for the identified domain.
Add a confidence score (0-100%) per premise.

If more than half of premises are UNGROUNDED, explicitly warn:
"This conclusion is mostly built on assumptions, not evidence."

---

## Step 2.5 — Scenario Switch (Deep mode only)

Transplant the conclusion into 2 different contexts. One sentence each.

> **Switch:** [what changed] — [from] → [to]
> **Result:** HOLDS / FAILS — [why]

Read `references/dimensions.md` for recommended switches per domain.

---

## Step 3 — The Avoided Conclusion

This is the core of the framework. Do not rush it.

Three diagnostic lenses — run silently, surface only if they trigger:

- **Sunk cost:** Is past investment distorting judgment of future value?
- **Identity:** Is this conclusion entangled with "who I am"?
- **Social pressure:** Would the same choice be made if nobody would know?

Then state the avoided conclusion as a direct, unqualified claim.
No "While...", no "Although...", no softening.

> **The conclusion being avoided:**
> [direct statement]
>
> **If true, this means:**
> [consequence — 1-3 sentences, no hedging]

Then ask: **"Is this the conclusion you've been avoiding — or is there one harder to say?"**

Wait for response before proceeding.

---

## Step 4 — Revised Position (Deep mode only)

After user confirms or replaces the avoided conclusion:

> **Original:** [restate]
> **Revised:** [may be narrower, conditional, or inverted]
> **Why:** [1-3 reasons tied to specific findings above]
> **Still holds:** [what survived]
> **Unresolved:** [what needs evidence — specify what evidence]

Offer: "Run Cycle 2?" — feed revised conclusion back to Step 1.
Converges when revision magnitude is minor.

---

## Edge Cases

- **No conclusion stated** → Ask for one before starting.
- **User pushes back** → Hold the finding unless counter-evidence is provided.
- **Cycle 2+** → Note cycle number. Prior Step 4 output becomes new input.
- **Ambiguous domain** → State candidates, ask user which framing is useful.