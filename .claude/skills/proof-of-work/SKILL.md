---
name: proof-of-work
description: Get a repo, case study or GitHub profile safe and ready to make public - secret scan of the full git history, personal-data and boundary check, a README that a hiring manager reads in 60 seconds, then a per-item yes before anything is pushed or made public. Use for "make this repo public", "write a case study", "open-source this", "clean up my GitHub", or "profile README".
---

# Proof of work

Hiring managers read a README for about a minute. They rarely read source. The goal: each
public item proves one claim from `profile/evidence.md`, and leaks nothing.

## 1. Secret scan (always first)

A secret deleted in a later commit is still in the history. Bots scan new public repos
within minutes.

1. Check for gitleaks (`gitleaks version`). If missing, ask before installing. On Windows:
   `winget install --id Gitleaks.Gitleaks`. On macOS: `brew install gitleaks`.
2. Scan the **full history**, with secrets hidden from the output:
   `gitleaks git <repo> --redact --report-format json --report-path <scratch>/<repo>.json`
3. For a folder with no history yet: `gitleaks dir <folder> --redact`.
4. Triage each finding: real secret, placeholder or public-by-design (for example an
   IndexNow key). For a **real** secret: rotate it at the provider first. Rewriting history
   is not enough. Then publish a fresh repo, or rewrite history with `git filter-repo`.

## 2. Personal-data and boundary check

1. Grep for: real names, emails, phone numbers, home paths (`C:\Users\…`, `/Users/…`),
   employer and client names, internal hostnames, account IDs.
2. Check `profile/profile.md` boundaries: projects and income that must never be public.
3. Check ownership. Code built inside someone else's GitHub org, or for a client, is theirs.
   Publish a case study, not the code, and only with their OK in writing.
4. Check data: no user data, no copyrighted content, no production screenshots without
   blurring names, emails, handles and money.

## 3. The README (case-study shape)

1. **One line:** what it is and who uses it.
2. **Numbers table:** 3–5 metrics from `evidence.md`, with the period they cover.
3. **The hard problem:** why the obvious approach fails.
4. **Key decisions:** 3–5, each with the failure that forced it.
5. **Architecture:** a small diagram (ASCII or Mermaid).
6. **Screenshots or a live link.**
7. **Run it** (for code repos), and **tests**.
8. **What's not included**, and why.

## 4. Staging, then a yes per item

1. Prepare everything locally. Leave it uncommitted unless the person asks for a commit.
2. List each item with what will become visible. Get a yes **per item** before pushing,
   creating a remote repo or changing visibility.
3. After publishing: turn on GitHub secret scanning and push protection
   (`gh api -X PATCH repos/<owner>/<repo> -f security_and_analysis[secret_scanning][status]=enabled`),
   add topics, and pin the repo if it is among the best 6.
