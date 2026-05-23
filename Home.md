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