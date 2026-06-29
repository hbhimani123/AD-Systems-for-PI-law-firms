# MVA PI Ads Skills

Claude Code skills for running Meta Ads and Google Ads for Personal Injury law firms specializing in Motor Vehicle Accident (MVA) cases.

## What's Inside

Two fully built ad management skills, rewritten from the ground up for the PI legal industry:

- **Meta Ads (PI)** — Facebook and Instagram ads for MVA case acquisition. Covers audience targeting, creative strategy, lead qualification, campaign structure, and the full weekly operating rhythm.
- **Google Ads (PI)** — Search ads for capturing high-intent accident victims. Covers keyword strategy, account structure, bidding, call tracking, and intake-to-retainer optimization.

## Who This Is For

PI law firms running paid ads to acquire MVA cases — whether you're managing ads in-house or overseeing an agency.

## How to Use

These are Claude Code skills. Place this repo in your working directory and Claude will route tasks through the appropriate skill files.

### Meta Ads tasks
- Audit an existing Meta account
- Build a new campaign from scratch
- Review creative performance and make swap decisions
- Set up lead form qualification
- Plan the weekly creative testing cadence

### Google Ads tasks
- Build out keyword lists for MVA
- Audit search term reports for waste
- Set up call tracking and intake conversion events
- Make bidding decisions by volume tier
- Structure campaigns by intent tier

## Key Concepts (PI-Specific)

**TCPR** — Target Cost Per Retained Case. The foundation metric everything is built around. Replaces CPL as your north star.

**QCI** — Qualified Case Inquiry. A lead that passes intake screening (within SOL, jurisdiction match, injuries documented, no prior attorney, liability not clearly on client).

**Qualification Rate** — What percent of raw leads become QCIs. Most PI firms see 20-40% depending on traffic source.

**Retention Rate** — What percent of QCIs the attorney actually signs. Typically 50-80% depending on case screening rigor.

**SOL** — Statute of Limitations. Every state is different. This is the single biggest disqualifier in MVA intake — accident date is always the first question.

## File Structure

```
.claude/skills/
  meta-ads-pi/
    SKILL.md                         # Routing and methodology overview
    knowledge-base/
      pi-meta-operating-system.md    # Main decision framework
      creative-strategy.md           # MVA creative concepts and copy
      audience-strategy.md           # Targeting on Meta for accident victims
      lead-qualification.md          # Case intake criteria and lead scoring
      campaign-structure.md          # Campaign phases and setup
  google-ads-pi/
    SKILL.md                         # Routing and methodology overview
    knowledge-base/
      intent-first-strategy.md       # MVA intent ladder and tier priorities
      account-structure.md           # Campaign and ad group organization
      keyword-strategy.md            # MVA keywords, match types, negatives
      bidding-strategy.md            # Bidding by conversion volume for legal
      call-tracking-and-intake.md    # Call tracking setup and intake handoff
```
