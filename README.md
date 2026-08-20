# ASD-STE101

An unofficial extension of **ASD-STE100 Simplified Technical English** to software
development.

ASD-STE100 is a controlled language: 53 writing rules and a closed dictionary of
approximately 900 approved words, each with one meaning and one part of speech. It was
built for aircraft maintenance documentation, and it governs technical documentation
only.

This document adds the surfaces software has and aerospace manuals do not: code comments
and docstrings, identifiers, commit messages, requirements, and the prose an AI agent
writes back to a human.

## Contents

- **[ASD-STE101.md](ASD-STE101.md)** — the specification.
  - **Part 1** — 31 rules in nine sections, numbered `S1.1` to `S9`, in their own
    namespace so they never collide with ASD's 53.
  - **Part 2** — the Software Annex: approved meanings for the words a controlled
    language must pin down and ASD's dictionary does not carry (*call*, *return*, *load*,
    *commit*, *fault*, *error*, *failure*).

## The two rules that motivated it

- **S3.1 — Comments are timeless.** A comment states what the code does. It carries no
  trace of the conversation, the diff, or the moment it was written.
- **S3.2 — A comment must add information the code does not carry.** A comment that
  restates the code is a violation, and is deleted rather than reworded.

## Status

Issue 0.1, 2026-08-20. **Not published, endorsed, or reviewed by ASD.** ASD-STE100 is the
property of the AeroSpace and Defence Industries Association of Europe, and is a free
download from [asd-ste100.org](https://www.asd-ste100.org/). You need it to apply this
document. No part of it is reproduced here.

Nothing is machine-checked yet. Rules S1.5, S3.1, S3.2, S4, and S5.1 are mechanically
checkable and are the first candidates for a linter ruleset.
