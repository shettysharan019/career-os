---
name: job-tracker
description: Keep the tracker (profile/tracker.csv, or the Google Sheet named in profile.md) current (companies, roles, stages, contacts, next actions) and say what to do today. Use for "add this job", "update tracker", "what's my pipeline", "what should I do today", or at the start of a job-hunt session.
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

## Asking a referrer about the interview

Never in the first message: the first message asks only for the referral. Ask once they have
said yes, or once the referral is submitted, as a thank-you plus a few questions.

1. **Thank first, then ask.** One line of thanks, then at most 4 questions, numbered, so a
   busy engineer can answer in 2 minutes from a phone.
2. **Ask about the shape, not the questions.** "Which topics come up" gets an answer; "what
   are the exact questions" reads as asking them to break a confidentiality promise.
3. **The question bank** (pick 3–4 that fit the role):
   1. How many rounds, and what is each one: coding, system design, a deep dive into past
      work, a manager round?
   2. In the coding round, is it DSA on a shared editor, or a practical task (debug this
      service, write a script)? Roughly which difficulty?
   3. For an SRE or platform role: is there a troubleshooting or on-call scenario round? Which
      tools does it lean on (Kubernetes, Linux, networking, Terraform)?
   4. What does the team value most in a hire at this level, and where do people usually
      fall short?
   5. Is there anything you wish you had prepared more for when you interviewed?
   6. Who would I be working with, and what is the team building this quarter?
4. **Offer a call.** "Happy to do a 10-minute call if that's easier." Many people say more
   on a call than in writing.
5. **Write down every answer** in the role's packet under "Interview intel", with the date
   and who said it, and turn it into practice items before the interview.

## Weekly review (Sunday)

Conversion per stage, which source works (referral vs cold vs portal), and what to change.
