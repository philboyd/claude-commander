# Quick Start Guide

## Installation

```bash
# The symlink is already created at ~/bin/claude-commander
# Verify it works:
claude-commander --help
```

If the command isn't found, add `~/bin` to your PATH:
```bash
# Add to ~/.zshrc or ~/.bashrc
export PATH="$HOME/bin:$PATH"
```

## 5-Minute Demo

### 1. Check your current worktrees
```bash
claude-commander status
```

You'll see all your worktrees, what they're working on, and your prompt queue.

### 2. Create a prompt

Create a new file in `~/Code/claude-commander/prompts/pending/HSD-XXXXX.md`:

```bash
cd ~/Code/claude-commander/prompts/pending
nano HSD-12345.md  # or use your preferred editor
```

Use the template from `prompts/README.md` or copy the example.

### 3. Assign the ticket to a worktree

```bash
claude-commander assign droid_main HSD-12345
```

This will:
- Copy the prompt to the worktree
- Mark it as "in progress"
- Tell you how to start Claude

### 4. Start Claude

```bash
claude-commander submit droid_main
```

This will cd to the worktree and start Claude with your prompt.

### 5. When Claude is done

Review the changes, test them, then:

```bash
claude-commander complete droid_main
```

This marks the ticket as done and frees up the worktree for the next task.

## Typical Morning Workflow

```bash
# 1. Check status
claude-commander status

# 2. Write 5-10 prompts in ~/Code/claude-commander/prompts/pending/
#    (Do this during focused time when you're thinking clearly)

# 3. Assign work to your worktrees
claude-commander assign droid_main HSD-12345
claude-commander assign droid_secondary HSD-12346
claude-commander assign new-tree HSD-12347

# 4. Start Claude in each
claude-commander submit droid_main
# Review the prompt, let Claude work, then exit
# Repeat for other worktrees

# 5. Between meetings, check in
claude-commander status

# 6. If a worktree is done:
cd /Users/phil/Code/wt/android/droid_main
# Review changes, test, commit, create PR
claude-commander complete droid_main

# 7. Assign next ticket
claude-commander assign droid_main HSD-12348
claude-commander submit droid_main
```

## Available Commands

```bash
claude-commander status              # Show all worktrees and queue
claude-commander assign <wt> <ticket> # Assign ticket to worktree
claude-commander submit <wt>          # Start Claude with the prompt
claude-commander complete <wt>        # Mark ticket as done
```

Each command supports `--help`:
```bash
claude-commander assign --help
```

## Your Worktrees

Based on `git worktree list`:

**Android:**
- `droid_main` - /Users/phil/Code/wt/android/droid_main
- `droid_secondary` - /Users/phil/Code/wt/android/droid_secondary
- `droid_third` - /Users/phil/Code/wt/android/droid_third

**iOS:**
- `new-tree` - /Users/phil/Code/wt/ios/new-tree
- `research` - /Users/phil/Code/wt/ios/research
- `secondary` - /Users/phil/Code/wt/ios/secondary

**Main:**
- `mobile` - /Users/phil/Code/mobile (your main repo)

## Tips

1. **Write prompts in batches** - Stay in "spec mode" for an hour
2. **Be specific in prompts** - The better the prompt, the less iteration
3. **Start with 3-5 tickets** - Don't queue up 10 until you dial in the process
4. **Check between meetings** - Quick `status` checks to unblock work
5. **Review before marking complete** - Always test Claude's work first

## Prompt Location

All prompts are stored in: `~/Code/claude-commander/prompts/`

- `pending/` - Ready to be assigned
- `active/` - Currently being worked on
- `completed/` - Done, ready for cleanup

## Next Steps

1. Write your first real prompt in `prompts/pending/`
2. Assign it to a worktree: `claude-commander assign droid_main HSD-XXXXX`
3. Start Claude: `claude-commander submit droid_main`
4. Let Claude work while you do other things
5. Come back, review, complete: `claude-commander complete droid_main`

Enjoy your new parallel Claude workflow!
