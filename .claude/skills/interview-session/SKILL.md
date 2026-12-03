---
name: interview-session
description: Run a mock interview session as the interviewer and keep the record - one question at a time, then a score and the stronger answer, across resume deep-dives, platform technical topics (Kubernetes, Linux, networking), concurrency coding, system design and behavioural rounds; track topics covered and weak spots. Use for "interview session", "mock interview", "test me", "grill me on my resume", or "what will they ask about X".
---

# Interview session

## Start of session

1. Read `profile/interview-log.md` (create it from the template at the end if missing):
   research notes per company, the topic tracker and past scores.
2. Read `profile/evidence.md` and the tailored resume of the company whose interview is
   nearest (from the tracker). Play that company's interviewer.
3. Plan today's session from the tracker: 1 resume deep-dive, 1 technical question from the
   weakest open topic, 1 behavioural. Say the plan in one line, then start.

## Each question

1. **Ask one question.** Wait for the answer. Never give the model answer first.
2. **Follow up at least twice,** as a real interviewer would: "why that and not X?", "what
   broke?", "how did you measure it?", "what happens under the hood when…?"
3. **Then give feedback:**
   - Scores from 1 to 5: structure, depth, ownership ("I" for your part, "we" for the
     team's), signal (would it move the interviewer to hire?).
   - What a strong answer holds, as a short outline in the person's own true facts. Never
     invent experience for them.
   - The technical depth missing, named precisely (for example "you didn't say what the
     kubelet does when a liveness probe fails").
   - One thing to read or try before the next session.
4. Log the question and scores at once.

## Topic tracks

- **Resume deep-dive:** every claim on the resume, pushed two levels down until the edge
  of what the person actually did.
- **Kubernetes from zero, hands-on:** pods and controllers → Services, Ingress and cluster
  DNS → config, secrets, probes, requests and limits → debugging (CrashLoopBackOff,
  ImagePullBackOff, Pending, OOMKilled) → control plane and what `kubectl apply` does →
  managed-cluster upgrades. Where possible, have the person run a local cluster (kind or
  minikube), break it on purpose and fix it.
- **Linux and networking:** processes and signals, memory, file descriptors, TCP, DNS, TLS,
  "the app is slow", "DNS fails", "what happens when you type a URL".
- **Concurrency coding:** bounded thread-safe queue → thread pool (submit, shutdown,
  timeouts, task exceptions) → reader-writer lock → a thread-safe allocator such as a
  parking lot. Review the code for races, deadlocks and lost wake-ups.
- **System design** and **behavioural (STAR)** as the target company's loop requires.

## End of session

Update the topic tracker (not started / learning / can explain / interview-ready), list the
3 weakest moments with the fix, and name the next session's first question.

## Log template

```
# Interview log
## Company research   (loop, rounds, sources, per company)
## Topic tracker      (topic | status | last practised | weak spot)
## Session log        (date | question | S/D/O/Sig | what to fix)
```
