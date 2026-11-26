---
name: job-tracker
description: Keep profile/tracker.csv current (companies, roles, stages, contacts, next actions) and say what to do today. Use for "add this job", "update tracker", "what's my pipeline", "what should I do today", or at the start of a job-hunt session.
---

# Job tracker

`profile/tracker.csv` columns:
`company,role,lane,stage,source,contact,applied_on,next_action,next_action_on,ctc_range,notes`

Stages, in order: `target → contacted → referred → applied → screen → technical → final →
offer → closed-won / closed-lost`.

## Daily view (default)

1. Read the tracker and `profile/profile.md` (goal date, pipeline-full date).
2. Show:
   - **Due today or overdue:** rows with `next_action_on` ≤ today;
   - **Funnel:** count per stage, per lane;
   - **Gap to goal:** to land one offer, plan for about 30–40 targets → 15 contacts →
     8 screens → 3 finals. Say how far the pipeline is from that, and the date it must be full.
3. Pick the **3 most valuable actions** for today. Interviews first, then follow-ups, then
   new outreach.

## Adding or updating a row

- From a JD link or text: company, role, lane (match `profile.md`), location, CTC if posted.
- Every row has a `next_action` and a `next_action_on`. A row without a next step is dead.
- Moving to `closed-lost`: write one line on why in `notes`. Read these weekly for patterns.

## Weekly review (Sunday)

Conversion per stage, which source works (referral vs cold vs portal), and what to change.
