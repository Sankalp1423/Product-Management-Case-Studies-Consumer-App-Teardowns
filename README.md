# PM Case Studies

Three outside-in product teardowns of well-known Indian consumer apps, written as practice for product management work. Each one follows the same structure so they can be compared, and the `templates/` folder holds the reusable versions.

## Read this first

- These are **outside-in analyses using public information only**. I have no insider knowledge of Zepto, CRED or Swiggy and make no claim to.
- Where a number is needed to demonstrate a method (for example RICE scoring), it is labelled **illustrative assumption**. No statistics or quotes in this repo are sourced from the companies.
- The goal is to show structured product thinking, not to assert what these companies should do.

## Case studies

| # | Product | Focus | Core question |
|---|---|---|---|
| 1 | [Zepto](case-studies/01-zepto-repeat-orders.md) | Repeat orders | How do new users become weekly restockers? |
| 2 | [CRED](case-studies/02-cred-engagement-beyond-bill-pay.md) | Engagement | What brings users back between monthly bill payments? |
| 3 | [Swiggy Instamart](case-studies/03-swiggy-instamart-basket-size.md) | Basket size | How to grow basket value without hurting delivery experience? |

## Structure of each case study

1. Context
2. User segments and jobs to be done
3. Problem framing
4. North-star metric and metrics tree
5. Hypotheses
6. Prioritisation with a RICE table
7. Proposed experiment: design, primary and secondary metrics, guardrails, decision rule
8. Risks and mitigations
9. Mini-PRD

## Templates

| File | Use |
|---|---|
| [templates/prd-template.md](templates/prd-template.md) | One-page PRD skeleton |
| [templates/rice-sheet.csv](templates/rice-sheet.csv) | RICE scoring sheet with formula column |
| [templates/experiment-brief.md](templates/experiment-brief.md) | Experiment brief with hypothesis, guardrails and decision rule |

## Related

See [product-metrics-playbook](https://github.com/manasmaheshwari/product-metrics-playbook) for the SQL and Python behind funnel, retention and conversion analysis.

## License

MIT, see [LICENSE](LICENSE).
