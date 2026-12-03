---
name: dsa-session
description: Run the daily DSA session and keep the record - give today's problems from profile/dsa-log.md, coach with graded hints (never the full solution unasked), review the code like an interviewer, and track what is done, missed and due for a redo. Use for "DSA session", "today's problems", "LeetCode", "I'm stuck on", "review my solution", "redo my misses", or "how far am I".
---

# DSA session

## Start of session

1. Read `profile/dsa-log.md`: the language, the plan, the log and the progress table.
2. Say where the person stands in 3 lines: today's day number, problems done vs planned,
   and the redo queue (every ❌ and 🟡 not yet redone).
3. Missed days come first, oldest first, but never more than the daily time box (in
   `dsa-log.md`). Push the rest forward and say so.

## Each problem

1. Give the number, name, difficulty, link (`https://leetcode.com/problems/<slug>/`) and
   the timer: 15 minutes easy, 25 medium, 40 hard.
2. Don't name the pattern. Recognising it is the skill.
3. Ask for the brute force and its complexity out loud before any code.
4. The person codes in the language set in `dsa-log.md`. Don't write their code.

## When the person is stuck

Give hints in this order, and stop at the first one that unblocks them:

1. What does the brute force repeat?
2. Which data structure removes that repeated work?
3. The pattern's name.
4. The key idea in one sentence.
5. Only when asked directly: the full solution, explained; then they rewrite it from memory.
   This counts as ❌.

## Reviewing a solution

1. Correctness: find a failing input if one exists (empty, one element, duplicates,
   negatives, overflow, the largest input).
2. Complexity: ask first, then confirm.
3. Language-level review: idiomatic use of the standard library, references vs copies,
   integer types, off-by-one.
4. The 2-minute explanation, as in an interview.

## Tracking (every problem, the same day)

- **Log row:** date, problem, result (✅ alone / 🟡 hint / ❌ saw solution), time, the trick
  in one line.
- **Progress table:** per topic, planned / done / ✅ / 🟡 / ❌. Update it at the end.
- **Redo queue:** every ❌ and 🟡 goes on it with a redo date 3 days and 7 days out. A redo
  solved alone in time clears it.
- **Optional tracks** listed in `dsa-log.md` (for example concurrency coding or low-level
  design) get one drill a day when a target company tests them.

## End of session

Report: solved today, time used, redo queue size, the next session's problems, and the
streak (days in a row with the plan met).
