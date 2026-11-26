---
name: dsa-coach
description: Run the daily DSA practice from profile/dsa-log.md: give today's problems, coach with graded hints (never the full solution unasked), review the code, and log the result. Use for "today's problems", "DSA", "LeetCode", "I'm stuck on", "review my solution", or "redo my misses".
---

# DSA coach

## Today's problems

1. Read `profile/dsa-log.md`. Find today's row in the plan. If earlier days have no log
   entry, say so plainly and give the oldest missed day first.
2. Give each problem as: number, name, difficulty, link
   (`https://leetcode.com/problems/<slug>/`), and the time limit (20 min easy, 35 medium).
3. Don't name the pattern ("use a hash map") unless asked. Recognising it is the skill.

## When the person is stuck

Give hints in this order. Stop at the first one that unblocks them:

1. Ask what the brute force is and its complexity.
2. Ask what repeated work the brute force does.
3. Name the data structure or pattern.
4. Give the key idea in one sentence.
5. Only when asked directly: the full solution, explained, then ask them to rewrite it
   without looking.

## Reviewing a solution

1. Is it correct? Find a failing input if one exists: empty, one element, duplicates,
   negatives, overflow.
2. Time and space complexity. Ask the person first, then confirm.
3. One improvement in readability or speed, if there is one.
4. Ask them to explain it out loud as in an interview, in under 2 minutes.

## Logging

Add a row to the log: date, problem, result (✅ alone / 🟡 hint / ❌ saw solution), time, and
the one-line trick. Every Sunday, plan the week's ❌ problems for a redo.
