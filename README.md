# Career OS

Run a job hunt as a system, with [Claude Code](https://claude.com/claude-code).

Your facts live in one private folder. Eight skills turn them into a resume tailored to every job,
applications, outreach drafts, mock interviews, daily DSA practice, a pipeline tracker and
public proof of work. Nothing leaves your machine without your yes.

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
  tracker.csv         companies, stages, next actions (or a Google Sheet named in profile.md)
  dsa-log.md          daily problem plan, log and progress
  interview-log.md    company research, topic tracker, mock scores
  applications/       one packet per role, plus the daily log

.claude/skills/     ← public: the process
  evidence-refresh    re-collect numbers from dashboards, repos, GitHub
  apply-daily         the daily applications session: research, tailor, fill, log
  resume-tailor       base variants per lane, or tailored to one JD
  interview-session   mock interviews, one question at a time, scored and tracked
  outreach            find the right person, draft the message (never sends)
  job-tracker         today's 3 actions, funnel, gap to goal
  dsa-session         today's problems, graded hints, code review, redo queue
  proof-of-work       secret scan → privacy check → case-study README → per-item yes
```

## Start

1. Fork or clone this repo.
2. `cp -r profile.example profile`
3. Open Claude Code in the folder and say: **"Set up my profile."** It asks for your goal,
   your work and your numbers, and fills in `profile/`.
4. Then, day to day:
   - "What should I do today?" → `job-tracker`
   - "Applications session" → `apply-daily`
   - "DSA session" → `dsa-session`
   - "Tailor my resume to this JD: <link>" → `resume-tailor`
   - "Interview session" → `interview-session`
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
