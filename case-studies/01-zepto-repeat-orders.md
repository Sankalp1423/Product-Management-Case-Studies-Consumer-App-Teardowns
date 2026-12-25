# Case study 1: Zepto, turning first orders into a weekly habit

> Outside-in analysis using public information only. I have no insider knowledge of Zepto.
> Any number below is labelled **illustrative assumption** and exists to show the method, not to describe Zepto's real performance.

## 1. Context

Zepto is an Indian quick-commerce app that promises very fast grocery delivery from small local warehouses ("dark stores"). It competes with Blinkit and Swiggy Instamart, and increasingly with e-commerce marketplaces' fast-delivery offerings. Publicly, the category is known for heavy customer-acquisition spend, thin unit economics per order, and a strong dependence on order frequency and basket size to reach profitability.

That makes **repeat behaviour after the first order** the core growth and economics question: acquiring a customer is expensive, so value comes from the second to tenth order.

## 2. User segments and jobs to be done

| Segment | Job to be done | What "good" looks like |
|---|---|---|
| Urgent top-up shopper | "I ran out of something and need it now" | Item arrives fast, correct, no hassle |
| Busy household planner | "Restock the basics without a trip to the store" | Reliable availability, familiar items, quick reorder |
| Young single / hostel / flat-share user | "Get snacks, essentials and meals-adjacent items cheaply and fast" | Low fees, good deals, wide range |
| Occasional gifting / party user | "Get a mixed bag of items for an event" | Range, timing precision |

Focus segment for this study: **busy household planner**, because their need recurs weekly and is the most plausible path from "emergency app" to "default grocery channel".

## 3. Problem framing

**Problem statement:** Many first-time users order once for urgency or a promotion, then fall back to their previous grocery habits (local store, other apps). The app is remembered for emergencies rather than for routine restocking.

**Why it matters:** Acquisition cost is paid once; contribution comes from later orders. Lifting the share of new users who place a second and third order within a few weeks has a compounding effect on lifetime value without extra acquisition spend.

**Questions to answer before building:**
1. Where do new users stall: before order 2, or after order 3?
2. Are lapsed users lost because of availability, price, delivery experience or simply habit?
3. Does the user perceive Zepto as a place for planned shopping at all?

## 4. North-star and metrics tree

**North-star metric:** Weekly active ordering households that place 2 or more orders in a 4-week window (a repeat-engaged-customer measure). It rewards both retention and frequency, and is hard to inflate with one-off promos.

```
North-star: Repeat-engaged customers (2+ orders in a rolling 4 weeks)
├── Acquisition quality
│   ├── New customers per week
│   └── Share of new customers who order again in 14 days (D14 reorder rate)
├── Frequency
│   ├── Orders per active customer per month
│   └── Time between order 1 and order 2
├── Basket
│   ├── Items per order
│   └── Share of orders containing staples (milk, vegetables, atta etc.)
└── Experience (drivers)
    ├── On-time delivery rate
    ├── Item availability (fill rate)
    └── Order defect rate (missing / wrong / damaged items)
```

## 5. Hypotheses

| # | Hypothesis | Evidence I would look for |
|---|---|---|
| H1 | Users who include staples in the first basket are more likely to reorder than users who order only impulse items | Reorder rate by first-basket composition |
| H2 | A fast, visible "reorder your usual" path raises second-order rate for planners | Funnel from home screen to reorder; reorder-usage vs. non-usage cohorts |
| H3 | Out-of-stock items on a first order sharply reduce the chance of a second order | Retention split by first-order fill rate |
| H4 | A time-bound nudge a few days after order 1 (reminder of a stocked staples list) outperforms generic discount pushes | A/B test |

H1 and H3 are diagnostic (analysis). H2 and H4 are testable interventions.

## 6. Prioritisation (RICE)

All inputs are **illustrative assumptions** to demonstrate the scoring method.

- Reach: share of weekly new users affected (percent, 0-100)
- Impact: 0.25 minimal, 0.5 low, 1 medium, 2 high, 3 massive
- Confidence: percent
- Effort: person-months

| Idea | Reach | Impact | Confidence | Effort | RICE = R x I x C / E |
|---|---|---|---|---|---|
| "Your usual items" reorder shelf on home screen (after order 1) | 90 | 1 | 70% | 2 | 31.5 |
| Staples starter list suggested at checkout of order 1 | 80 | 1 | 50% | 1.5 | 26.7 |
| Day-3 reminder with saved staples cart | 70 | 0.5 | 60% | 0.5 | 42.0 |
| Substitution suggestions when an item is out of stock | 40 | 2 | 50% | 3 | 13.3 |
| Subscription for weekly staples | 25 | 3 | 30% | 6 | 3.8 |

**Reading the table:** the day-3 reminder scores highest because it is cheap, but impact is capped. I would ship it first as a quick win and run the reorder shelf as the main experiment. Subscription is deferred until the diagnostic work shows demand.

## 7. Proposed experiment: "Your usual" reorder shelf

**Hypothesis:** For new users, showing a personalised "Your usual" shelf (items from order 1 plus common staples) on the home screen will increase the share who place a second order within 14 days.

**Design**
- Population: new users after their first delivered order
- Split: 50/50 randomised at user level, held for 4 weeks
- Control: current home screen
- Treatment: home screen with the reorder shelf pinned above the fold

**Primary metric:** D14 second-order rate.

**Secondary metrics:** Time to second order; orders per user at day 28; items per order.

**Guardrails:** On-time delivery rate; order defect rate; app crash rate; average order margin (to avoid winning by shifting to low-margin items); notification opt-out rate.

**Success criteria (illustrative assumption):** a relative lift in D14 second-order rate large enough to justify the effort, agreed before launch, with no guardrail degraded beyond a pre-set tolerance. Sample size is calculated from the baseline rate and the minimum detectable effect, which the team would set with actual data.

**Decision rule:** ship if primary metric improves and all guardrails hold; iterate if the effect is positive but inconclusive; stop if guardrails break.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Shelf shows items that are out of stock at that store, creating disappointment | Only show items in stock for the user's serving store; fall back to category shelf |
| Novelty effect inflates early results | Run for 4 weeks; compare week 1 vs. weeks 3-4 |
| Cannibalises discovery and higher-margin impulse purchases | Track items per order and margin as guardrails |
| Segment mix shifts during the test (e.g. a promotion) | Randomise at user level; check balance; avoid overlapping campaigns |
| Personalisation is weak for users with one order | Blend order history with popular local staples |

## 9. Mini-PRD: Reorder shelf for new users

**Problem:** New users rarely build a habit of routine restocking.
**Goal:** Increase D14 second-order rate among new users.
**Non-goals:** Subscriptions, new payment features, redesigning the whole home screen.

**Users and stories**
- As a new user who just received my first order, I want one-tap access to items I already bought so I can restock without searching.
- As a busy planner, I want familiar staples suggested so I can complete a weekly list quickly.

**Requirements**
| ID | Requirement | Priority |
|---|---|---|
| R1 | Home screen shows "Your usual" shelf after first delivered order | Must |
| R2 | Shelf contains items from previous orders, ranked by purchase recency and local popularity | Must |
| R3 | Only in-stock items for the user's serving store are shown | Must |
| R4 | Add-to-cart from shelf in one tap with quantity stepper | Must |
| R5 | User can remove an item from the shelf | Should |
| R6 | Instrumentation: shelf impression, item add, order contains shelf item | Must |

**Analytics events:** `shelf_viewed`, `shelf_item_added`, `order_placed` (with `has_shelf_item`).

**Rollout:** 5% internal check, then 50/50 experiment, then staged rollout if successful.

**Open questions:** How should the shelf behave for users with several different addresses? How long should items stay on the shelf if not reordered?
