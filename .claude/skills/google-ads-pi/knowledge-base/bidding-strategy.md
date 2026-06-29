# Bidding Strategy — Google Ads for MVA PI Law Firms

Bidding is a function of data volume. Pick the strategy that matches your current data, not the most sophisticated-sounding option. In PI, Smart Bidding without sufficient data is actively harmful — it chases a target it cannot learn toward and either over-spends or under-delivers.

---

## The Progression by Conversion Volume

| Conversions/Month (Per Campaign) | Strategy | Why |
|---|---|---|
| 0-15 | Manual CPC | Not enough data for any automated strategy. Control spend, gather signal. |
| 15-30 | Maximize Conversions (no target) | Enough to let Google push toward conversions without a specific cost target. |
| 30+ stable | Target CPA (tCPA) | Now a target is meaningful. Set at or above trailing 30-day actual CPA. |
| Revenue values tracked | Target ROAS (tROAS) | Only when you pass real case values back to Google — not applicable for most PI firms without advanced integration. |

**Rule of thumb:** Smart Bidding needs 30 conversions in 30 days per campaign to learn effectively. Below that, it is guessing. And at PI CPCs, guessing costs a lot.

---

## Manual CPC — The Right Starting Point for PI

Manual CPC gives full control when you are building initial data. It does not require conversion history to function. For PI accounts that are new or generating fewer than 15 conversions/month, this is not a fallback — it is the correct strategy.

**How to set Manual CPC bids:**

Start with estimated first-position bids from Google's Keyword Planner, then adjust based on performance data:

- High-intent keywords (Tier 2): Set bids to maintain position 1-3. PI clients searching with purchase intent will click the top results. Position 4+ loses significant click share in PI.
- Problem-aware keywords (Tier 4): Lower bids. These convert at lower rates and should not be competing at $100+ CPC.
- Brand keywords: Bid enough to maintain top position — usually much cheaper than non-brand.

**Bid adjustment levers in Manual CPC:**

| Dimension | Typical Adjustment | When to Use |
|-----------|-------------------|-------------|
| Mobile devices | +15% to +30% | Most PI searches are mobile — adjust up once you confirm mobile converts |
| Time of day | -50% (midnight-6am) | Clicks after hours rarely reach intake; reduce during unstaffed hours OR keep them and use call tracking to route to on-call |
| Day of week | -20% (Sunday if intake closed) | Adjust to actual intake staffing hours |
| Location (city-level) | +10-20% for highest-value cities | If some cities produce higher-value cases, bid up there |
| Audience (remarketing) | +20-40% for website visitors | RLSA — people who visited your site are more likely to convert |

---

## Moving to Maximize Conversions

When you hit 15-30 conversions/month in a campaign, switch from Manual CPC to Maximize Conversions (no tCPA target set).

**What this does:** Google automatically adjusts bids auction-by-auction to get the most conversions within your daily budget. No specific cost target — just maximize volume.

**Why no target yet:** With 15-30 conversions, Google has directional signal but not enough to hit a precise cost target reliably. Setting a tCPA too early causes under-delivery as Google rejects auctions that don't meet the target.

**What to watch:**
- CPA may rise initially as Google experiments — give it 2 weeks before judging
- If CPA rises above 1.5x your TCPR-derived target and stays there: revert to Manual CPC and rebuild data
- If volume grows and CPA is acceptable: proceed to tCPA when you hit 30+ conversions/month

---

## Target CPA (tCPA) — When the Account is Ready

**Pre-requisites:**
- 30+ conversions in the last 30 days for this campaign
- Consistent conversion tracking (no gaps, no major tracking changes in last 30 days)
- Conversion actions are measuring what you actually care about (calls + qualified form fills — NOT just any page visit or click)

**How to set tCPA:**

Derive the target from TCPR:
```
Target CPA (Google tCPA) = TCPR x Qualification Rate x Retention Rate

Example:
TCPR = $1,000
Qualification Rate = 35%
Retention Rate = 65%

tCPA = $1,000 x 0.35 x 0.65 = $227.50

Round to: $230
```

This says you are willing to pay $230 per raw lead/call, assuming your intake converts at those rates.

**Setting the target:**
- Set tCPA at or slightly above your trailing 30-day actual CPA
- Do NOT set aggressively low — Google stops bidding on auctions it cannot win at that cost
- If your actual CPA is $280 and you set tCPA at $150, delivery collapses

**Moving the target:**
- Move in ±10-15% steps
- Wait 1-2 weeks between changes (each change restarts learning)
- Never change tCPA and budget in the same week — two changes at once makes it impossible to know what caused any performance shift

**Learning period:** After any major change (strategy switch, tCPA change, budget change > 30%), expect 1-2 weeks of instability. Do not panic-edit inside the learning period.

---

## The PI Trap: Optimizing to the Wrong Conversion

Smart Bidding optimizes to whatever you tell it is a conversion. If you track only form fills — including from people who drove drunk and want to know their rights — Google will fill your form with those people.

**In PI, you must track what actually converts:**

**Primary conversion events (weighted highest):**
- Phone calls to the firm from the ad (call extension clicks or call-only ads)
- Phone calls to the firm from the landing page (via call tracking number on page)
- Form submissions on contact/case evaluation page

**Secondary conversion events (track but weight lower):**
- Chat initiations on website
- Click-to-map (local intent signal, not a conversion itself)

**Do NOT count as conversions:**
- Time on site (meaningless for bid optimization)
- PDF downloads (informational, not intent to hire)
- Homepage visits (traffic, not conversion)
- Any interaction that could happen without injury intent

**Offline conversion import (advanced, high-value):**
Once intake is tracked properly in a CRM, import offline conversion data back into Google Ads:
- QCI status: when intake marks a lead as qualified, import that signal back
- Retained case: when a retainer is signed, import that signal

This teaches Google's algorithm to find more people who become retained cases — not more people who fill out any form. This is the single highest-impact technical move in a mature PI Google Ads account.

---

## Budget Mechanics

**Daily vs. monthly budgets:**
Google allows campaigns to spend up to 2x the daily budget on a single day (it balances over the month). Do not panic at a single-day overspend.

**Budget allocation across campaigns:**
```
Brand Campaign: ~5-10% of total budget (cap tightly — it converts well but volume is limited)
High-Intent MVA Campaign: ~60-70% of total budget (primary driver of cases)
Problem-Aware Campaign: ~15-20% of total budget (secondary, only after Tier 2 proven)
Competitor Campaign: ~5-10% of total budget
Remarketing Campaign: $200-500/month fixed (small but high ROAS)
```

**When to increase budget on a campaign:**
- Campaign is conversion-limited (budget runs out before the day ends)
- CPA is at or below target
- Quality leads are being generated (verified by intake QCI rate)

**When to hold budget steady:**
- CPA is above target — more budget amplifies the problem
- Learning phase is active — wait for stability before scaling
- Intake team is at capacity — generating more leads than can be processed degrades QCI rate as callbacks slow down

---

## Bid Adjustments and Campaign Modifiers

**Mobile:** In PI, most searches are on a mobile device (often immediately after an accident or in the days following). Default to no reduction on mobile and monitor. If mobile converts at a similar rate to desktop, apply +10-20% mobile bid adjustment to prioritize those clicks.

**Time of day (ad scheduling):**
Review your call time distribution report. Most PI calls happen between 9am-6pm. After-hours clicks still happen — the question is whether the firm's call routing handles them.

- If firm has 24/7 intake: run ads all hours
- If firm closes at 6pm: consider reducing bids 50-70% from 9pm-7am (people who click and reach voicemail rarely call back)
- If firm uses after-hours answering service: run full hours, route after-hours calls to service

**Location (geographic bid adjustments):**
If the firm serves multiple cities and some produce higher-value cases (larger settlements, better liability situations), apply +10-20% bid adjustments to those cities.

---

## Monitoring Schedule

**Daily:** Check total spend vs. budget, conversion count, any anomalies (CPC spike, zero conversions)

**Weekly:** Review CPA by campaign, search terms audit, keyword performance (pause keywords with 5+ conversions above tCPA), add negatives

**Monthly:** Full account review — TCPR calculation against actual retained cases from CRM, budget reallocation across campaigns, Quality Score review, ad copy performance comparison

---

## Related Files

- **intent-first-strategy.md** — Why Tier 2 gets the majority of budget
- **account-structure.md** — Campaign separation that enables campaign-level bid strategies
- **keyword-strategy.md** — Keyword volume affects whether Smart Bidding can work
- **call-tracking-and-intake.md** — How conversion tracking feeds bidding strategy data
