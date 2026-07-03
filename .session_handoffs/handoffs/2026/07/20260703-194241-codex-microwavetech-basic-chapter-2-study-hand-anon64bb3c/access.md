# Access And Credentials

## Handoff Metadata

- Handoff ID: `20260703-194241-codex-microwavetech-basic-chapter-2-study-hand-anon64bb3c`
- Project: microwavetech-basic-chapter-2-study-handoff

This file records where required credentials, logins, and permissions can be found. Do not write plaintext secrets here.

## Access Overview

No credentials are required to continue the course-learning portion of this task. All known course materials are local files under `PROJECT_ROOT`.

GitHub remote setup was requested, but this session did not verify SSH authentication for `git@github.com:MMMa3/MicrowaveTechBasic.git`. The current sandbox also cannot write the `.git` directory, so repository initialization is blocked here.

## Required Credentials / Authorizations

| Purpose | Type | Name / Variable / Path / Item | Present? | Verification Status | How Next Session Should Use It | Blocking? |
|---|---|---|---|---|---|---|
| Continue course explanation | Local files | `PROJECT_ROOT/*.pdf`, `PROJECT_ROOT/*.pptx` | Yes | Verified by listing and prior reading | Read slides first; use textbook only as support | No |
| Connect to GitHub remote | SSH credential | User's normal SSH key / GitHub account for `git@github.com:MMMa3/MicrowaveTechBasic.git` | Unknown | Not verified in this sandbox | In a real terminal, run `ssh -T git@github.com` or attempt `git ls-remote` if network/SSH is available | Yes, for push/pull only |
| Initialize Git repository | Filesystem permission | Writable `PROJECT_ROOT/.git` | No in current sandbox | Verified blocked by `git init` and test write | Retry outside the current sandbox or in a fresh clone/real filesystem | Yes |

## Missing Access Checklist

- [ ] Need writable `.git` directory or an environment without the read-only `.git` mount.
  - Purpose: initialize local Git repository and add remote.
  - What user should provide: run the Git commands locally, or open a session/environment where `.git` is writable.
  - What is blocked: `git init`, `git remote add origin ...`.
  - Alternative: copy files to a new directory without the read-only `.git` placeholder and initialize there.
  - Verification status: blocked as of 2026-07-03 19:45 CST.

## Safe Access Instructions

- Use the references in this file before asking the user to repeat information.
- Do not print secret values.
- Do not copy secrets into chat.
- Do not write plaintext secrets to tracked files.
