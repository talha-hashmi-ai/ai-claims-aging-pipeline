# AI-Powered Claims Aging & Follow-Up Pipeline

An n8n automation that monitors outstanding medical insurance claims, flags the ones going stale, uses AI to diagnose why each is stuck and what to do about it, and delivers a daily digest — so billing teams stop losing revenue to claims nobody's watching.

## The Problem

Medical billing companies and practices routinely lose money not because claims are wrong, but because nobody follows up in time. A denied or pending claim that sits untouched for 60–90+ days becomes much harder (or impossible) to recover — payer appeal windows close, timely filing deadlines pass, and staff are too busy working new claims to audit old ones.

This pipeline solves that by automatically surfacing at-risk claims, explaining what's wrong in plain English, and suggesting the correct next action — every day, without anyone having to remember to check.

## What It Does

1. **Pulls claims data** from a tracked source (Google Sheets in this version — see "Data Source" below)
2. **Calculates aging** — days since last action on each claim, bucketed into tiers:
   - `OK` (0–29 days)
   - `Watch` (30–59 days)
   - `Priority` (60–89 days)
   - `Critical` (90+ days)
3. **Filters** to only the claims that need attention (Watch tier and above)
4. **Uses GPT-4o-mini** to generate, per claim:
   - A one-sentence plain-English summary of the claim's status
   - A specific suggested next action, matched to the actual denial/status reason (not a generic default)
5. **Writes results** back to a live tracking sheet, so the full picture is always visible
6. **Builds and sends a daily digest email** — total dollars at risk, a breakdown by tier, and the top 5 highest-value claims needing action

## Why the AI Layer Matters

The aging/bucketing logic alone is just a spreadsheet formula. What makes this useful is the reasoning layer: the AI doesn't just flag *that* a claim is old — it reads the denial or status note and recommends the *correct* fix. A missing-modifier denial gets a resubmission action; a timely-filing denial gets an appeal-letter action; a coverage exclusion gets a benefits review — not a one-size-fits-all response.

This required deliberately constraining the model with an explicit reasoning guide mapping denial-reason language to the correct action category, since a generic prompt tended to default to "appeal letter" regardless of the actual reason.

## Architecture

\`\`\`
Get Claims Data (Google Sheets)
        ↓
Calculate Aging (Code — computes days since last action, assigns aging tier)
        ↓
Filter Needs Attention (drops healthy/OK claims)
        ↓
Generate Summary & Action (GPT-4o-mini)
        ↓
Merge Claim + AI Output (recombines original claim data with AI response)
        ↓
Parse AI Response (Code — extracts structured summary + action from AI output)
        ↓
Update Needs Attention Sheet (Google Sheets — live tracking tab)
        ↓
Build Digest Summary (Code — aggregates totals, top claims)
        ↓
Send Digest Email (Gmail)
\`\`\`

## Tech Stack

- **n8n** (self-hosted, Docker) — workflow orchestration
- **Google Sheets** — claims data source and results tracking
- **OpenAI GPT-4o-mini** — denial reasoning and action recommendation
- **Gmail** — automated digest delivery
- **JavaScript (Code nodes)** — aging calculation, response parsing, digest aggregation

## Sample Output

Given a test set of 8 flagged claims, the pipeline correctly identified:

- **Total at risk:** $9,180
- **Critical: 4 | Priority: 2 | Watch: 2**

Example of the AI reasoning correctly differentiating between denial types:

| Claim | Denial Reason | AI-Suggested Action |
|---|---|---|
| CLM-1002 | Missing modifier | Correct the code/modifier and resubmit |
| CLM-1004 | Auth required | Obtain retroactive authorization, then resubmit |
| CLM-1006 | Timely filing | File an appeal citing a timely filing exception |
| CLM-1009 | Not covered | Review plan coverage terms; file a coverage appeal or write off, and confirm with the patient's benefits |

Each claim gets a distinct, reason-appropriate recommendation rather than a generic response.

![Pipeline Canvas](AI-powered-claims-aging-pipeline.png)

![Digest Email](digest-email-screenshot.png)

## Data Source (Current Version)

This version reads from a manually maintained Google Sheet, structured to match typical practice management system exports:

\`\`\`
claim_id, patient_id, payer_name, date_of_service, claim_amount, claim_status, last_action_date, last_action_note
\`\`\`

No patient identifiers beyond an internal `patient_id` are used, and no clinical data is processed — the pipeline only reasons over claim status, payer, and dollar amount.

## Status

Core pipeline complete and tested end-to-end. Planned next steps:
- Move from manual trigger to a scheduled daily run
- Evaluate a direct data source integration (clearinghouse export or practice management system) in place of manual sheet entry

## Note on PHI / HIPAA

This pipeline is designed to operate on claim-level data (status, payer, amount, denial reason) rather than protected health information. Any production deployment handling real patient data would require a HIPAA-compliant infrastructure setup and a Business Associate Agreement (BAA) with relevant vendors before processing live PHI.
