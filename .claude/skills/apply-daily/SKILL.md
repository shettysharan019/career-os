---
name: apply-daily
description: Run the day's application session - find roles, research each company, build a resume tailored to each job from evidence only, fill the application forms in the browser, and log every one, until the daily target (default 10) is met. Use for "applications session", "apply for jobs", "apply to <company>", "today's 10", or "continue applying".
---

# Apply daily

One session, one goal: the daily target of applications (`profile/profile.md` → Daily target,
default 10), each with its own resume. Volume never beats truth: a role that needs a claim
the person can't back is skipped, not stretched.

## Before the first form

1. Read `profile/profile.md` (goal, lanes, boundaries, **Application form answers**) and
   `profile/evidence.md`.
2. Read the tracker (the CSV or Google Sheet named in `profile.md`). Count today's
   applications. Finish any form left half-filled.
3. Read `profile/applications/log.md` (create it if missing): yesterday's count, forms
   waiting on the person, follow-ups due.

## Keep the pipeline full

If fewer roles are ready than the target needs, scout first (see `job-tracker` → Scouting):
company boards (Greenhouse, Ashby, Lever APIs), then LinkedIn's past-week results. Skip
staffing agencies, IT-services firms and titles above the person's level. Rank by fit, then
pay band, then how fresh the post is.

## Each application, in this order

1. **Read the whole job post.** List what it screens for: skills, years, level, location.
2. **Research the company** (10 minutes, not an hour): what it sells, its size, the
   interview loop people report (LeetCode Discuss, Glassdoor), the pay band (Levels.fyi,
   AmbitionBox). Flag a band far below the goal in one line.
3. **Tailor the resume** with `resume-tailor`: choose and order true facts, rename them into
   the post's words, score the keywords, keep it to one page. **Never add a skill, number
   or tool that `evidence.md` doesn't back.** A gap goes on the interview prep list instead.
4. **Write the packet** `profile/applications/<company>-<role>.md`: fit and gap table, the
   pay note, form answers, a referral contact if one exists (see `outreach`), and the
   interview loop.
5. **Fill the form** in the browser:
   - Use the standing answers in `profile.md` for repeated fields (contact, notice period,
     current pay, gender, location).
   - Expected pay: propose a figure per role from its band, aimed at the top, and note it in
     the packet.
   - **Privacy policy checkbox:** open and read the policy before ticking it. Tick it if it
     is standard, and list anything unusual for the person: data kept for years, sold or
     shared with third parties, sent abroad, used to train models, background checks,
     consent to calls or marketing, a waiver of rights.
   - **Stop and ask** for anything else: an NDA or other agreement, a question with no
     standing answer, an essay the packet doesn't cover, an assessment link.
   - Upload the tailored PDF, never the base resume.
6. **Submit** when nothing is waiting on the person. Check the confirmation page or email.
7. **Log it** in the tracker (stage `applied`, date, next action and date) and in
   `applications/log.md`.

## End of session

Report: applied today (n / target), forms waiting on the person and why, unusual privacy
terms found, referral notes to send, and the pipeline left for tomorrow.
