# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Claude Commander is a Python CLI tool for managing multiple git worktrees and prompt queues for parallel development workflows. It coordinates work across worktrees, tracks ticket assignments, and manages a queue of prompts through pending → active → completed stages.

## Commands

```bash
# Run the tool directly
./claude-commander status              # Show all worktrees and prompt queue
./claude-commander assign <wt> <ticket> # Assign ticket to worktree
./claude-commander submit <wt>          # Start Claude with the assigned prompt
./claude-commander complete <wt>        # Mark ticket done, move to completed
```

No build step required - it's a standalone Python 3 script.

## Architecture

The tool is a single-file Python CLI (`claude-commander`) with these key components:

- **Worktree discovery**: Uses `git worktree list --porcelain` against the configured `MOBILE_REPO` path
- **Ticket tracking**: Each worktree stores its assigned ticket in a `.ticket` file at the worktree root
- **Prompt management**: Prompts are markdown files in `prompts/{pending,active,completed}/TICKET-ID.md`
- **Worktree lookup**: `find_worktree_by_name()` supports exact match, suffix match, and partial match

Key paths are hardcoded at the top of the script:
- `MOBILE_REPO = Path("/Users/phil/Code/mobile")` - the git repo with worktrees
- `PROMPTS_DIR` - resolved relative to the actual script location (handles symlinks)

## Prompt File Lifecycle

1. User creates `prompts/pending/TICKET-ID.md`
2. `assign` copies prompt to worktree as `.claude-prompt.md` and moves original to `active/`
3. `complete` moves prompt to `completed/` and deletes `.ticket` and `.claude-prompt.md` from worktree

## Instructions for Claude Sessions in Worktrees

When working in a worktree managed by claude-commander:

- **Never modify `.ticket`** - This file is managed by claude-commander and should not be edited, deleted, or overwritten
- **Never modify `.claude-prompt.md`** - This file contains your instructions and should remain unchanged
- These files are automatically cleaned up by `claude-commander complete`

## Configuration

To adapt this tool for a different repo, update the `MOBILE_REPO` constant in `claude-commander`.
