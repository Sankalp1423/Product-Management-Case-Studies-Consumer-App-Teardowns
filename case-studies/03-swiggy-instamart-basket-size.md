# Case study 3: Swiggy Instamart, growing basket size without hurting delivery experience

> Outside-in analysis using public information only. I have no insider knowledge of Swiggy or Instamart.
> Any number below is labelled **illustrative assumption** and exists to show the method, not to describe Swiggy's real performance.

## 1. Context

Instamart is Swiggy's quick-commerce grocery and essentials service, delivering from local dark stores within minutes. Swiggy's food-delivery users give Instamart a ready cross-sell audience. Publicly, quick commerce is known for small baskets relative to the cost of fast last-mile delivery, so **basket size and order profitability** matter as much as order count. Delivery fees, minimum-order thresholds and free-delivery offers are common levers in the category.

## 2. User segments and jobs to be done

| Segment | Job to be done | What "good" looks like |
|---|---|---|
| Food-delivery regular trying groceries | "Pick up a few things while I'm already in the app" | Easy discovery, low friction |
| Urgent single-item buyer | "I need one thing right now" | Fast, correct, small fee |
| Household restocker | "Fill up on essentials for the week" | Wide range, good prices, reliable availability |
| Late-night / snack buyer | "Get snacks and drinks quickly" | Availability and speed at odd hours |

Focus segment: **urgent single-item buyer**, since small baskets are the key economic and product question.

## 3. Problem framing

**Problem statement:** Many orders are small, driven by a single urgent item. Small baskets make delivery costly relative to value, and fee-based fixes (a minimum order or higher fee) risk losing the very users whose habit we are building.

**Why it matters:** Increasing items per order helps unit economics without relying only on fees. If this is done through useful suggestions rather than pressure, it also improves customer value.

**Tension:** Basket growth versus delivery speed and customer trust. Adding items to a cart must not slow packing or make the order feel "pushed".

**Questions before building:**
1. Which categories are most often bought alone, and what do they pair with naturally?
2. How do users respond to a progress bar toward free delivery versus a fee increase?
3. What is the effect of larger baskets on packing time and on-time delivery?

## 4. North-star and metrics tree

**North-star metric:** **Contribution-positive orders per week**, the number of orders whose revenue covers their variable cost (product margin, delivery, packing, discounts). It forces basket growth and cost discipline to be considered together, rather than celebrating gross order value alone.

```
North-star: Contribution-positive orders per week
├── Volume
│   ├── Orders per week
│   └── Active customers
├── Basket value
│   ├── Items per order
│   ├── Average order value
│   └── Share of orders crossing the free-delivery threshold
├── Margin
│   ├── Product margin per order
│   └── Discount cost per order
└── Cost-to-serve and experience (guardrails)
    ├── Delivery cost per order
    ├── Packing time per order
    ├── On-time delivery rate
    └── Order defect rate
```

## 5. Hypotheses

| # | Hypothesis | Evidence I would look for |
|---|---|---|
| H1 | Single-item orders are concentrated in a small set of categories (for example, dairy, snacks, beverages) with obvious pair items | Category co-purchase analysis |
| H2 | A cart-stage "add-ons" strip with complementary items increases items per order more than a fee increase, at lower churn | A/B test vs. fee experiments |
| H3 | A free-delivery progress bar nudges users to add items they would have bought anyway, increasing basket without hurting satisfaction | Behaviour near the threshold |
| H4 | Larger baskets increase packing time enough to hurt on-time delivery above some size | Operational data by basket size |

## 6. Prioritisation (RICE)

All inputs are **illustrative assumptions**.

| Idea | Reach (%) | Impact | Confidence | Effort (person-months) | RICE |
|---|---|---|---|---|---|
| Cart add-ons strip (complementary items) | 85 | 1 | 70% | 2 | 29.8 |
| Free-delivery progress bar with suggested items | 60 | 1 | 60% | 1.5 | 24.0 |
| "Buy together" bundles on category pages | 40 | 1 | 40% | 3 | 5.3 |
| Raising minimum order value | 100 | 2 | 30% | 0.5 | 120.0 |

**Reading the table:** the raw RICE score for a minimum-order increase is the highest, but it is a trap: Confidence is low and the score ignores the downside (order loss, brand harm, habit damage). This is a reminder that RICE ranks effort-efficiency, not strategic fit. I would run the add-ons strip as the primary experiment, and treat a minimum-order change as a separately risk-gated test with strong guardrails.

## 7. Proposed experiment: Cart add-ons strip

**Hypothesis:** Showing a small strip of complementary, in-stock items in the cart will raise items per order without lowering order completion or on-time delivery.

**Design**
- Population: users with a non-empty cart
- Split: 50/50 randomised at user level (not session level) for 4 weeks
- Control: current cart
- Treatment: cart with a 3-5 item add-ons strip, selected from co-purchase data and in-stock at the serving store

**Primary metric:** Items per order (among completed orders).

**Secondary metrics:** Average order value; add-on attach rate; cart-to-order conversion; contribution per order.

**Guardrails:** Cart-to-order conversion (must not drop beyond tolerance); on-time delivery rate; packing time per order; order defect rate; refund / complaint rate.

**Success criteria (illustrative assumption):** a pre-agreed lift in items per order, with cart-to-order conversion within tolerance and no degradation of on-time delivery. Analyse contribution per order, not just items, to avoid adding low-margin items that raise cost.

**Decision rule:** ship if items per order and contribution per order both improve while guardrails hold; revisit item selection if basket grows but contribution does not.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Add-ons clutter the cart and lower conversion | Limit strip size; measure cart-to-order conversion as a hard guardrail |
| Bigger baskets slow packing and delay deliveries | Monitor packing time by store; cap strip items that are slow to pick |
| Poor recommendations feel pushy | Use co-purchase and in-stock constraints; allow dismissal |
| Short-run lift fades | Track week 3-4 effect separately from week 1 |
| Metric gaming (adding cheap filler items) | Evaluate contribution per order, not only items per order |

## 9. Mini-PRD: Cart add-ons strip

**Problem:** Small baskets make fast delivery expensive relative to order value.
**Goal:** Increase items per order and contribution per order without hurting delivery experience.
**Non-goals:** Fee changes, new loyalty programme, full recommender-system rebuild.

**User stories**
- As a user buying one urgent item, I want relevant suggestions so I can add related items without another order.
- As an operations lead, I want suggestions to avoid items that slow packing so delivery times hold.

**Requirements**
| ID | Requirement | Priority |
|---|---|---|
| R1 | Cart screen shows an add-ons strip of 3-5 items | Must |
| R2 | Items are in stock at the serving store and relevant to cart contents | Must |
| R3 | One-tap add with quantity stepper; strip refreshes after each add | Must |
| R4 | Strip can be hidden by the user for the session | Should |
| R5 | Kill switch per store if delivery guardrails are breached | Must |
| R6 | Events: `addons_viewed`, `addon_added`, `order_placed` (with `addon_count`) | Must |

**Rollout:** a few stores first, 50/50 experiment, staged expansion with store-level monitoring.

**Open questions:** Should suggestions vary by time of day? Which categories should be excluded because they are slow to pick or low margin?
