# Call Tracking and Intake — Google Ads for MVA PI Law Firms

In PI, calls are the primary conversion event. Most accident victims pick up the phone — they do not fill out a form and wait for a callback. If you cannot track calls, you cannot measure Google Ads performance. If intake does not answer fast, you lose cases regardless of ad quality.

This file covers call tracking setup, intake integration, and how to connect Google Ads data to actual retained cases.

---

## Why Call Tracking Is Non-Negotiable for PI

Form-only tracking in PI gives you an incomplete and misleading picture. Consider: if 70% of your case inquiries come from phone calls and you only track form fills, you are attributing zero value to 70% of your ad-driven revenue. Your CPA calculations are off by a factor of 3x. Your bidding strategy is learning from the wrong signal.

**Call tracking solves:**
- Attribution: Which campaign, ad group, keyword, and ad drove the call?
- Conversion counting: How many calls came from ads? How long did they last?
- Quality filtering: Was the call long enough to be a real inquiry (vs. wrong number, hang-up)?
- Intake optimization: When do calls come in? Are calls being answered?

---

## Call Tracking Setup Options

### Option 1: Google Ads Native Call Tracking (Recommended Starting Point)

**Two types:**
1. **Call Extension / Call Asset tracking** — Tracks clicks on the phone number in the ad itself (mobile). Free, built into Google Ads.
2. **Website Call Tracking** — Google dynamically swaps the phone number on your landing page with a Google forwarding number when someone arrives from a Google Ad. Tracks calls made to the number on your site.

**How to set up Website Call Tracking:**
1. In Google Ads: Tools > Conversions > New Conversion Action > Phone Calls > Calls to a phone number on your website
2. Copy the Google Tag snippet and add to your website (or via Google Tag Manager)
3. Set minimum call duration to count as a conversion: recommend 60 seconds minimum for PI (weeds out wrong numbers and very short calls)
4. Set conversion window: 30 days (PI clients often call days after first clicking)

**Limitations:** Google's call tracking does not record calls. For quality review, you need a third-party tool.

---

### Option 2: Third-Party Call Tracking Platform (Recommended for Any Firm Running $5K+/Month)

Platforms like CallRail, WhatConverts, or CallTrackingMetrics give you:
- Dynamic number insertion on website (visitor from Google sees one number; visitor from Meta sees another; organic visitor sees another)
- Call recording (review calls for intake quality, QCI identification)
- Call tagging (mark calls as QCI or retained case directly in the platform)
- Multi-channel attribution (see Google vs. Meta vs. organic vs. referral call volumes)
- Keyword-level call attribution

**Recommended setup with CallRail:**
1. Create a number pool for Google Ads traffic (separate number pool from Meta, organic, etc.)
2. Configure keyword tracking (CallRail reads UTM parameters from Google Ads auto-tagging)
3. Set minimum call duration for conversion: 60 seconds
4. Connect CallRail to Google Ads as an offline conversion import (calls in CallRail appear as conversions in Google Ads)
5. Set up call recording (confirm state compliance — many states require disclosure that calls are recorded)

---

## Conversion Events to Track in Google Ads

**Primary conversions (import into Google Ads, count toward Smart Bidding):**
- Inbound phone calls >= 60 seconds from Google Ads landing page
- Form submissions on case evaluation / contact page
- Click-to-call from Google ad (call extension click, mobile only)

**Secondary conversions (track only, do not use for bidding optimization):**
- Chat session starts >= 2 minutes
- Live chat contact information submission
- Call < 60 seconds (track but do not count — valuable diagnostic data, not a conversion)

**Do not track as conversions:**
- Page views
- General website visits
- Bounce backs

**Conversion settings:**
- Count: One conversion per click (not every call = new conversion; one person calling back twice should be one conversion in PI context)
- Attribution model: Data-driven (if available) or Linear. Do not use Last Click in PI — the client may have clicked your ad twice before calling.
- Conversion window: 30 days for calls, 30 days for forms

---

## The Call-to-Intake Handoff

Google Ads can drive a perfect call. Intake can ruin it. The two most common reasons PI firms underperform on Google despite good ads:

1. **Calls go to voicemail during business hours** — Immediate loss. PI clients call 2-3 firms. The first one to pick up wins.
2. **Callbacks are slow** — After-hours form fills need a callback within the first 5 minutes of next business day opening. Callbacks 4+ hours later rarely convert.

**Minimum intake standards to support Google Ads performance:**

| Scenario | Standard |
|----------|----------|
| Call during business hours | Pick up within 3 rings OR route to overflow |
| Missed call during business hours | Call back within 5 minutes |
| Call after hours | Answering service captures name/number/brief details; firm calls back at opening |
| Form fill during business hours | Call back within 5-15 minutes |
| Form fill after hours | Text acknowledgment within 30 min; call back at opening |

**Call overflow options:**
- Legal answering service (INTAKE.com, Alert Communications, etc.) — screens calls, captures information, routes qualified leads to on-call
- On-call attorney or intake specialist for after hours
- IVR with option to leave callback number (acceptable for after hours, not during business hours)

---

## Connecting Intake to Google Ads Data (Closing the Loop)

This is where most PI Google Ads accounts stop short. They track calls and form fills but never connect those leads back to actual case outcomes. The result: optimization is based on raw lead volume instead of case quality.

**What you need to close the loop:**

**Step 1:** Every lead that comes in must be tagged with its source (Google Ads campaign, ad group, keyword) either automatically (via UTM parameters + CRM integration) or manually (intake asks: "How did you hear about us?").

**Step 2:** Intake CRM records QCI status for every lead (pass/fail, and which screen failed).

**Step 3:** When a retainer is signed, that case is marked "Retained" with the associated source.

**Step 4:** Import this data back into Google Ads as offline conversions.

**Offline Conversion Import (advanced but high-value):**
- Export retained case data from CRM monthly (or weekly if volume allows)
- Include: click ID (Google's GCLID — must be captured at form/call time), conversion action name, conversion date, conversion value (if known)
- Import via Google Ads > Tools > Conversions > Uploads
- Google now has signals from actual retained cases, not just raw leads

**Practical minimum if offline conversion import is not yet set up:**

At minimum, look at Google Ads campaign data alongside intake CRM data side by side once a month:
- Campaign A: 40 leads, $12,000 spend, 15 QCIs, 9 retained = $1,333 TCPR
- Campaign B: 40 leads, $8,000 spend, 8 QCIs, 4 retained = $2,000 TCPR

Without this comparison, you might think Campaign B (lower spend) is more efficient. With it, you know Campaign A generates retained cases at 33% lower cost and should get more budget.

---

## Call Quality Auditing

With call recording enabled, schedule a weekly 30-minute call review session:

**What to listen for:**
- How fast did intake answer? (Impacts conversion rate regardless of ad quality)
- Did intake ask all six QCI screens? (Missed screens = incorrectly classified QCIs or missed retainers)
- Did intake handle objections? ("I already talked to another firm" — did they probe or give up?)
- Did intake ask for the follow-up at the end? ("Let me schedule a time for the attorney to review your case")
- Were any calls that got marked as not-QCI actually viable? (May indicate intake screening being too strict)

**Patterns to flag:**
- Calls frequently going to voicemail during business hours: staffing problem
- Average call duration under 90 seconds: intake is screening out too fast (or calls are low quality)
- High call volume but low conversion to retained cases: ad is generating curiosity, not intent; or intake is underperforming

---

## Local Services Ads (LSA) — Running Parallel to Search

Google's Local Services Ads appear above standard Search Ads. For attorneys, they use Google's verification process and are pay-per-lead (you pay when someone contacts you through the platform, not per click).

**LSA setup requirements for attorneys:**
- Google Business Profile verified
- Background check through Google's process
- Malpractice insurance documentation
- State bar license verification

**Lead quality on LSA:**
- LSA leads tend to be high-intent (they saw a Google-verified attorney listing)
- Lead quality varies by market — review your LSA leads separately from Search leads
- Dispute irrelevant or invalid LSA leads through Google's dispute process (you can get credit)

**How to run both:**
- Search campaigns and LSA campaigns run independently
- A person may see your LSA listing AND your search ad — that is fine and can increase click-through
- Track LSA leads separately from Search leads in your intake CRM (they come via phone call or message through Google's platform)

---

## Related Files

- **intent-first-strategy.md** — Why calls are the primary conversion in PI Google Ads
- **account-structure.md** — Where call conversion tracking is set up per campaign
- **bidding-strategy.md** — How call tracking data feeds Smart Bidding
- **keyword-strategy.md** — Keywords that generate calls vs. form fills (and how to optimize for each)
