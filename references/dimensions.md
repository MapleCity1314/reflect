# Reflect — Dimension Reference

Load this file only in Deep mode. Do not load for Fast Reflect.

## Validation Dimensions by Domain

### Technical
| Dimension | Question |
|---|---|
| Feasibility | Can this be done? At what effort? Primary blocker? |
| Control | Who owns the critical path? What if uncontrolled parts fail? |
| Ecosystem | Who must adopt this? What's their motivation? Cold-start problem? |
| Competition | Does this exist? Is differentiation sustainable? |
| Timing | True now? True in 3 years? Window open/closing/not yet? |

### Product
Same as Technical.

### Personal
| Dimension | Question |
|---|---|
| Feasibility | Can this be done? At what effort? |
| Control | Who owns the critical path? |
| Cost-benefit | Realistic cost (time/money/opportunity)? Return proportionate? |
| Reversibility | Can this be undone? Cost of reversal? |
| Timing | True now? True in 1 year? |

### Creative
| Dimension | Question |
|---|---|
| Feasibility | Can this be done? |
| Audience fit | Who must respond? Motivation? |
| Differentiation | Is this being said already? Does it reach intended reader? |
| Timing | True now? True in 6 months? |

### Investment
| Dimension | Question |
|---|---|
| Feasibility | Can this position be entered/exited? |
| Asymmetry | Upside:downside ratio? Favorable even if partially correct? |
| Correlation | Concentrates or diversifies vs existing positions? |
| Catalyst | What event validates this? Time window? |
| Edge | Information advantage source? Structural/temporal/analytical? Sustainable? |
| Timing | Window open/closing? |

### Custom Domain
If none of the above fit, construct 3-5 dimensions:
1. Identify what could go wrong in this specific domain
2. Write a one-sentence question per dimension
3. Proceed with those dimensions

## Scenario Switches by Domain

| Domain | Recommended switches |
|---|---|
| Technical | Control: self-built → third-party; Scale: prototype → production; Time: now → 3yr |
| Product | Principal: solo → enterprise; Market: early-adopter → mainstream |
| Personal | Time: now → 1yr; Commitment: part-time → full-time; Outcome: success → failure |
| Creative | Audience: current → different; Medium: this → another; Time: now → 6mo |
| Investment | Regime: bull → bear; Horizon: short → long; Size: small → concentrated |

## Deep Mode Output Format

Per-premise validation in Deep mode:

```
Premise N: [text]
- [Dim 1]: [assessment]
- [Dim 2]: [assessment]
Confidence: [0-100]% — Basis: [evidence / reasoning / assumption]
Status: HOLDS / PARTIAL / FAILS
Evidence: [fact/data or UNGROUNDED]
```