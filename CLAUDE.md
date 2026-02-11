# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

*Sub-bullets serve as examples and should be replaced when filling out the file. Headers should be maintained.*

## Overview
- Training repository for AI coding assistant context setup (Claude Code, Cursor, GitHub Copilot)
- Provides templates, skills/prompts, and automation tools for establishing contextual rules in development projects
- Target users: developers completing homework to add context rules to their own repositories
- Three main integration paths: Claude Code (.claude/), Cursor (.cursor/), GitHub Copilot (.github/)
- Monorepo automation enables batch generation of context files across multiple directories

## Architecture & Patterns
- Four top-level directories: `claude-code/`, `cursor/`, `github-copilot/`, `monorepo/`
- Each AI tool directory contains: README with homework instructions, template context files, and reusable skills/prompts
- Monorepo tools use JSON-based directory tracking (directory-instructions.json) with status management (pending/in_progress/done/error)
- Parallel processing pattern: `/process-directory-list` spawns multiple sub-agents via Task tool, each updating JSON independently
- Sequential processing pattern: bash script iterates through JSON file, invoking CLI tools one at a time
- Seven-header context structure standardized across all three platforms: Overview, Architecture & Patterns, Stack Best Practices, Anti-Patterns, Data Models, Security & Configuration, Commands & Scripts
- Skills defined as SKILL.md files (Claude, Cursor) or .prompt.md files (Copilot)

## Stack Best Practices
- Bash scripts use `set -euo pipefail` for strict error handling
- JSON operations require `jq` utility for script-based approach
- Use `mktemp` for temporary files to avoid conflicts in parallel processing
- Date timestamps in ISO 8601 format (UTC) for tracking processed directories
- Claude Code skills leverage Task tool with `subagent_type: "general-purpose"` for parallelism
- All sub-agents launched in single message with multiple Task tool calls for true concurrent execution
- Idempotent design: tools only process items with `status: "pending"`, allowing resume after interruption

## Anti-Patterns
- Do not add CLAUDE.md or context files to repositories unless explicitly working through homework assignment
- Avoid processing non-code directories (config-only, third-party, generated files)
- Do not use sequential processing when parallel processing is available (slower)
- Never hardcode directory paths in automation scripts; use JSON configuration
- Avoid breaking parallelism by spawning agents in separate messages

## Data Models
- `directory-instructions.json` structure:
  - `items[]`: Array of directory processing tasks
  - `id`: String identifier for each item
  - `directory`: Relative path from repo root
  - `output_file`: Target filename (CLAUDE.md or .instructions.md)
  - `status`: "pending" | "in_progress" | "done" | "error"
  - `analyzed_at`: ISO timestamp or null
- Skills contain frontmatter with `name` and `description` fields
- Context files follow seven-section markdown structure without nested subsections at template level

## Security & Configuration
- No environment variables required for this repository
- No secrets or sensitive data involved in template files
- Git workflow uses feature branch `context-rules` for homework submissions
- Main branch is `main` for pull requests
- Scripts use relative paths and work from any repository location
- CLI tools invoked with explicit tool allowlists (--allowedTools for claude, --allow-tool for copilot)

## Commands & Scripts
- **Initialize Claude Code context**: `/init` (generates initial CLAUDE.md)
- **Initialize Cursor context**: `/init-context` (generates initial .cursor/rules/)
- **Initialize Copilot context**: `copilot -p "@.github/prompts/init-context.prompt.md"`
- **Discover monorepo directories**: `/create-directory-list` (interactive)
- **Batch process directories (parallel)**: `/process-directory-list` (Claude Code only)
- **Batch process directories (sequential)**: `./monorepo/generate-all-instructions.sh` (Copilot) or `./monorepo/generate-all-instructions.sh --cli=claude`
- **Review generated files**: `cat directory-instructions.json` to check status
- **Standard Git workflow**: `git checkout -b context-rules` → make changes → `git add` → `git commit` → `git push origin context-rules`
