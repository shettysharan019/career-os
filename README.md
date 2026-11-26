# Career OS

Run a job hunt as a system, with [Claude Code](https://claude.com/claude-code).

Your facts live in one private folder. Seven skills turn them into a tailored resume,
outreach drafts, mock interviews, daily DSA practice, a pipeline tracker and public proof of
work. Nothing leaves your machine without your yes.

## Why

Most job hunts fail in the same places:

1. **Claims that don't survive the interview.** A number on the resume that you can't source,
   or "daily users" that were monthly.
2. **No pipeline.** Ten applications on a portal and then waiting.
3. **Practice that starts too late.** The first real interview becomes the warm-up.
4. **Invisible work.** The best projects are private repos.

Career OS fixes each with one rule: **every claim comes from `profile/evidence.md`, with a
source and a date.**

## How it works

```
profile/            ← private, gitignored: your facts
  profile.md          goal, positioning, lanes, what must never be public
  evidence.md         every claim, with source and date
  tracker.csv         companies, stages, next actions
  dsa-log.md          daily problem plan and log

.claude/skills/     ← public: the process
  evidence-refresh    re-collect numbers from dashboards, repos, GitHub
  resume-tailor       base variants per lane, or tailored to one JD
  interview-drill     mock rounds with follow-ups and a 1–4 score
  outreach            find the right person, draft the message (never sends)
  job-tracker         today's 3 actions, funnel, gap to goal
  dsa-coach           today's problems, graded hints, code review, log
  proof-of-work       secret scan → privacy check → case-study README → per-item yes
```

## Start

1. Fork or clone this repo.
2. `cp -r profile.example profile`
3. Open Claude Code in the folder and say: **"Set up my profile."** It asks for your goal,
   your work and your numbers, and fills in `profile/`.
4. Then, day to day:
   - "What should I do today?" → `job-tracker`
   - "Today's problems" → `dsa-coach`
   - "Tailor my resume to this JD: <link>" → `resume-tailor`
   - "Grill me on my resume" → `interview-drill`
   - "Write a referral message for <company>" → `outreach`
   - "Make <repo> public" → `proof-of-work`

## Privacy

- `profile/` is in `.gitignore`. Your data is never committed.
- Skills draft emails and messages. They never send, post, apply or push without a yes for
  that item.
- `proof-of-work` runs [gitleaks](https://github.com/gitleaks/gitleaks) over the full git
  history before anything goes public.

## License

MIT
