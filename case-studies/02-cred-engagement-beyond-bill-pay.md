# Case study 2: CRED, engagement beyond monthly bill payment

> Outside-in analysis using public information only. I have no insider knowledge of CRED.
> Any number below is labelled **illustrative assumption** and exists to show the method, not to describe CRED's real performance.

## 1. Context

CRED is an Indian fintech app, publicly known for letting users pay credit card bills and earn rewards (CRED coins) that can be spent on offers and a marketplace. Its audience is publicly positioned as people with strong credit profiles. The core use case, paying a credit card bill, is naturally **monthly and low-frequency**. The business's growth question is how to be useful on the other 28 days without diluting trust with a premium, credit-conscious audience.

## 2. User segments and jobs to be done

| Segment | Job to be done | What "good" looks like |
|---|---|---|
| Disciplined bill payer | "Never miss a due date and get something back for it" | Reliable reminders, smooth payment, clear rewards |
| Multi-card manager | "See all my cards, dues and limits in one place" | Accurate consolidated view, timely alerts |
| Rewards optimiser | "Get the most value from my spending" | Relevant offers, easy redemption |
| Credit-health watcher | "Understand and protect my credit score" | Clear score view, actionable guidance |

Focus segment: **multi-card manager**, who has a recurring reason to check in (dues, limits, statements) beyond paying.

## 3. Problem framing

**Problem statement:** The primary action (pay bill) happens about once per card per month, so most sessions are short and transactional. Users who do not discover or trust other features have little reason to open the app between due dates.

**Why it matters:** Engagement between payment events increases the chance that other products (rewards, marketplace, credit-related services) are discovered, and builds habit that supports retention.

**Constraint:** The audience values trust and relevance. Spammy notifications or irrelevant offers would hurt more than they help.

**Questions before building:**
1. What do users do in the app on non-due-date days, if anything?
2. Are lapsed users lapsing because rewards are not valuable, or because they pay through other channels?
3. Which in-between needs are real: spend tracking, limit management, statement understanding?

## 4. North-star and metrics tree

**North-star metric:** Monthly users who complete a **value action** beyond bill payment (for example: redeem a reward, review spend insights, act on a limit or due alert) in addition to paying a bill. It captures breadth of engagement, not only transactions.

```
North-star: Users with 1+ value action beyond bill payment, per month
├── Reach
│   ├── Monthly active users
│   └── Share of MAU opening the app outside the due-date window
├── Depth
│   ├── Value actions per active user
│   └── Features used per user per month
├── Rewards loop
│   ├── Coins redeemed / coins earned (redemption rate)
│   └── Time from earning to first redemption
└── Trust (guardrails)
    ├── Notification opt-out rate
    ├── Payment success rate
    └── Support contact rate per active user
```

## 5. Hypotheses

| # | Hypothesis | Evidence I would look for |
|---|---|---|
| H1 | Users with 2+ linked cards have more non-payment sessions than single-card users | Session patterns by number of cards |
| H2 | A weekly digest of due dates, limits and spend changes would bring users in mid-cycle | Click-through and next-session behaviour in a test |
| H3 | Users who redeem a reward soon after earning are more likely to stay active | Retention by time-to-first-redemption |
| H4 | Too many promotional notifications increase opt-outs without lifting sessions | Notification experiments with opt-out guardrail |

## 6. Prioritisation (RICE)

All inputs are **illustrative assumptions**.

| Idea | Reach (%) | Impact | Confidence | Effort (person-months) | RICE |
|---|---|---|---|---|---|
| Weekly "money snapshot" digest (dues, limits, spend change) | 70 | 1 | 60% | 1.5 | 28.0 |
| Smart nudge to redeem coins close to a user's typical spend category | 50 | 1 | 50% | 2 | 12.5 |
| Spend insights tab with category breakdown | 40 | 2 | 40% | 4 | 8.0 |
| Shared household cards dashboard | 15 | 2 | 30% | 5 | 1.8 |

**Reading the table:** the digest is cheap, reaches most users, and tests the underlying hypothesis (is there demand for mid-cycle value?) before committing to bigger builds such as a full insights tab.

## 7. Proposed experiment: Weekly money snapshot

**Hypothesis:** A weekly, opt-in, personalised digest (upcoming dues, available limits, a notable spend change) will raise the share of users who perform a value action beyond bill payment within the month.

**Design**
- Population: users with 1+ linked cards active in the past 60 days
- Split: 3 arms: no digest (control), digest via push, digest via in-app card only
- Duration: 6 weeks, randomised at user level

**Primary metric:** Share of users with 1+ value action beyond bill payment in the month.

**Secondary metrics:** Sessions outside the due-date window; digest open rate; redemption rate.

**Guardrails:** Notification opt-out rate; push permission revocation; payment success rate; support contacts; complaint rate on notification content.

**Success criteria (illustrative assumption):** a meaningful, pre-agreed relative lift in the primary metric in at least one treatment arm, with opt-out rate not worse than a pre-set tolerance. Compare push vs. in-app to learn whether the channel or the content drives the effect.

**Decision rule:** ship the arm with best primary-metric lift that holds all guardrails; if push lifts engagement only by raising opt-outs, ship in-app only.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Digest feels like marketing and erodes trust | Strictly informational by default; no offers in version 1 |
| Financial data shown in notifications is sensitive | Mask amounts on lock screen; show details only in the app |
| Opt-outs reduce future reach | Make digest opt-in, frequency controllable |
| Engagement lift does not translate to business value | Track downstream redemption and rewards-related activity, not only opens |
| Accuracy errors in limits or dues | Use only data already shown in the app; add a "last updated" label |

## 9. Mini-PRD: Weekly money snapshot

**Problem:** Between due dates, users have little reason to open the app.
**Goal:** Increase non-payment value actions per active user.
**Non-goals:** New financial products, credit offers, third-party advertising in the digest.

**User stories**
- As a multi-card user, I want a weekly summary of dues and limits so I can plan without opening each bank app.
- As a privacy-conscious user, I want to control whether and how I receive the digest.

**Requirements**
| ID | Requirement | Priority |
|---|---|---|
| R1 | Weekly digest with next dues, available limits, one notable spend change | Must |
| R2 | Opt-in during onboarding and in settings; frequency choice (weekly / monthly / off) | Must |
| R3 | Sensitive amounts hidden from lock-screen preview | Must |
| R4 | Deep link from each item to the relevant in-app screen | Should |
| R5 | In-app card version of the digest | Should |
| R6 | Events: `digest_sent`, `digest_opened`, `digest_item_clicked`, `digest_opt_out` | Must |

**Rollout:** internal dogfood, then 3-arm experiment, then staged rollout of the winning arm.

**Open questions:** What counts as a "notable" change without being alarming? How should the digest behave for users whose bank data is stale?
