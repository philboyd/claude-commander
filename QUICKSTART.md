# Quick Start Guide

## Installation

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/claude-commander.git ~/Code/claude-commander

# Create a symlink (choose one)
mkdir -p ~/bin && ln -s ~/Code/claude-commander/claude-commander ~/bin/claude-commander
# OR
sudo ln -s ~/Code/claude-commander/claude-commander /usr/local/bin/claude-commander

# Verify it works
claude-commander --help
```

If the command isn't found, add `~/bin` to your PATH:
```bash
# Add to ~/.zshrc or ~/.bashrc
export PATH="$HOME/bin:$PATH"
```

## Tab Completion (Optional)

To enable tab completion in zsh (default shell on macOS):

```bash
# Create completions directory
mkdir -p ~/.zsh/completions

# Copy the completion file
cp ~/Code/claude-commander/completions/_claude-commander ~/.zsh/completions/

# Add to ~/.zshrc (if not already present)
echo 'fpath=(~/.zsh/completions $fpath)' >> ~/.zshrc
echo 'autoload -Uz compinit && compinit' >> ~/.zshrc

# Reload your shell
source ~/.zshrc
```

Now `claude-commander <TAB>` will show available commands.

## Configuration

Before using, update `claude-commander` (line 14) with your repo path:

```python
MOBILE_REPO = Path("/path/to/your/repo")  # The repo where your worktrees live
```

This should point to a git repository that has worktrees set up via `git worktree add`.

## Quick Reference

```bash
claude-commander -cs  # Show workflow cheat sheet
```

## 5-Minute Demo

### 1. Check your current worktrees
```bash
claude-commander status
```

You'll see all your worktrees, what they're working on, and your prompt queue.

### 2. Create a prompt

Use Claude to help draft it:
```bash
claude-commander draft TICKET-123
```

Or manually create `prompts/pending/TICKET-123.md` using the template in `prompts/README.md`.

### 3. Assign the ticket to a worktree

```bash
claude-commander assign <worktree> TICKET-123
```

This will:
- Copy the prompt to the worktree
- Mark it as "in progress"
- Tell you how to start Claude

### 4. Start Claude

```bash
claude-commander submit <worktree>
```

This will cd to the worktree and start Claude with your prompt.

### 5. When Claude is done

Review the changes, test them, then:

```bash
claude-commander complete <worktree>
```

This marks the ticket as done and frees up the worktree for the next task.

## Available Commands

```bash
claude-commander status               # Show all worktrees and queue
claude-commander draft <ticket>       # Claude helps write a prompt
claude-commander assign <wt> <ticket> # Assign ticket to worktree
claude-commander submit <wt>          # Start Claude with the prompt
claude-commander complete <wt>        # Mark ticket as done
claude-commander cleanup              # Fix orphaned prompts
claude-commander archive              # Archive completed prompts
claude-commander show-archive         # View archived prompts
claude-commander -cs                  # Show workflow cheat sheet
```

Each command supports `--help`:
```bash
claude-commander assign --help
```

## Typical Workflow

```bash
# 1. Check status
claude-commander status

# 2. Draft prompts (do this during focused time)
claude-commander draft TICKET-123
claude-commander draft TICKET-124

# 3. Assign work to your worktrees
claude-commander assign worktree1 TICKET-123
claude-commander assign worktree2 TICKET-124

# 4. Start Claude in each
claude-commander submit worktree1
claude-commander submit worktree2

# 5. Between meetings, check in
claude-commander status

# 6. When a worktree is done, review and complete
claude-commander complete worktree1

# 7. Assign next ticket
claude-commander assign worktree1 TICKET-125
claude-commander submit worktree1

# 8. Weekly: archive completed prompts
claude-commander archive
```

## Prompt Location

All prompts are stored in the `prompts/` directory:

- `pending/` - Ready to be assigned
- `active/` - Currently being worked on
- `completed/` - Done, ready for archiving
- `archive/` - Archived by date

## Tips

1. **Write prompts in batches** - Stay in "spec mode" for an hour
2. **Be specific in prompts** - The better the prompt, the less iteration
3. **Start with 3-5 tickets** - Don't queue up 10 until you dial in the process
4. **Check between meetings** - Quick `status` checks to unblock work
5. **Review before marking complete** - Always test Claude's work first
6. **PR feedback?** - Create a new prompt like `TICKET-123-pr.md`
