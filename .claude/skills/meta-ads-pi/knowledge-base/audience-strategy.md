# Audience Strategy — Meta Ads for PI MVA Law Firms

Meta does not have a "recently in a car accident" targeting option. There is no checkbox for "fault status: not at fault" or "injury: yes." The platform was not built for PI case acquisition.

This means your audience strategy must work around Meta's limitations using the targeting tools that do exist, layered with creative that filters the audience Meta cannot filter for you.

---

## The Three-Tier Data Hierarchy

### Tier 1: First-Party CRM Data (Highest Quality)

Your best source of audience data is your own past retained clients. Export them from your CRM (including name, phone, and email) and upload as a Custom Audience in Meta.

**What to build from this:**
- 1% Lookalike Audience from retained clients (people who demographically resemble your best clients)
- 2-3% Lookalike Audience once you validate the 1% performs

**Practical note:** Most PI firms have hundreds, not thousands, of past clients. Meta needs at least 100 matched profiles to build a lookalike, but accuracy improves significantly above 500-1,000. If you have fewer than 100 past clients in the export, supplement with qualified leads (QCIs) rather than just retained cases.

**Match rate expectations:** Personal emails and phone numbers match at 40-60% on Meta. Business emails are nearly useless — not relevant for PI anyway since you're targeting individuals, not companies.

**Enrichment:** If your match rate is below 25%, consider running your client list through an enrichment tool to add additional email addresses or phone numbers.

---

### Tier 2: Website Retargeting (Warm Intent Signal)

Anyone who visited your website — from Google search, from organic social, from direct — has demonstrated real intent. This is your highest-conversion Meta audience.

**Setup:** Install the Meta Pixel on your website. Create Custom Audiences for:

| Audience | Lookback Window | Use |
|----------|----------------|-----|
| All website visitors | 30 days | General retargeting |
| Landing page visitors | 30 days | High-intent retargeting |
| Contact/case evaluation page visitors | 30 days | Highest-intent retargeting |
| Visitors who did NOT convert (no call, no form fill) | 14-30 days | Conversion push (urgency creative) |

**Budget allocation:** Retargeting on Meta is almost always your highest-ROAS spend in PI. These people already searched for car accident lawyers on Google — they know they need help, they just didn't call yet. Run retargeting as a separate ad set or campaign and give it budget priority.

**Creative for retargeting:** Use urgency and proof. "Still thinking about your accident claim? Here's what most people don't know about their rights in [State]." Or testimonial ads — social proof for someone already considering you.

---

### Tier 3: Cold Audience Targeting

For reaching people who have not been to your site and are not in your CRM. This is the hardest targeting challenge in PI because Meta has no direct "accident victim" signal.

**Options, in order of quality:**

**A. Lookalike Audiences (Best Option)**
Built from Tier 1 (past clients) or Tier 2 (website visitors). Meta finds people who behaviorally resemble your best leads. This is more powerful than any interest-based targeting.

Use: 1% Lookalike from past clients OR 2% Lookalike from website visitors who converted (called or filled form).

**B. Life Event Targeting**
Meta allows targeting by recent life events including "recently moved" and similar signals. These do not directly map to car accidents but can serve as rough demographic filters for people going through change.

Use sparingly. Combine with strong geographic targeting and creative that qualifies the audience.

**C. Interest-Based Targeting**
Relevant interest categories for PI:
- Personal injury law / legal assistance
- Insurance claims
- Consumer rights / legal rights awareness
- Health insurance / medical billing (people dealing with medical expenses)
- Specific vehicle brands (if you find a correlation in your past client data)

**Reality check:** Interest targeting for PI is imprecise. Most people interested in "personal injury law" are not currently accident victims — they may be law students, other attorneys, or people who clicked one article months ago. Use interest targeting as a starting pool, not a primary strategy.

**D. Geographic Concentration (Required Layer on All Audiences)**

PI is licensed practice. Targeting outside your practice area is waste.

- Set geographic targeting to the specific states and metro areas where the firm is licensed
- Use "People who live in this location" (NOT "People who live in or have recently been in this location") for most campaigns
- Exception: For high-traffic corridor campaigns (highways, tourist areas), "recently in location" can be appropriate if the firm handles out-of-state clients
- Exclude zip codes or areas where the firm consistently sees low-quality leads or no coverage

**E. Broad Targeting (Last Resort)**

Running ads to a broad audience (age range, gender, location only) with creative doing the qualification work. This is viable only when:
- Lookalike audience size is too small for Meta to learn effectively (under 100K in target area)
- You have at least 3-5 proven creative concepts that filter clearly for accident victims
- Budget is at least $5,000/month (broad audiences need more spend for Meta to find signal)

---

## Audience Validation Before Scaling

Before moving a cold audience to the Scaling Campaign with full budget, validate that it produces real QCIs.

**Validation process:**
1. Run ABO (Ad Set Budget Optimization) test — equal budget per audience source for 2-4 weeks
2. Pull leads from each audience into intake CRM
3. Compare qualification rates (QCI rate) by source
4. Kill any audience source with < 15% QCI rate
5. Scale audience sources with > 30% QCI rate

**Do not scale audience sources based on raw lead volume or raw CPL.** An audience that generates $30 leads with 8% QCI rate is worse than an audience generating $80 leads with 35% QCI rate. Work the numbers all the way through to cost per QCI and cost per retained case.

---

## Audience Architecture in the Account

**Recommended structure:**

| Campaign | Audience Used |
|----------|---------------|
| Scaling Campaign | Best-performing lookalike (validated) |
| Testing Campaign | Same lookalike as Scaling Campaign |
| Retargeting Campaign (separate) | Website visitors (30 days), non-converters |

Keep retargeting in a separate campaign with its own budget. Retargeting and cold prospecting compete in the same campaign — CBO will always favor retargeting because it converts better, starving your prospecting ads.

**Audiences to EXCLUDE from cold prospecting:**
- Past clients (Custom Audience from CRM)
- Current website visitors (handle separately in retargeting)
- People who already submitted a lead form in the last 90 days

---

## Geographic Targeting — Non-Negotiable Details

PI firms lose real money from geographic targeting errors. Checklist for every new campaign:

- State(s) confirmed based on firm bar licensure
- County or metro area confirmed if firm focuses on specific markets
- "Location" setting is set to "People who live in this location" (not "presence or interest")
- Exclusions added for areas the firm does not serve (bordering states, parts of state without coverage)
- If running Spanish-language ads, confirm geographic overlap with Spanish-speaking population in practice area

---

## Common Audience Mistakes in PI Meta Ads

**Mistake 1: Targeting nationally because "the firm takes cases everywhere."**
Even if the firm is licensed in 10 states, a single national campaign will underperform compared to state-by-state campaigns. Each state has different competitive landscapes, CPMs, and case values. Start with the highest-value state, prove it, then expand.

**Mistake 2: Running broad without enough creative to filter.**
Broad targeting only works when your creative acts as the targeting filter. If your ad says "Call us if you've been injured" without specifying state, fault status, or injury type — every person who has ever known someone who was in a car accident will click. Your QCI rate will be 5%.

**Mistake 3: Putting retargeting and prospecting in the same campaign.**
CBO will give retargeting all the money. You will think your ads are working great (low CPL, good CTR) but you will run out of warm website visitors and performance will collapse. Separate the two.

**Mistake 4: Not excluding past clients.**
You are spending money to reach people who already hired you. Upload your client list as an exclusion on all prospecting and retargeting campaigns.

---

## Related Files

- **creative-strategy.md** — How creative filters for case-viable audiences on Meta
- **lead-qualification.md** — QCI criteria and intake screening
- **pi-meta-operating-system.md** — How audience validation connects to the Decision Tree
- **campaign-structure.md** — Campaign setup and ad set architecture
