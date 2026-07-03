# Secret Decisions

## Handoff Metadata

- Handoff ID: `20260703-194241-codex-microwavetech-basic-chapter-2-study-hand-anon64bb3c`
- Project: microwavetech-basic-chapter-2-study-handoff

Follow `/home/mmm/Documents/PersonalDocs/MicrowaveTech/.session_handoffs/protocol/SECRET_TRANSFER_PROTOCOL.md`.

## Decision Table

| Label | Category | Purpose | Source / Reference | Decision | Blocking? | Notes |
|---|---|---|---|---|---|---|
| Course materials | not-needed-now | Continue study session | Local PDF/PPTX files in `PROJECT_ROOT` | No secret handling required | No | Course/copyright handling is separate from secret handling |
| GitHub SSH access | reference-only | Connect and eventually push to GitHub | User's normal SSH agent/keychain or `~/.ssh` on their machine | Do not copy keys into handoff; reference only | Yes, for GitHub operations | Current sandbox did not verify SSH access |

## Pending User Decisions

- [ ] Decide whether `.session_handoffs/`, `SESSION_HANDOFF.md`, and `NEXT_SESSION_PROMPT.txt` should be committed to the GitHub repository.
- [ ] Decide whether the repository will be private before pushing copyrighted course materials.

Do not paste plaintext secret values in this file unless the user explicitly approves the destination and risk.
