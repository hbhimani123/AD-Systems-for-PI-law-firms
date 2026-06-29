# Campaign Structure — Meta Ads for PI MVA Law Firms

This file covers how to set up the campaign architecture from scratch, name conventions, the three phases of a PI Meta account, and the technical settings that matter.

---

## The Three Phases of a PI Meta Account

| Phase | Budget Range | Structure | Purpose | When to Move to Next Phase |
|-------|-------------|-----------|---------|---------------------------|
| 1: Audience Validation | < $3K/month | ABO, 1 Campaign | Find which audiences produce real QCIs | Winning audience found (3-6 weeks) |
| 2: Creative Scaling | $3K-$30K/month | CBO, 2 Campaigns | Scale through creative testing on validated audience | 3+ proven ads in Scaling Campaign and consistent QCIs |
| 3: Automated Scaling | $30K+/month | Advantage+ + CBO | Max scale with full automation | Ongoing |

Most PI firms on Meta live in Phase 2. The operating system in `pi-meta-operating-system.md` is built for Phase 2.

---

## Phase 1: Audience Validation

**Use when:** New account, no data, first time running Meta for PI.

**Goal:** Find which audience source produces the highest QCI rate. You are not yet trying to scale — you are gathering data.

**Structure:**
- 1 Campaign (ABO — Ad Set Budget Optimization)
- 3-5 Ad Sets, equal budgets, each testing a different audience source:
  - Ad Set 1: 1% Lookalike from past clients
  - Ad Set 2: 1% Lookalike from website visitors (all)
  - Ad Set 3: Interest targeting (personal injury, legal help, insurance claims)
  - Ad Set 4: Broad (location + demographics only)
  - Ad Set 5: Retargeting (website visitors 30 days) — if pixel has enough data
- 1-3 ads per ad set. Use the same creative across all ad sets so you are testing audience, not creative.

**Duration:** 2-4 weeks minimum. Pull leads into CRM, check QCI rates by ad set, kill underperformers, identify the winner.

**Transition trigger:** One audience source consistently produces QCI rate > 25% over 2+ weeks. Move that audience to Phase 2.

---

## Phase 2: Creative Scaling (Core Operating Phase)

**Structure:**

**Campaign 1: Scaling Campaign (CBO)**
- Budget: 80% of total monthly budget
- Audience: Winning audience from Phase 1
- Ad Sets: 1-2 (1 is fine; 2 only if you need reporting separation)
- Ads: Only graduated/proven ads — ones that passed the full Decision Tree
- Optimization event: Lead (from Instant Form) OR Call conversion if tracking is set up
- Attribution: 7-day click, 1-day view (standard for PI)

**Campaign 2: Testing Campaign (CBO)**
- Budget: 20% of total monthly budget
- Audience: Same as Scaling Campaign
- Ad Sets: 1
- Ads: New concepts and iterations being evaluated
- Optimization event: Same as Scaling Campaign
- Attribution: Same as Scaling Campaign

**Why same audience for both campaigns:** You want creative to be the variable, not audience. If you test different audiences in the Testing Campaign vs. Scaling Campaign, you cannot attribute performance differences to creative.

---

## Separate Retargeting Campaign (Run Always)

In addition to the two Phase 2 campaigns, run a retargeting campaign separately.

**Campaign 3: Retargeting Campaign (CBO)**
- Budget: $300-$1,000/month (fixed, not % of total — this is a small, always-on pool)
- Audience: Custom Audience — website visitors last 30 days, exclude past form submitters
- Ads: 2-3 retargeting-specific creatives (testimonials, urgency, proof)
- Optimization event: Lead or Call

**Why separate:** CBO will give all budget to retargeting if it is in the same campaign as cold prospecting. Retargeting converts better on CPL but has limited scale. Keep it contained so it does not cannibalize prospecting budget.

---

## Naming Conventions

Consistent naming makes reporting and optimization manageable. Use this format:

**Campaign:**
```
[Phase] | [Type] | [Date Started] | [State]
```
Examples:
- `P2 | Scaling | 2025-01 | TX`
- `P2 | Testing | 2025-01 | TX`
- `Retargeting | Website 30d | 2025-01 | TX`

**Ad Set:**
```
[Audience Type] | [Audience Detail]
```
Examples:
- `LAL 1% | Past Clients`
- `LAL 2% | Website Visitors`
- `Retargeting | All Site Visitors 30d`

**Ad:**
```
[Creative Type] | [Concept] | [Format] | [Version]
```
Examples:
- `Testimonial | Maria Settlement Story | Video | V1`
- `Attorney | 3 Mistakes After Accident | Video | V1`
- `Static | Insurance Lowball Hook | 1x1 | V2`
- `Carousel | What To Do After Accident | Feed | V1`

Good naming means you can read a performance report and immediately know what you're looking at without clicking into every ad.

---

## Technical Settings Checklist

When setting up any new campaign:

**Campaign Level:**
- Campaign objective: Leads (if using Instant Forms) OR Conversions (if optimizing to call/form on website)
- Advantage Campaign Budget: ON (CBO) for Phase 2 campaigns
- Spending limits: Set a daily or lifetime cap if client wants hard budget guardrails
- Special Ad Category: Select "Credit, Employment, Housing or Social Issues, Elections or Politics" — NO. For PI advertising, you MAY need to select "Social Issues" in some cases. Check Meta's current guidelines. Incorrect special ad category selection limits targeting options.

**Ad Set Level:**
- Conversion location: Instant Form (for Meta lead forms) OR Website (for landing page conversions)
- Performance goal: Maximize number of leads (or calls if tracking via Meta)
- Audience: Confirm geo, audience source, exclusions all set (see `audience-strategy.md`)
- Placements: Advantage+ Placements is acceptable IF you build dedicated creative for each format. If you only have Feed creative, exclude Stories/Reels.
- Schedule: Run all the time unless firm's intake cannot handle weekend leads (in which case, schedule weekdays only)

**Ad Level:**
- Ad format: Static, Video, Carousel, or Instant Experience
- Headline: Under 40 characters (longer gets truncated in most placements)
- Primary text: First 125 characters visible before "See More" — put the hook here
- Call to action button: "Get Quote" or "Learn More" for educational content; "Apply Now" for form submissions; "Call Now" for call-only ads
- Tracking: Confirm Meta Pixel is firing on the website (use Meta Pixel Helper browser extension to verify)
- URL parameters: Add UTM parameters to all website URLs so Google Analytics can identify Meta traffic

---

## Lead Form vs. Landing Page: When to Use Each

| Approach | Best When | Tradeoffs |
|----------|-----------|-----------|
| Meta Instant Form | Firm has good intake team, wants volume, lower budget | Higher form fill rate, lower intent — requires more intake screening |
| Landing Page Form | Firm wants warmer leads, firm has strong landing page | Lower form fill rate, higher intent — person left Meta, visited site, took action |
| Call-Only Ad | Firm prioritizes calls, has intake staffed for real-time | Only works during business hours; no off-hours capture |
| Combination | Best practice — run all three in parallel | Requires tracking across three paths; operational complexity |

For most PI firms starting on Meta: use Instant Forms first for volume, add a landing page variant after validating the audience.

---

## Phase 3: Advantage+ (When Volume Justifies It)

Do not move to Advantage+ Shopping Campaigns or full Advantage+ audiences until:
- The account is generating 50+ lead events per week consistently
- At least 3 proven ad concepts have been validated with real QCIs
- The firm's intake team can handle the volume increase without QCI rate dropping

Advantage+ Campaigns remove most manual targeting controls and let Meta optimize everything. This requires significant data volume to work. For most PI firms at $5-$20K/month, Phase 2 CBO structure is the right home. Advantage+ is for scaling at $30K+/month with a proven creative library.

---

## Related Files

- **pi-meta-operating-system.md** — Decision tree, weekly cadence, scaling rules
- **audience-strategy.md** — Audience types, lookalike setup, retargeting structure
- **creative-strategy.md** — What ads to run in each campaign
- **lead-qualification.md** — Lead form setup and intake connection
