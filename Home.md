# RAIC — Repository-Anchored AI Collaboration
## Wiki Home

---

## Welcome

Welcome to the official Wiki of **RAIC (Repository-Anchored AI Collaboration)**.

RAIC is a Knowledge-First development paradigm designed to eliminate **Context Debt** by anchoring reasoning, decisions, and AI interaction workflows directly into a version-controlled repository.

This Wiki complements the repository by providing structured navigation, deeper explanations, and guided exploration of the RAIC methodology.

---

## What is RAIC?

RAIC is a design pattern that redefines how software is built with AI assistance.

It introduces a fundamental shift:

> From conversation-based development  
> To knowledge-based development

### Core Model

- **Repository** → Memory (Knowledge Base)
- **AI** → Stateless Execution Engine
- **Developer** → Curator
- **Protocol** → Continuity Mechanism

---

## The Problem — Context Debt

Modern development loses knowledge constantly.

Context lives in:
- chat sessions
- tickets
- human memory
- disconnected documents

When that context disappears, systems accumulate:

> **Context Debt**

RAIC solves this by making the repository itself the durable container of knowledge and reasoning.

---

## What This Repository Represents

This repository is the **first public RAIC bootstrap**.

It includes:

- Core doctrine and governance
- Prompt protocol implementation
- Canonical RAIC context already ingested
- Resume artifacts for continuity
- Platform adapters (ChatGPT / Claude)
- Manuals for usage and development

This means RAIC is not just described — it is already **operational inside this repository**.

---

## Start Here (Recommended Path)

If you are new to RAIC, follow this order:

### 1. Read the Doctrine

- [MANIFEST.md](../blob/main/MANIFEST.md)
- [RAIC_PROTOCOL.md](../blob/main/RAIC_PROTOCOL.md)

---

### 2. Understand the System

- [RAIC Methodology](../blob/main/src/RAIC/manual/raic-methodology.md)
- [RAIC Architecture](../blob/main/src/RAIC/manual/raic-architecture.md)

---

### 3. Learn How to Use RAIC

- [Usage Manual](../blob/main/src/RAIC/manual/usage/README.md)

Key pages:
- Validate → `validate.md`
- Doctor → `doctor.md`
- Prompt Protocol → `prompt-protocol.md`
- Resume Workflow → `resume-latest-workspace.md`

---

### 4. Learn How to Extend RAIC

- [Developer Manual](../blob/main/src/RAIC/manual/developer/README.md)

Important topics:
- Prompt Protocol design
- Adapter contracts
- Artifact taxonomy
- Workspace index
- Script architecture

---

### 5. Load the RAIC Context

- [RAIC Context Dump](../blob/main/src/RAIC/imports/chatgpt/contexts/RAIC.md)

This is the canonical context used to bootstrap new workspaces.

---

### 6. Resume Development

- [.generated Resume Prompts](../tree/main/src/RAIC/.generated/prompt-protocol/resume-prompts/)

These allow continuation of work without relying on chat history.

---

## Repository Structure Overview

```
RAIC/
├── Root governance (MANIFEST, PROTOCOL, CONTRIBUTING, GOVERNANCE)
├── src/RAIC/
│   ├── manual/
│   ├── prompts/
│   ├── scripts/
│   ├── .generated/
│   ├── project-logs/
│   ├── decision-logs/
│   └── contexts/
├── src/chatgpt/
├── src/claude/
```

---

## How RAIC Works (Conceptual Flow)

RAIC defines a strict interaction lifecycle:

```
request → response → normalized → resume
```

Each step is:
- stored
- versioned
- reusable

This creates:

- continuity across sessions
- reproducible development flows
- auditable reasoning

---

## Key Concepts

### Knowledge Base First
The repository is the system memory.

### Stateless AI
AI is execution, not persistence.

### Knowledge Trail
Every decision must be traceable.

### Curation over Conversation
Chats are not trusted — artifacts are.

### RAIC Made by RAIC
The system evolves using its own methodology.

---

## Who Should Use RAIC?

RAIC is designed for:

- distributed engineering teams
- AI-assisted development workflows
- long-lived systems
- architecture-driven projects
- research in knowledge-centric systems

---

## Contribution Model

RAIC is not traditional open source.

Contributors must:

- preserve the knowledge base
- include reasoning with changes
- maintain reproducibility
- follow the RAIC protocol

See:
- [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md)
- [GOVERNANCE.md](../blob/main/GOVERNANCE.md)

---

## Roadmap Direction

Current state: **v0.9 — Public Bootstrap**

Next directions:

- deterministic replay
- validation engine
- multi-workspace orchestration
- protocol evolution
- large-scale contributor onboarding

---

## Research and Vision

RAIC introduces:

> Repository-Native Intelligence Systems

A future where:

- reasoning is versioned
- knowledge is shared
- AI collaboration is structured and reproducible

---

## Author

Mario Caseiro  
mcl.caseiro@gmail.com  
LLM nickname: **29.745.921-1**

---

## Final Statement

RAIC is not just documentation.

It is:

> A transition in how software is built with AI.

---

**RAIC made by RAIC.**