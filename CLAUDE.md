# CLAUDE.md

## CI/CD Context

When running in GitHub Actions:
- Never run destructive commands
- Always create a new branch for changes, never commit directly to main
- Format PR comments using GitHub-flavoured Markdown
- Include file paths as clickable links in review comments
- Do not install new dependencies unless explicitly asked
- Time-box analysis to the changed files only
- Never include secrets, API keys, or sensitive configuration values in output

## Project Overview

This repository contains Claude Code GitHub Actions workflow recipes for CI/CD automation.

## Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `claude-pr-review.yml` | PR opened/updated | Automated code review |
| `claude-issue-to-pr.yml` | Issue comment with `@claude` | Issue-to-PR automation |
| `claude-docs-update.yml` | Push to main (src/ paths) | Documentation updates |
| `claude-test-generation.yml` | PR opened | Test generation |
| `claude-release-notes.yml` | Release created | Release notes generation |

## Required Secrets

- `ANTHROPIC_API_KEY` — Anthropic API key for Claude Code Action
