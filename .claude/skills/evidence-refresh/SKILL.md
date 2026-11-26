---
name: evidence-refresh
description: Re-collect the numbers behind every resume claim (product admin pages, analytics, cost dashboards, GitHub) and update profile/evidence.md with sources and dates. Use when asked to "refresh my numbers", "update evidence", before rewriting a resume or LinkedIn, and weekly during an active job hunt.
---

# Evidence refresh

`profile/evidence.md` is the only source of claims. This skill keeps it true.

## Steps

1. Read `profile/evidence.md`. List each claim with its date. Mark any claim older than 14
   days as stale.
2. For each stale claim, find its source in the file and re-collect it:
   - **A web dashboard the person is signed in to** (product admin, analytics, cloud
     console): use the browser tools on the person's own browser. Open a new tab. Read
     only. Never click a button that changes data.
   - **A local repo:** count from the code or data (for example `git log`, a script, a
     database query against a read-only connection).
   - **GitHub:** `gh` for stars, commits, contributors, visibility.
   - **No access:** ask the person for a screenshot. Read it, and record "screenshot, <date>"
     as the source.
3. Compare old and new. Write the new value, the source and today's date. When a number
   went down, keep the old value in a note: a falling metric is a story to prepare for.
4. Check each claim's wording against the data:
   - "daily" needs a daily count. "Users" means people who used it, not sign-ups.
   - A rate needs both numbers measured over the same period. If tracking started late,
     say so, and don't quote the rate.
   - Savings need a before and an after from the same scope (same account, same period
     length).
5. List every resume or LinkedIn line that the new numbers make wrong. Don't edit the resume
   in this skill; hand the list to `resume-tailor`.

## Output

A short table: claim | old | new | source | action needed.

## Never

- Never store passwords, tokens or session cookies in the evidence file.
- Never put numbers from `profile/` into a tracked file.
