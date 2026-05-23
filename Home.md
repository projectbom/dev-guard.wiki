# dev-guard Wiki Structure

## Home

### What is dev-guard?

dev-guard is an AI coding workflow guardrail CLI optimized for TypeScript and Node.js projects.

It helps reduce:

* prompt contamination
* unrelated file changes
* stale context leakage
* workflow drift
* oversized AI prompts

Core workflow:

```bash
dev-guard init
dev-guard status
dev-guard "Fix the previous question changing when going back"
dev-guard done
```

---

# Getting Started

## Installation

```bash
pnpm install
pnpm run build
```

## Initialize a Project

```bash
dev-guard init
```

Creates:

* `.devguard/`
* docs guard structure
* scan cache
* task memory

---

# Recommended Workflow

## 1. Check Project Status

```bash
dev-guard status
```

Shows:

* detected project
* provider/model
* git baseline
* drift status
* next recommended action

---

## 2. Generate a Task

```bash
dev-guard "Fix loading flicker on dashboard"
```

dev-guard automatically:

* refreshes project context
* detects task type
* selects relevant files
* generates compact Codex prompt
* saves `.devguard/task.md`

---

## 3. Use Codex

Copy generated prompt into Codex.

Codex performs implementation.

---

## 4. Validate Changes

```bash
dev-guard done
```

Runs:

* refresh
* local checks
* heuristic review
* compact report
* update preview

---

## 5. Apply Documentation Updates

Preview:

```bash
dev-guard update
```

Apply managed block updates:

```bash
dev-guard update --write
```

---

# Core Concepts

## Task Routing

dev-guard classifies tasks before prompt generation.

Examples:

* bugfix
* i18n
* architecture
* migration
* ui_text_cleanup
* performance

This helps:

* reduce prompt contamination
* limit unrelated scope expansion
* improve file relevance

---

## Drift Detection

dev-guard detects:

* stale context contamination
* unrelated wording cleanup
* oversized diff expansion
* semantic mismatch
* suspicious architecture drift

Review/check can warn before changes become dangerous.

---

## Adaptive Prompt Density

Prompt density changes automatically based on task complexity.

Examples:

* wording cleanup → ultra
* bugfix → compact
* architecture → verbose

Goal:

* reduce token usage
* preserve important guardrails

---

# Commands

## Basic Commands

```bash
dev-guard init
dev-guard status
dev-guard "requirement"
dev-guard done
dev-guard watch
```

---

## Advanced Commands

```bash
dev-guard task-ai
dev-guard prompt
dev-guard check
dev-guard review
dev-guard report
dev-guard update
dev-guard doctor
dev-guard telemetry
dev-guard self
dev-guard self-check
```

---

# AI Provider Setup

Environment variable recommended:

```bash
export OPENAI_API_KEY=your_key
```

Provider configuration:

```bash
dev-guard configure ai --provider openai --model gpt-4o-mini
```

Even without a provider:

* local heuristic checks
* drift review
* compact task generation
  still work.

---

# Safety Model

dev-guard is designed around:

* safe automation
* scope locking
* prompt compression
* review-first workflow
* explicit write actions

Important:

* `update` is preview-only
* `update --write` performs actual docs updates

---

# Project Scope

Currently optimized for:

* TypeScript
* Node.js
* Next.js workflows

Architecture is designed to become more language-agnostic over time.

---

# Alpha Status

Current status:

* Public Alpha
* heuristic-heavy
* actively evolving

Expected limitations:

* TypeScript/Node-focused heuristics
* provider-less review is heuristic-only
* drift detection is not full semantic reasoning
* large untracked repos may produce noisy warnings

---

# Deep Documentation

Recommended deep docs:

* commands.md
* architecture.md
* task-ai.md
* review-and-drift.md
* watch.md
* update.md

---

# Development Workflow

dev-guard itself is developed using dev-guard workflows.

Internal development commands:

* `dev-guard self`
* `dev-guard self-check`

These are intentionally separated from the main onboarding flow.
