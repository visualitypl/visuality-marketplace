---
description: Initialize thoughts system for current repository
---

# Initialize Thoughts System

Initialize the thoughts system for the current repository: a plain `./thoughts/` directory at the repository root, where the RPI workflow commands write their documents.

## Process

### Step 1: Diagnostic Checks

Run these checks and collect results:

1. Current dir is git repo: `test -d ".git"`
2. `./thoughts/shared` structure exists: `test -d "./thoughts/shared/handoffs" && test -d "./thoughts/shared/plans" && test -d "./thoughts/shared/research" && test -d "./thoughts/shared/notes"`

### Step 2: Report or Fix

**If all checks pass:**
```
Thoughts system ready. RPI workflow commands will now work correctly.

- Repository: OK (thoughts/shared/{handoffs,plans,research,notes})
```

**If any check fails:**
Build todo list of what needs fixing, present to user, wait for authorization.

### Step 3: Execute Fixes (after authorization)

**If `./thoughts/shared` structure missing:**
```bash
mkdir -p ./thoughts/shared/handoffs ./thoughts/shared/plans ./thoughts/shared/research ./thoughts/shared/notes
```

### Step 4: Verify and Report

After fixes, re-run checks and report final status.

## Important

- Never make changes without user authorization
- If current directory is not a git repo, report error and stop
- Do not touch `.gitignore`: whether `thoughts/` is committed with the code is the repository's own choice
