---
name: score-product
description: Scores a dropshipping product idea out of 50 on demand, margin, shipping, competition and risk, with a go / maybe / no verdict. Use when judging any product idea.
---

# Score a product

Score each category 1-10 and explain each score in one line with evidence.

| Category | 10 looks like | 1 looks like |
|----------|---------------|--------------|
| **Demand** | Clearly rising, multiple sources | One viral post, or fading |
| **Margin** | 3x+ markup, $20+ gross profit per order | Under 2x, or under $10 profit |
| **Shipping** | Light, small, unbreakable, under 10 days to US | Heavy, fragile, 3+ weeks |
| **Competition** | Few stores, weak listings, bad reviews to beat | Dozens of identical stores and ads |
| **Risk** (higher = safer) | One-size, low returns, no regulation, no IP issues | Sizing returns, certifications, trademarks |

## Verdict

- **40-50: Go.** Worth ordering a sample and testing.
- **28-39: Maybe.** Test only if it fits the store's niche or a weakness can be fixed.
- **Below 28: No.**
- **Automatic No** for any trademark/brand knockoff or a product needing safety certification we don't have, regardless of score.

## Output format

```
### <Product name> - <score>/50 - <Go | Maybe | No>
- Demand: x/10 - reason (source)
- Margin: x/10 - cost $_, sell $_, profit $_ (source)
- Shipping: x/10 - reason
- Competition: x/10 - reason (source)
- Risk: x/10 - reason
- Biggest risk: ...
```
