# Account Structure — Google Ads for PI MVA Law Firms

How to organize the account so you have clean performance data, tight budget control, and bidding strategies that can actually learn.

---

## Campaign Separation Principles

Separate campaigns when any of the following is true:
- Different budget requirements (brand needs small cap; high-intent needs the majority)
- Different conversion rates that would corrupt bidding signals if mixed
- Different geographic targets
- Different offer or landing page
- Different intent tier (high-intent vs. problem-aware searchers need different messaging)

For PI MVA specifically, separate by intent AND by accident type if volume justifies it.

---

## Recommended Account Structure

### Campaign 1: Brand
- **Keywords:** Firm name variants, misspellings, "firm name + attorney/lawyer/reviews"
- **Budget:** Minimum needed to maintain top-of-page on all brand terms (usually $5-$30/day)
- **Bid strategy:** Target Impression Share (top of page, 90%+ target)
- **Match type:** Exact and Phrase only — never broad on brand terms
- **Geo:** Same as all other campaigns (licensed states/cities only)
- **Ad groups:** 1 ad group ("Brand - Firm Name")
- **Landing page:** Homepage or main contact page

---

### Campaign 2: MVA — High Intent — [City/State]
- **Keywords:** "car accident lawyer [city]," "auto accident attorney near me," "MVA attorney [city]," all variants
- **Budget:** 50-70% of total non-brand budget
- **Bid strategy:** Manual CPC or Maximize Conversions (no tCPA until 30 conversions/month)
- **Match type:** Phrase match primarily. Exact match on top performers. No broad until data justifies.
- **Geo:** Precise location — specific cities or counties the firm serves
- **Ad groups:** 1 ad group per accident type + 1 general high-intent ad group
- **Landing page:** Dedicated MVA case evaluation page with click-to-call above the fold

**Suggested ad groups within Campaign 2:**
| Ad Group | Theme |
|----------|-------|
| General MVA | car accident lawyer, auto accident attorney, motor vehicle accident lawyer |
| Rear-End Collision | rear end collision attorney, rear end accident lawyer, rear ended car accident |
| Drunk Driver | drunk driver accident lawyer, DUI accident attorney, hit by drunk driver |
| Hit and Run | hit and run attorney, hit and run accident lawyer |
| Uninsured Motorist | uninsured motorist attorney, hit by uninsured driver lawyer |
| Whiplash / Soft Tissue | whiplash attorney, soft tissue injury car accident lawyer |

Build only the ad groups where you have keyword volume. Do not create 10 empty ad groups for the sake of structure.

---

### Campaign 3: MVA — Problem Aware — [City/State]
- **Keywords:** "what to do after car accident," "do I need a lawyer after accident," "car accident settlement," "should I get a lawyer for car accident"
- **Budget:** 15-25% of total non-brand budget (after Tier 2 is proven)
- **Bid strategy:** Manual CPC or Maximize Conversions (separate from Campaign 2 — conversion rates differ)
- **Geo:** Same as Campaign 2
- **Ad groups:** Group by question type (decision questions, settlement questions, insurance questions)
- **Landing page:** Content-forward page that answers the question, then leads to consultation CTA

---

### Campaign 4: Competitors (Optional)
- **Keywords:** Competitor firm names, "[Competitor] reviews," "[Competitor] alternatives"
- **Budget:** 5-10% of non-brand budget
- **Bid strategy:** Manual CPC (competitor CPCs are often high, control spend manually)
- **Match type:** Exact and Phrase only
- **Negative keywords:** Add your own firm name to prevent overlap
- **Landing page:** Comparison or differentiation page ("Why choose [Your Firm]")
- **Note:** Check state bar rules on competitor advertising before launching. Some states have restrictions.

---

### Campaign 5: Remarketing (Google Display Network only)
- **Audience:** Website visitors in last 30 days who did not convert (no call, no form)
- **Budget:** $200-$500/month (small, always-on)
- **Bid strategy:** Target CPA or manual
- **Placements:** Display Network only — NOT Search (search remarketing is handled through RLSA bid adjustments on Campaign 2)
- **Ad format:** Responsive display ads with testimonial or urgency messaging

---

## Ad Group Architecture

Each ad group represents one search intent that one set of ads can address honestly. If two keyword themes would need completely different headlines or landing pages — split them into separate ad groups.

**Rules:**
- 5-15 closely related keywords per ad group
- 2-3 Responsive Search Ads (RSAs) per ad group (Google requires at least 1, more provides variation)
- 1 landing page per ad group (do not send different intent groups to the same generic page)
- Pinned headlines: Pin headline 1 to the most important message (firm name or primary USP) to ensure it always shows

**Do not use Single Keyword Ad Groups (SKAGs) anymore.** Google's close variant matching and RSA system means SKAGs provide the illusion of control without actual control. Group 5-15 related keywords and write RSA ads that cover the range.

---

## Technical Settings — Checklist for Every New Campaign

**Settings to change from Google defaults on every new campaign:**

| Setting | Google Default | PI Best Practice |
|---------|---------------|-----------------|
| Search Network | Enabled | Enabled (Search only) |
| Display Network | Enabled | DISABLED — always turn off |
| Search Partners | Enabled | DISABLED — turn off initially, test later |
| Location targeting | "Presence or interest" | "Presence" only |
| Language | All languages | English only (add Spanish separately if running Spanish campaigns) |
| Ad rotation | Optimize | Optimize (fine) |
| Broad match default | Often set by Google | Change all to Phrase or Exact |
| Auto-applied recommendations | On | OFF — Google's auto-apply changes bidding without warning |
| Audience targeting | Observation | Set to Observation (not targeting) to collect data without limiting reach |

**Why "Presence" not "Presence or Interest" matters in PI:**
"Presence or Interest" shows ads to people who have recently shown interest in your target location (searched for it, visited pages about it) but may be physically located elsewhere. In PI, the person must physically be in the jurisdiction where the accident occurred AND where the firm practices. A person in California searching for "car accident lawyer Houston" because they're planning to visit Texas is not a valid lead. "Presence" targeting only shows ads to people physically located in the target area.

---

## Volume Thresholds for Smart Bidding

Smart Bidding (tCPA, Maximize Conversions) needs data to work. In PI, with high CPCs and lower conversion volumes than ecommerce, data accumulates slowly.

**Required minimums before switching to tCPA:**
- 30 conversions in the last 30 days per campaign
- Consistent conversion tracking (no gaps or double-counting)
- Conversion events match what you actually care about (calls + forms, NOT just clicks)

If a campaign generates fewer than 30 conversions/month, keep Manual CPC. Setting tCPA without data causes Google to under-deliver or over-spend chasing a target it does not have enough data to optimize toward.

**Fragmentation warning:** Over-separated account structures prevent Smart Bidding from having enough volume in any single campaign. If you have 8 campaigns each getting 4 conversions/month, none of them can use tCPA effectively. Consolidate where possible to give individual campaigns enough conversion signal.

---

## Naming Convention

```
Campaign: [Intent Tier] | [Accident Type] | [City/State] | [Start Date]
Ad Group: [Keyword Theme]
```

**Examples:**
- Campaign: `High Intent | MVA General | Houston TX | 2025-01`
- Campaign: `Problem Aware | MVA | Houston TX | 2025-01`
- Campaign: `Brand | [Firm Name] | TX | 2025-01`
- Ad Group: `Rear End Collision`
- Ad Group: `Car Accident Lawyer General`

---

## Related Files

- **intent-first-strategy.md** — Tier system and budget allocation logic
- **keyword-strategy.md** — Keyword lists per ad group and negative keyword library
- **bidding-strategy.md** — Bid strategy selection by conversion volume
- **call-tracking-and-intake.md** — Conversion tracking setup
