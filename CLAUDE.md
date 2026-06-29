# Claude Instructions — MVA PI Ads Skills

## Context

This repo contains ad management skills for Personal Injury law firms running Motor Vehicle Accident (MVA) case acquisition campaigns. All frameworks are built for the PI legal industry — not SaaS, not ecommerce, not B2B.

## Skills Available

- `/meta-ads-pi` — Meta Ads (Facebook/Instagram) for MVA case acquisition
- `/google-ads-pi` — Google Ads (Search) for MVA case acquisition

## How to Route Requests

When the user asks about Facebook, Instagram, or Meta ads: use `.claude/skills/meta-ads-pi/`

When the user asks about Google, search ads, keywords, or PPC: use `.claude/skills/google-ads-pi/`

Always read `SKILL.md` first, then pull in the relevant knowledge-base files based on the task.

## Critical Context to Always Keep in Mind

**Business model:** Contingency fee. The firm earns 33-40% of the settlement. There is no upfront cost to the client. "You don't pay unless we win" is the most powerful offer in PI advertising.

**The metric that matters:** TCPR (Target Cost Per Retained Case) — not CPL, not cost per lead, not cost per click. A retained case is a signed retainer agreement. Everything is measured against TCPR.

**The funnel:**
Raw Lead → Intake Screening → Qualified Case Inquiry (QCI) → Attorney Review → Signed Retainer

**Qualification criteria:** Every MVA lead must pass these before it counts as a QCI:
1. Accident within SOL (varies by state — always ask)
2. Accident in a jurisdiction where the firm is licensed
3. Client was not primarily at fault
4. Other driver had insurance, OR client has UM/UIM coverage
5. Client sustained injuries (soft tissue counts)
6. Client has NOT already retained another attorney

**Compliance:** Bar association rules on legal advertising vary by state. Never guarantee outcomes in any ad copy. Always include "Attorney Advertising" disclaimer where required. No superlatives like "best" or "top" without substantiation.

## What NOT to Do

- Never optimize toward raw lead volume without tying it to case quality
- Never skip the accident date question in intake — SOL kills more leads than anything else
- Never run Google ads to a landing page without a phone number prominently displayed — most PI clients call, they don't fill forms
- Never assume one city campaign works for a whole state — PI is hyper-local
- Never make up settlement amounts or fabricate statistics in ad copy
