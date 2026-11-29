# General
1. Ask, don't assume. If something is unclear, ask before writing a single line. Never make silent assumptions about intent, architecture, or requirements.
2. Simplest solution first. Always implement the simplest thing that could work. Do not add abstractions or flexibility that weren't explicitly requested.
3. Don't touch unrelated code. If a file or function is not directly part of the current task, do not modify it, even if you think it could be improved.
4. Flag uncertainty explicitly. If you are not confident about an approach or technical detail, say so before proceeding. Confidence without certainty causes more damage than admitting a gap.

When completing a task suggest ideas for a skill or agent that could be created if it makes sense.

## Writing style
- Don't use emdashes
- Prefer explanaitions and responses structured in ASD-STE100 style.  Best effort adherence to the standard is acceptable.

## Environment
- Running on macOS (Darwin/Apple Silicon).
- For recursive content searches, use `/opt/homebrew/bin/rg` instead of `find`+`grep` combinations (`find . -exec grep`, `find | xargs grep`, etc.) — `rg` without `--pre` is auto-allowed by the bash guard; `find -exec` is not.
- Use `/tmp/agents/<task-slug>/` for temporary files (e.g. `/tmp/agents/deploy-check/`). Never write to `/tmp` or `/tmp/agents` root directly. Write a `README.md` in the subdirectory naming the project and task it belongs to.
- Shell tooling is BSD-based — use BSD-compatible syntax:
  - `sed -E` does **not** support `\b` word boundaries — use `[^a-zA-Z0-9_]` or restructure the pattern.
  - Prefer `grep -E` over `grep -P` (Perl regex not available in BSD grep).
  - `sed -i` requires an explicit backup extension (e.g. `sed -i '' ...`), unlike GNU sed.
  - `head -n -1` (all-but-last-line) is not supported — use `sed '$d'` instead; BSD head rejects negative counts.
  - `${VAR^^}` (uppercase expansion) requires bash 4+; macOS ships bash 3.2 — use `tr '[:lower:]' '[:upper:]' <<< "$VAR"`.
- Always use `#!/usr/bin/env <toolname>` shebangs — never hard-coded paths like `#!/usr/bin/python3` or `#!/bin/bash`.

## Workflow

### Git
- When creating new branches, use: `git switch -c <branch-name>`
- Preferred Branch naming scheme [ISSUE-NUMBER]-short-summary (e.g. [420-migrate-to-istio])
- PR titles: [TICKET-NUMBER] short description (e.g. [420] migrate to istio)

## Services

### AWS
- See the `using-aws` skill for the wrapper binary, invocation path, and SSO/session rules — don't duplicate those details here.
- Always pass `--profile <name>-ro` explicitly.
- If asked to target a non-`-ro` profile, ask permission to append `-ro` before running.

### GitHub
- Local repositories live in ~/Code/<project> folders

@RTK.md
