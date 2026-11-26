---
name: resume-tailor
description: Build or tailor a one-page resume from profile/evidence.md, as a base variant per lane (for example platform vs product) or for one job description. Use for "update my resume", "tailor my resume to this JD", "make a resume variant", or after evidence-refresh flags a wrong line.
---

# Resume tailor

## Inputs

- `profile/profile.md`: lanes, positioning, boundaries.
- `profile/evidence.md`: the only allowed source of claims.
- Optional: a job description (pasted text or URL).

## Steps

1. **Pick the lane.** With a JD, match it to a lane in `profile.md`. Without one, build the
   base variant the person asked for.
2. **Extract what the JD screens for.** List the top 8 skills and keywords and the seniority
   signals. Mark each as: have evidence / have it but no evidence / don't have it.
3. **Write bullets from evidence only.** Each bullet:
   - starts with a strong verb, then the result, then how;
   - carries one number from `evidence.md`, worded exactly as the evidence allows;
   - uses the JD's words where they are true.
4. **Order by what the reader screens for.** For a platform role, infrastructure work comes
   first. For a product role, shipped products and users come first.
5. **Check boundaries.** Remove anything `profile.md` marks never-public. Side projects say
   "built" or "designed", not "freelance" or "client", unless `profile.md` allows it.
6. **Cut to one page.** Under 3 years of experience means one page. Drop the weakest bullet,
   not the font size.
7. **Run the interview test.** For every bullet, write the first question an interviewer
   would ask and check the person can answer it from `evidence.md`. Flag any bullet that
   fails.
8. **Save** to `profile/resumes/<variant>-<yyyy-mm-dd>.md`, and convert it to PDF or DOCX
   if asked.

## Output

The resume, then: JD keywords still missing, bullets that fail the interview test, and what
evidence would fix them.

## Never

- Never add a skill, tool or number that `evidence.md` does not support.
- Never change a metric's meaning ("47 monthly active" ≠ "47 daily").
