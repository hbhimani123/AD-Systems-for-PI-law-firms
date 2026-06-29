# Lead Qualification — MVA Case Intake for PI Firms

This file defines what makes a Qualified Case Inquiry (QCI), how to screen leads from Meta, what questions to put in a lead form, and how to track qualification data back to specific ads so the Decision Tree in the Operating System can work.

---

## The QCI Definition

A Qualified Case Inquiry (QCI) is a raw lead that passes all six intake screens. An ad is only evaluated on QCIs — not raw lead volume or raw CPL.

**The Six Intake Screens:**

| Screen | Qualification Criterion | Why It Matters |
|--------|------------------------|----------------|
| 1. SOL Check | Accident occurred within the statute of limitations for the state | Cases outside SOL cannot be filed. This is the single biggest disqualifier. |
| 2. Jurisdiction | Accident occurred in a state/county where the firm is licensed to practice | Firm cannot legally represent clients in unlicensed jurisdictions. |
| 3. Fault | Prospective client was not primarily at fault (or state allows comparative negligence recovery) | No-recovery case for plaintiff's firm if client caused the accident. |
| 4. Insurance Coverage | At-fault driver had insurance, OR prospective client has UM/UIM coverage | Without collectible insurance, case may have no recovery value regardless of merit. |
| 5. Injury | Prospective client sustained injuries — even soft tissue (whiplash, back pain, etc.) counts | Property-damage-only cases typically have no personal injury claim. |
| 6. Unrepresented | Prospective client does not already have an attorney on this case | Firm cannot sign represented clients without a substitution of counsel. |

A lead that fails any of these six screens is NOT a QCI. Track which screen kills each lead — this tells you whether your ads are attracting the wrong audience or the audience is right but the situation doesn't qualify.

---

## Soft Intake Factors (Not Automatic Disqualifiers)

These don't disqualify a lead automatically but affect case value and attorney willingness to take:

- **Medical treatment:** Has the client sought medical treatment? Untreated injuries are harder to value. Not a disqualifier, but a flag — intake should note whether client is willing to seek treatment.
- **Police report:** Was a report filed? No police report makes liability harder to prove. Pursue, but note.
- **Time elapsed since accident:** Recent accidents (< 6 months) are stronger than older ones even within SOL. Evidence is fresher, injuries are more recent, and medical records are more complete.
- **Estimated case value:** Based on injuries described and liability clarity, is this a case worth the firm's time? Minimum case thresholds vary by firm.
- **Communication quality:** Can intake reach the prospective client by phone? A lead who submits a form but never answers calls is effectively worthless regardless of case quality.

---

## What to Put in a Meta Lead Form

Meta Instant Forms (native to Facebook) reduce friction and perform well for PI. The goal is to capture enough information to begin intake screening without losing the lead by asking too many questions.

**Recommended Lead Form Structure:**

**Required fields (always include):**
- First Name
- Last Name
- Phone Number (mobile preferred — enables text follow-up)
- Date of Accident (dropdown or text field — enables immediate SOL pre-screen)

**Recommended qualification questions (1-3 additional questions, not all):**
- "Were you injured in this accident?" (Yes / No / Still experiencing pain)
- "Is this accident in [State]?" (Yes / No / Other state — specify)
- "Do you currently have an attorney handling this case?" (Yes / No)

**Optional (use only if lead form is embedded in landing page, not as Instant Form):**
- Brief description of what happened (text field, 300 characters max)
- "Was the other driver at fault?" (Yes / No / Not sure)
- "Did the other driver have insurance?" (Yes / No / Don't know)

**Why not ask everything in the form:** Every additional field reduces submission rate. Ask the minimum needed to begin intake, then get the rest on the phone call. The phone call is where you truly qualify the case.

**Lead form privacy language:** Include a clear disclaimer that information submitted is confidential and does not create an attorney-client relationship until a retainer is signed. Required by most state bars.

---

## The Intake Call Script (Basic Flow)

After a Meta lead submits, the firm's intake team should call within 5 minutes. Response time is the single biggest predictor of whether a lead converts to a retained case. Studies show conversion rates drop 80% for leads contacted after 30 minutes.

**Intake call order of questions (prioritize disqualifiers first):**

1. "Can you confirm the date of the accident?" → SOL screen (Screen 1)
2. "And this happened in [State]?" → Jurisdiction screen (Screen 2)
3. "Were you injured — even if it's just soreness, back pain, or headaches?" → Injury screen (Screen 5)
4. "Do you currently have an attorney helping you with this claim?" → Representation screen (Screen 6)
5. "Was the other driver's insurance involved, or do you have your own uninsured motorist coverage?" → Insurance screen (Screen 4)
6. "Were you cited or do you believe you were at fault?" → Fault screen (Screen 3)

If all six screens pass: qualify fully, collect accident details, and route to attorney or schedule case evaluation.

If any screen fails: document the failure reason and record which ad / audience the lead came from in your CRM.

---

## Connecting Intake Data Back to Ads

This is the operational step most firms skip — and why they cannot optimize their Meta accounts beyond raw CPL.

**What you need in your CRM (or intake tracking system):**

For every lead, record:
- Source: "Meta Ads" or "Facebook Lead Form" (separate from Google, referral, etc.)
- Ad name or Ad ID (Meta passes this if you set up the lead form correctly — use Meta's "Ad Name" field in the form)
- Date of lead submission
- QCI status: Pass / Fail + which screen failed
- Attorney review outcome: Accepted / Declined + reason
- Retainer signed: Yes / No + date

**Minimum tracking to run the Decision Tree:**

You need to know, per ad:
- How many raw leads did this ad generate? (Available in Ads Manager)
- How many of those leads became QCIs? (Must come from intake CRM)
- How much did the firm spend on this ad? (Available in Ads Manager)

With these three numbers, you can calculate:
- Raw CPL (from Ads Manager)
- QCI rate (from CRM)
- Cost per QCI (spend / QCIs)

Without connecting CRM intake data back to specific ads, you are flying blind. Ads Manager CPL alone will mislead you — two ads can have the same CPL with wildly different QCI rates.

---

## Why Intake Speed Is Part of the Ads Strategy

The quality of your Meta leads depends not just on targeting and creative — it also depends on how fast your intake team responds.

A QCI that is not called back within 5-15 minutes will often move on. They submitted a form to 2-3 firms. The first one to call wins the case. Even the best-targeted Meta ad with the highest-quality lead form cannot overcome a 3-hour callback lag.

**Minimum intake response standards for PI Meta leads:**
- Target: Call within 5 minutes of form submission during business hours
- Acceptable: Call within 15 minutes during business hours
- After hours: Text acknowledgment within 30 minutes + call at opening
- Weekend leads: Priority first call Monday morning or same-day text acknowledgment

If intake response time is poor, fix it before scaling Meta ad spend. You are paying for leads that intake is not converting, which inflates your apparent TCPR and causes you to underinvest in Meta that could be working.

---

## Typical Qualification Rate Benchmarks by Traffic Source

| Source | Expected Raw QCI Rate | Notes |
|--------|----------------------|-------|
| Google Search (high-intent keywords) | 30-55% | Highest quality — people searching to hire a lawyer |
| Meta retargeting (site visitors) | 25-45% | Warm but not search-intent |
| Meta lookalike audiences | 15-30% | Cold but demographically similar to past clients |
| Meta interest/behavior targeting | 8-20% | Widest pool, least filtered |
| Meta broad targeting | 5-15% | Creative must do all the qualifying work |

If your Meta campaign is below 15% overall QCI rate, one of the following is wrong:
1. Creative is not filtering — the ad is not specifying who it's for
2. Audience targeting is too broad or wrong
3. Intake is not recording disqualifiers accurately (may be better than you think)
4. Geographic targeting error — leads from outside practice area

---

## Related Files

- **pi-meta-operating-system.md** — How QCI data feeds the Decision Tree and scaling decisions
- **creative-strategy.md** — How creative filters for QCIs at the impression level
- **audience-strategy.md** — How audience selection affects starting QCI rate
- **campaign-structure.md** — Lead form setup within campaign phases
