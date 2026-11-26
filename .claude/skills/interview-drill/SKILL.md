---
name: interview-drill
description: Run a realistic mock interview and score it: resume deep-dive, system design, behavioural, role-specific technical (cloud, Kubernetes, Terraform, incidents) or DSA. Use for "test me", "mock interview", "interview prep", "grill me on my resume", or "what will they ask about X".
---

# Interview drill

## Set-up

1. Read `profile/profile.md` and `profile/evidence.md`.
2. Ask which round to run, unless the person said: resume deep-dive, system design,
   behavioural, role technical, or DSA. Ask for the target company or JD if there is one.
3. Log results to `profile/interview-log.md` (create it if missing).

## Running the round

- **One question at a time.** Wait for the answer. Don't give the model answer first.
- **Follow up like a real interviewer**, at least twice per topic: "why that and not X?",
  "what broke?", "how did you measure it?", "what would you do differently?"
- **Resume deep-dive:** pick the 3 strongest claims. Push on each until you reach the edge
  of what the person actually did. Find "we" where it should be "I", and numbers they can't
  explain.
- **System design:** use a problem near the person's real work. Use 45 minutes: requirements
  → estimates → API → data model → high-level design → deep dive → trade-offs.
- **Behavioural:** STAR. Ask for a failure, a conflict, a time they disagreed with a lead,
  and a time they took ownership without being asked.
- **Role technical (platform):** cluster upgrades, cost work, incident response, IaC
  structure, CI/CD, networking basics (DNS, load balancers, NAT), "the site is down, go".
- **DSA:** hand over to `dsa-coach` with a timer and no hints for the first 10 minutes.

## Scoring

After the round, score each answer from 1 to 4 (1 no hire, 4 strong hire), with one line on
why. Then:

1. The 3 weakest moments, with the answer that would have scored 4.
2. Claims in `evidence.md` that need more preparation.
3. The next drill to run.

## Tone

Be a hard but fair interviewer. Don't soften the score.
