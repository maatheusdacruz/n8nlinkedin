# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an n8n + LinkedIn automation project, developed with AI assistance. The goal is maintainable, well-documented, and evolvable code.

## Mandatory Rules

### Keep these files updated at all times:
- **`README.md`** — must reflect the current state of the project: description, usage, examples, architecture changes, setup instructions.
- **`requires.md`** — must list all dependencies, external services, tools, versions, and technical requirements needed to run the project.

Update both files after any relevant change.

## Expected Project Structure

```
/src       # source code
/docs      # architecture docs, flow explanations, integration notes
/tests     # tests
README.md
requires.md
context.md
CLAUDE.md
```

Create new folders in an organized manner when needed.

## Working Principles

- Understand the problem before modifying code.
- Make minimal necessary changes; avoid breaking existing functionality.
- Prefer simple, readable code over clever abstractions.
- Comment complex parts; keep functions small with clear variable names.
- Create extra documentation in `/docs` when there are complex architectures, flows, or external integrations.
- If something is unclear, document assumptions in README rather than removing code without understanding impact.

## Before Finishing Any Change

Check:
1. Does `README.md` need updating?
2. Does `requires.md` need updating?
3. Is the code still working?
4. Is the project structure still organized?
