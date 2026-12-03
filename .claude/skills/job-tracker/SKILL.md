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

## Scouting new roles

1. **Company boards first.** Greenhouse (`boards-api.greenhouse.io/v1/boards/<co>/jobs`), Ashby
   and Lever have public JSON APIs: the post, its date and its form questions, with no login.
2. **LinkedIn for breadth.** Search the past week, by role and city, then filter out staffing
   agencies, IT-services firms and titles above the person's level. Read the full post before
   adding a row: the years asked and the stack decide fit, not the title.
3. **A referral beats a cold apply.** Most posts show "200+ applicants". For each shortlisted
   company, look for a 1st-degree connection, then an alum of the person's college, then a
   2nd-degree engineer with many mutuals. Put the name in `contact`.
4. **Write the packet, never send it.** One file per role in `profile/applications/`: fit
   table, form answers, a referral note under 300 characters. The person sends and submits.

## Weekly review (Sunday)

Conversion per stage, which source works (referral vs cold vs portal), and what to change.
