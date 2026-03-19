# Getting Started with RAIC

---

## Overview

This guide shows how to start using RAIC in practice.

The goal is to:

- load RAIC context
- validate the repository
- execute the first workflow
- understand artifact flow

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/mcaseiro/RAIC.git
cd RAIC
```

---

## Step 2 — Read the Doctrine

Before executing anything:

- MANIFEST.md
- RAIC_PROTOCOL.md

This is mandatory.

---

## Step 3 — Explore the Structure

Key areas:

```
src/RAIC/
  manual/
  prompts/
  scripts/
  .generated/
```

---

## Step 4 — Validate Setup

```bash
cd src/RAIC
make validate
make doctor
```

---

## Step 5 — Load RAIC Context

The repository already contains:

- canonical context dump
- normalized artifacts
- resume prompts

Key file:

```
src/RAIC/imports/chatgpt/contexts/RAIC.md
```

---

## Step 6 — Run Bootstrap (Optional)

```bash
bash scripts/bootstrap_raic_context_from_import.sh
```

This will:

- ingest context
- generate artifacts
- build resume prompts

---

## Step 7 — Inspect Artifacts

```
.generated/prompt-protocol/
```

Look at:

- requests
- responses
- normalized
- resume-prompts

---

## Step 8 — Resume Work

Use:

```
resume-prompts/
```

to continue development in a new session.

---

## Step 9 — Execute a Task

Typical flow:

1. create request
2. get AI response
3. normalize output
4. generate resume
5. commit artifacts

---

## Step 10 — Commit Knowledge

Do not commit only code.

Commit:

- reasoning
- artifacts
- context

---

## Example Workflow

```bash
make make-remote-snapshot TASK=example
make ingest-remote-response FILE=output.txt
make normalize-latest-response
make make-resume-prompt
```

---

## Common Mistakes

- skipping normalization
- relying on chat memory
- not committing artifacts
- ignoring context

---

## Next Steps

- read Developer Manual
- explore Prompt Protocol
- contribute improvements

---

## Final Advice

RAIC is not about speed.

It is about:

> preserving intelligence across time

---

**RAIC made by RAIC.**