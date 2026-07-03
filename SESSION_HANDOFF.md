# MicrowaveTech Basic Session Handoff

Created: 2026-07-03, Asia/Shanghai

## Purpose

This directory contains course materials for a Microwave Technology Basics class. The user is preparing for a final exam and wants explanations based on the teacher's slides, assuming they know only prerequisite courses and are new to microwave principles.

## Materials Already Identified

- `2.122.5.pdf`: chapter 2 slides, sections 2.1-2.5.
- `2.6  .pptx`: section 2.6, impedance and admittance charts.
- `2.7(2).pptx`: section 2.7, transmission-line impedance matching.
- `微波技术基础_廖承恩_94版本.pdf`: reference textbook.
- Additional chapter 3 slides and homework documents are also present.

## What Has Been Explained

- Chapter 2 overview: distributed parameters, transmission-line equations, reflection, standing waves, power/efficiency, Smith chart, impedance matching.
- Sections 2.1-2.3:
  - transmission lines guide electromagnetic waves;
  - low-frequency lumped circuits differ from microwave distributed-parameter systems;
  - `R1, L1, G1, C1` are per-unit-length parameters;
  - `Z1 = R1 + jωL1`, `Y1 = G1 + jωC1`;
  - the transmission-line wave solution is `U(z)=A1e^(-γz)+A2e^(γz)`, `I(z)=A1/Z0 e^(-γz)-A2/Z0 e^(γz)`;
  - `A1` represents the incident wave and `A2` the reflected wave.
- How to determine `A1` and `A2`:
  - from start-end conditions, load-end conditions, or source-and-load conditions;
  - these named solutions are not new physics, only the same general solution rewritten for different boundary conditions.
- Lossless line:
  - `R1=0`, `G1=0`;
  - `Z0=sqrt(L1/C1)`;
  - `γ=jβ`, `α=0`, `β=ωsqrt(L1C1)`.
- Microwave low-loss line:
  - `R1 << ωL1`, `G1 << ωC1`;
  - `Z0≈sqrt(L1/C1)`;
  - `β≈ωsqrt(L1C1)`;
  - `α≈R1/(2Z0)+G1Z0/2`.
- Reflection and standing-wave parameters:
  - `Γ=(ZL-Z0)/(ZL+Z0)`;
  - reflected power ratio is `|Γ|^2`;
  - standing-wave ratio `S=(1+|Γ|)/(1-|Γ|)`;
  - traveling-wave coefficient `K=1/S`.
- Input impedance / apparent impedance:
  - meaning: looking from some point on the line toward the load, the equivalent impedance seen there;
  - general form: `Zin(l)=Z0 (ZL+Z0 tanh(γl))/(Z0+ZL tanh(γl))`;
  - lossless form: `Zin(l)=Z0 (ZL+jZ0 tan(βl))/(Z0+jZL tan(βl))`;
  - important cases: matched load, short circuit, open circuit, quarter-wave transformer.

## Teaching Style To Continue

Use Chinese. Explain intuitively first, then formulas, then exam usage. Do not assume the user remembers electromagnetics or circuit theory details. Keep tying formulas back to the idea:

`line properties -> wave propagation -> mismatch reflection -> standing waves -> impedance matching`.

## Current Handoff Snapshot

The standard session-handoff snapshot is stored at:

`.session_handoffs/handoffs/2026/07/20260703-194241-codex-microwavetech-basic-chapter-2-study-hand-anon64bb3c/`

Read `START_HERE.md` in that directory for the full resume protocol.

## Git Status

The user asked to initialize this directory as a Git repository and connect it to:

`git@github.com:MMMa3/MicrowaveTechBasic.git`

This could not be completed in the current Codex sandbox because the project root contains an empty read-only `.git` directory. `git init` failed with `.git/hooks/: Read-only file system`, and an escalated attempt was rejected by policy.

Next safe Git commands to run in a normal terminal where `.git` is writable:

```bash
git init
git remote add origin git@github.com:MMMa3/MicrowaveTechBasic.git
```

If `origin` already exists:

```bash
git remote set-url origin git@github.com:MMMa3/MicrowaveTechBasic.git
```
