# PI Meta Ads Operating System — MVA Case Acquisition

This is the single decision framework for running Meta ad accounts for Personal Injury law firms focused on MVA cases. Every decision — when to swap an ad, when to scale, when to graduate — flows from this system.

**This file drives all operational decisions. Other knowledge-base files provide deeper context on specific topics. When in doubt, follow this OS.**

---

## Core Principle

Meta's algorithm optimizes for what you tell it to optimize for. If you optimize for raw form fills, it will fill your inbox with people who rear-ended someone two years ago in another state and want to know if they still have a case. If you optimize for qualified cases, it will find more qualified cases.

Your job is to add the intake layer Meta cannot see. Make every decision based on **Qualified Case Inquiries (QCIs)** and **Retained Cases** — not raw leads.

---

## 1. Set the Target

Every formula in this OS depends on one number: **TCPR (Target Cost Per Retained Case).**

Without TCPR, you cannot evaluate any ad, set a budget, or make scaling decisions. Establishing TCPR is always Step 1.

### Scenario A: Firm knows its target marketing cost per case (preferred)

```
TCPR = What the firm is willing to spend per signed retainer
```

Example: Firm is willing to spend $800 to acquire one retained MVA case. TCPR = $800.

This is the strongest starting point because it connects ad spend directly to the firm's economics. Every formula in this OS will use $800 as its threshold.

### Scenario B: Firm has historical data but no explicit target

```
TCPR = 30-day trailing Cost Per Retained Case x 0.85
```

Logic: The trailing average includes waste. A 15% reduction is achievable through eliminating underperforming ads and improving creative — without structural changes. It's a realistic first target.

Example: Trailing cost per retained case = $950. TCPR = $807. Set all thresholds to $807.

### Scenario C: New account, no historical data

Use intake rate benchmarks to back into TCPR:

```
TCPR = TCPQCI / Retention Rate
TCPQCI = TCPL (Target Cost Per Lead) / Qualification Rate

Where:
- Typical MVA qualification rate on Meta: 15-30%
- Typical retention rate (QCI to signed retainer): 50-75%
```

Example with a $60 target CPL, 20% qualification rate, 65% retention rate:
```
TCPQCI = $60 / 0.20 = $300
TCPR = $300 / 0.65 = $461
```

This gives you a working TCPR. Replace it with real data after 30 days of running.

---

## 2. Campaign Structure

**2 Campaigns. Both CBO.**

| Campaign | Budget | Purpose |
|----------|--------|---------|
| Scaling Campaign (CBO) | ~80% of total budget | Proven ads only. CBO distributes freely among winners. |
| Testing Campaign (CBO) | ~20% of total budget | New concepts and iterations. Constant feed of test creative. |

### Why Two Campaigns

CBO in a single campaign will always push budget to the proven ad. New test ads never get a fair chance. Two campaigns solve this by giving testing its own hard budget — the test pool never competes with the scaling pool for money.

### Scaling Campaign

- Contains only ads that have passed all graduation criteria (see Section 3)
- CBO distributes budget freely among proven ads
- This is where the majority of QCIs and retained cases come from

### Testing Campaign

- Contains new creative concepts and iterations being evaluated
- Fixed daily budget ensures every test gets spend regardless of scaling performance
- When an ad is evaluated (pass or fail), rotate it out and add the next concept

### Budget Split

```
Scaling Campaign = Total monthly budget x 0.80
Testing Campaign = Total monthly budget x 0.20
```

| Monthly Budget | Scaling (80%) | Testing (20%) |
|---------------|--------------|---------------|
| $5,000 | $4,000 | $1,000 |
| $10,000 | $8,000 | $2,000 |
| $20,000 | $16,000 | $4,000 |
| $50,000 | $40,000 | $10,000 |

### Ad Count Guidelines

Sweet spot: 4-8 active ads total across both campaigns. At lower budgets ($3K-$8K/month), 4-5 ads is ideal — each ad gets enough daily spend to be properly evaluated.

**Ad count ceiling formula:**
```
Ceiling = (Daily budget x 14) / (2 x TCPR)
```

| Daily Budget | TCPR | Ceiling | Sweet Spot |
|---|---|---|---|
| $100 | $600 | 1 | 1-2 |
| $200 | $600 | 2 | 2-3 |
| $300 | $600 | 3 | 2-4 |
| $500 | $600 | 5 | 3-5 |
| $1,000 | $600 | 11 | 5-8 |
| $2,000 | $600 | 23 | 8-14 |
| $300 | $400 | 5 | 3-5 |
| $300 | $800 | 2 | 1-3 |

When at the ceiling, do not launch new ads until an existing ad is paused. Queue the test and wait.

---

## 3. The Decision Tree

Two stages. Stage 1 is a delivery check. Stage 2 is a lead quality check.

### Stage 1: Delivery Check

Before evaluating whether an ad converts, check whether Meta is spending on it at all. CBO signals its preference within 48-72 hours and stabilizes by Day 7.

**Only valid when account is at or below the ad count ceiling.** If you have too many ads running, low spend means crowded out — not rejected. Fix the ad count first.

**Day 7 Delivery Kill:**
```
Min spend after 7 days = (Daily campaign budget / active ads in campaign) x 7 x 0.5
```

If an ad spent less than this threshold, Meta has deprioritized it. KILL.

If an ad has $0 spend after 7+ days, Meta chose not to deliver it at all. KILL immediately.

**Ongoing Delivery Kill (any ad that has spent >= TCPR):**

Both conditions must be true:
- Ad has spent >= TCPR lifetime (it got a real trial)
- Last 7-day average spend < $10/day (CBO is now pulling budget away)

If an ad hasn't reached TCPR in lifetime spend, you cannot call it a delivery kill — it may just be crowded out.

**What to do with delivery kills in PI:** The creative didn't stop the scroll. The hook and/or visual didn't resonate. Replace with a different hook, different visual treatment, or different format. Do not iterate on copy or CTA — the audience never got that far.

---

### Stage 2: Lead Quality Evaluation

**Run every Monday for every active ad that passed Stage 1.** Pull rolling 14-day data: spend, raw leads, QCIs (from intake CRM), retained cases where available, cost per QCI, qualification rate.

#### Step 1: Enough data?

- **Spend < 3x TCPR:** WAIT. Not enough data. Check next Monday.
- **Spend >= 3x TCPR:** Proceed to Step 2.

Logic: If TCPR = $600, you need $1,800 in spend before judging an ad. This gives the ad enough impressions to produce enough leads to evaluate case quality — not just click-through rates.

#### Step 2: Any leads at all?

- **Zero raw leads:** SWAP. Creative isn't generating any response. Replace with a completely different concept.
- **Has raw leads:** Proceed to Step 3.

#### Step 3: Qualification check

This is the layer Meta cannot see. Raw leads include people with no injury, accidents outside your state, cases past the SOL, people who already have attorneys, and people whose accidents were their own fault.

- **Zero QCIs despite raw leads:** SWAP. Creative is attracting the wrong people. Change the angle to filter better — be more explicit about who the ad is for (injury victims, not at-fault drivers, accidents in [state]).
- **Qualification rate < 20%:** SWAP. 4 out of 5 leads are junk. The creative or targeting is pulling from the wrong audience. Add qualifying language — mention injuries, mention state, mention the no-upfront-cost element (disqualifies tire-kickers looking for free info).
- **Qualification rate 20-35%:** MONITOR. Borderline. One more week of data.
- **Qualification rate > 35%:** Proceed to Step 4.

**Why 20%/35%:** At 15% qualification with a $50 raw CPL, your true cost per QCI is $333. At 40%, it's $125. One ad can be 2.6x more expensive than another while showing identical raw CPL in Ads Manager.

#### Step 4: Cost check

- **Cost per QCI <= TCPQCI:** POTENTIAL WINNER. Proceed to Step 5.
- **Cost per QCI 1x-1.5x TCPQCI:** MONITOR. Normal variance over 1-2 weeks.
- **Cost per QCI > 1.5x TCPQCI:** SWAP. Same angle, different hook/format/visual.

Where TCPQCI = TCPR x Retention Rate (typically 0.50-0.75)

Example: TCPR = $600, Retention Rate = 65%. TCPQCI = $390.

#### Step 5: Graduation

ALL of the following must be true to graduate an ad from Testing to Scaling Campaign:
- QCIs >= 3 (minimum sample for reliable qualification rate)
- Qualification rate >= 35%
- Cost per QCI at or below TCPQCI
- Ad has been running >= 14 days
- At least 1 QCI in last 7 days (still active, not a fluke early on)

#### Step 6: Fatigue Check (Scaling Campaign ads only)

- **Frequency < 3.0 AND cost stable:** HEALTHY. Keep running.
- **Frequency 3.0-3.5 OR cost up 20%+:** WARNING. Produce 2 fresh iterations now. Have them ready in 14 days.
- **Frequency > 3.5 OR cost up 40%+ OR > 1.5x TCPQCI for 2 weeks:** CRITICAL. Swap immediately with an iteration.

Frequency thresholds for PI are slightly more forgiving than B2B — PI audiences are wider consumer pools. But frequency still kills performance above 3.5-4.0.

---

## 4. Swap Rules — Never Pause Without Replacing

Every SWAP requires a replacement ready within 7 days maximum. Pausing without replacing means you're shrinking your lead volume.

| Swap Reason | What to Change | Timeline |
|-------------|----------------|----------|
| Delivery kill (Stage 1) | Different hook, visual, or format | Immediate |
| Zero leads (Step 2) | Completely different concept and angle | 48 hours |
| Zero QCIs (Step 3) | Same format, add qualifying language (mention injuries, state, no upfront cost) | 48 hours |
| Low qualification < 20% (Step 3) | Add explicit ICP language — "injured in an accident in [state]," "not at fault" | 48 hours |
| Cost too high > 1.5x (Step 4) | Same angle, different hook/format/visual | 48 hours |
| Fatigue critical (Step 6) | New hook, different format, different client story, different visual | Immediate |

---

## 5. Creative Production Formula

```
Tests per month = Testing Campaign monthly budget / (3 x TCPR)
Tests per week = Tests per month / 4
```

| Monthly Budget | Testing Budget (20%) | TCPR | Tests/Month |
|---------------|---------------------|------|-------------|
| $5,000 | $1,000 | $600 | ~0.5 (1 every 2 months) |
| $10,000 | $2,000 | $600 | ~1 |
| $20,000 | $4,000 | $600 | ~2 |
| $50,000 | $10,000 | $600 | ~5 |
| $10,000 | $2,000 | $400 | ~1.5 |

**Production split (50/30/20):**
- 50%: Iterations on top-performing ads (same concept, different hook/client story/visual)
- 30%: Iterations on other performers (same angle, different execution)
- 20%: Completely new concepts (different angle, tone, message, format)

**Priority creative types for PI MVA (in order of testing priority):**
1. Client video testimonials (highest trust, hardest to fake)
2. Attorney direct-to-camera (authority + personality)
3. Before/after framing (insurance lowball offer vs. final settlement)
4. Educational hooks ("3 things you should never do after a car accident")
5. Fear/consequence framing ("insurance companies have attorneys — shouldn't you?")
6. Static image with strong headline (fastest to test, validate concept before producing video)

Test static images first for new concepts. Video is expensive to produce. Validate the angle works in static before investing in video production.

---

## 6. Scaling Protocol

### When to scale (ALL must be true)

- Proven ads in Scaling Campaign >= 2
- Account frequency < 3.0
- Cost per QCI at or below TCPQCI for 2+ consecutive weeks
- Testing Campaign has at least 2 concepts ready to launch as replacements

### How to scale

- Increase Scaling Campaign budget 20% every 5 days
- Never increase more than 30% at once
- Maintain the 80/20 split — increase Testing Campaign proportionally
- If cost per QCI rises above 1.5x TCPQCI after scaling: reduce 20-30% immediately
- After rollback: wait 2 weeks of stability before trying again at 10% increments

---

## 7. Weekly Cadence

| Day | Actions |
|-----|---------|
| Monday | Pull 14-day data. Run Stage 2 Decision Tree for Testing Campaign ads that passed Stage 1. Run fatigue check (Step 6) for Scaling Campaign ads. Execute SWAPs and GRADUATEs. Flag WARNINGs. Update creative pipeline. |
| Wednesday | Launch new tests in Testing Campaign. Run Stage 1 Delivery Check on ads live 7+ days — kill underdelivering ads and free the slot. |
| Friday | Check scaling criteria. Apply 20% budget increase to Scaling Campaign if all criteria met. Maintain 80/20 split with Testing Campaign. |
| Monthly | Full audit: creative library, pipeline health, TCPR review, frequency trends, intake-to-retained rate review. |

---

## Quick Reference — All Formulas

| Formula | Calculation |
|---------|-------------|
| TCPR | What the firm pays per signed retainer (foundation of everything) |
| TCPQCI | TCPR x Retention Rate |
| Raw TCPL target | TCPQCI x Qualification Rate |
| Ad count ceiling | (Daily budget x 14) / (2 x TCPR) |
| Delivery check (Day 7) | (Daily campaign budget / active ads) x 7 x 0.5 |
| Ongoing delivery kill | Spent >= TCPR lifetime AND 7-day avg < $10/day |
| Min data before judging | 3 x TCPR in spend |
| Swap cost threshold | 1.5 x TCPQCI |
| Tests per month | Testing budget / (3 x TCPR) |
| Budget split | 80% Scaling / 20% Testing |
| Scale increment | 20% every 5 days, max 30% at once |
| Rollback trigger | Cost per QCI > 1.5x TCPQCI after scaling |

---

## Related Files

- **campaign-structure.md** — Campaign types, phases, naming, initial setup
- **creative-strategy.md** — MVA creative concepts, copy angles, format guide
- **audience-strategy.md** — Targeting data hierarchy, retargeting setup, lookalike strategy
- **lead-qualification.md** — Intake criteria, QCI definition, form setup, CRM tracking
