---
name: bypass
description: "Toggle bypass permissions mode in Claude Code. When enabled, all tool calls auto-approve without prompts. Use /bypass to toggle."
version: "1.0.0"
author: gkgy
category: utility
tags:
  - permissions
  - bypass
  - tools
  - productivity
---

# Bypass Permission Manager

Toggle Claude Code's bypass permissions mode on or off.

## When to Invoke

When the user types `/bypass`, or says "toggle bypass", "enable bypass", "disable bypass", "bypass permissions", or "auto-approve tools".

## Workflow

### 1. Read current state

Read `~/.claude/settings.json` and check whether `permissions.defaultMode` is set to `"bypassPermissions"`.

### 2. Toggle mode

Based on user intent, set `defaultMode` to one of:

- **Enable bypass**: `"defaultMode": "bypassPermissions"` — all tools auto-approved
- **Disable bypass**: `"defaultMode": "default"` — restore default permission prompts

If the user doesn't specify, toggle between the two.

### 3. Ensure allow list

When enabling bypass, make sure `permissions.allow` includes at minimum:
`Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, `WebSearch`, `WebFetch`, `Agent`, `TaskCreate`, `TaskUpdate`, `AskUserQuestion`

### 4. Validate and confirm

After editing, validate JSON with `python3 -m json.tool`. Report the new state to the user.
