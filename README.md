# Claude Commander

A CLI tool to manage multiple Claude worktrees and prompt queues for efficient parallel development.

> **Note**: This repository contains example paths and configuration specific to the original author's setup. You'll need to update the `MOBILE_REPO` path in the script to match your environment. See the Installation section below.

## The Problem

When working on multiple tickets simultaneously across different worktrees, you need to:
- Track which ticket is being worked on in which worktree
- Write high-quality prompts upfront during focused time
- Quickly assign prompts to available worktrees
- Monitor progress across all active work
- Manage a queue of pending work

Claude Commander solves this by providing a centralized command-line interface for managing your Claude workflow.

## Installation

1. Clone or ensure the repository exists at `~/Code/claude-commander`

2. **Configure the repository path**: Edit the `claude-commander` script and update the `MOBILE_REPO` path (line 18) to point to your git repository with worktrees:

```python
# Configuration
MOBILE_REPO = Path("/path/to/your/repo")  # Update this!
```

3. Create a symlink to make `claude-commander` available globally:

```bash
# Option 1: If you have ~/bin in your PATH
mkdir -p ~/bin
ln -s ~/Code/claude-commander/claude-commander ~/bin/claude-commander

# Option 2: If you use /usr/local/bin
sudo ln -s ~/Code/claude-commander/claude-commander /usr/local/bin/claude-commander

# Option 3: Add to PATH (add to your ~/.zshrc or ~/.bashrc)
export PATH="$HOME/Code/claude-commander:$PATH"
```

4. Verify installation:

```bash
claude-commander --help
```

## Usage

### View Status

See all worktrees, their assigned tickets, and your prompt queue:

```bash
claude-commander status
```

Output:
```
=== Worktree Status ===

[droid_main]
  Path:   /Users/phil/Code/wt/android/droid_main
  Branch: phil/hsd-15001
  Ticket: HSD-15001
  Status: 5 file(s) changed

[droid_secondary]
  Path:   /Users/phil/Code/wt/android/droid_secondary
  Branch: fix/preserve-library-tab
  Ticket: (none)
  Status: Clean

=== Prompt Queue ===
  Pending:   7 ticket(s)
  Active:    2 ticket(s)
  Completed: 1 ticket(s)
```

### Assign a Ticket to a Worktree

Assign a ticket from your pending queue to an available worktree:

```bash
claude-commander assign droid_main HSD-12345
```

This will:
1. Mark the worktree as working on that ticket (`.ticket` file)
2. Copy the prompt to the worktree (`.claude-prompt.md`)
3. Move the prompt from `pending/` to `active/`
4. Tell you how to start Claude

You can use short names for worktrees:
- `droid_main`, `droid_secondary`, `droid_third`
- `new-tree`, `research`, `secondary`

### Submit Prompt to Claude

Start Claude with the assigned prompt:

```bash
claude-commander submit droid_main
```

This will:
1. Change to the worktree directory
2. Pipe the prompt to `claude chat`
3. Start an interactive Claude session

### Mark Ticket as Complete

When Claude finishes or you want to review the work:

```bash
claude-commander complete droid_main
```

This will:
1. Move the prompt from `active/` to `completed/`
2. Clear the ticket assignment from the worktree
3. Make the worktree ready for a new ticket

## Workflow

### 1. Morning Batch (Focus Time)

Write prompts for multiple tickets and save them in `~/Code/claude-commander/prompts/pending/`:

```bash
# Create prompts (use your preferred editor)
# Save as: ~/Code/claude-commander/prompts/pending/HSD-12345.md
# Save as: ~/Code/claude-commander/prompts/pending/HSD-12346.md
# etc...
```

**Tip**: Use a prompt template to ensure consistency:

```markdown
# [TICKET-ID] [Title]

## Context
- Current behavior: ...
- Expected behavior: ...
- Related files: ...

## Requirements
1. ...
2. ...

## Acceptance Criteria
- [ ] ...
- [ ] ...

## Notes
- Platform: iOS/Android/Both
- Tests required: Yes/No
- Breaking changes: Yes/No
```

### 2. Assign Work to Worktrees

```bash
# Check what's available
claude-commander status

# Assign tickets
claude-commander assign droid_main HSD-12345
claude-commander assign droid_secondary HSD-12346
claude-commander assign new-tree HSD-12347
```

### 3. Start Claude Sessions

```bash
# Start each Claude session
claude-commander submit droid_main
claude-commander submit droid_secondary
claude-commander submit new-tree
```

### 4. Periodic Check-ins

Between meetings, check on progress:

```bash
claude-commander status
```

If a worktree is done:

```bash
# Review the changes in that worktree
cd /Users/phil/Code/wt/android/droid_main
git diff
# Test, commit, create PR, etc.

# Mark as complete
claude-commander complete droid_main

# Assign next ticket
claude-commander assign droid_main HSD-12348
claude-commander submit droid_main
```

### 5. End of Day

```bash
# Check final status
claude-commander status

# Review completed work
cd ~/Code/claude-commander/prompts/completed
ls *.md
```

## Directory Structure

```
~/Code/claude-commander/
├── claude-commander           # Main executable
├── README.md                  # This file
├── QUICKSTART.md              # 5-minute getting started guide
├── .gitignore                 # Ignores actual prompt files (*.md)
└── prompts/
    ├── README.md              # Prompt template and tips
    ├── pending/              # Prompts ready to be assigned
    │   ├── .gitkeep          # (keeps directory in git)
    │   ├── HSD-12345.md      # (ignored by git)
    │   └── HSD-12346.md      # (ignored by git)
    ├── active/               # Currently being worked on
    │   ├── .gitkeep          # (keeps directory in git)
    │   └── HSD-12347.md      # (ignored by git)
    └── completed/            # Done, ready for review
        ├── .gitkeep          # (keeps directory in git)
        └── HSD-12348.md      # (ignored by git)
```

**Note:** All prompt `.md` files are ignored by git (except `prompts/README.md`). This keeps your private tickets and work details out of version control.

## Tips

1. **Write better prompts** - The better your upfront prompt, the less iteration needed
2. **Start with 3-5 tickets** - Don't queue up too many until you dial in your process
3. **Quick wins first** - Assign well-defined tickets to Claude, complex ones to yourself
4. **Check between meetings** - Quick status checks to unblock or reassign work
5. **Review before marking complete** - Always review and test Claude's work before creating PRs

## Troubleshooting

### Command not found

Make sure the symlink is created and in your PATH:

```bash
which claude-commander
# Should show: /Users/phil/bin/claude-commander (or wherever you symlinked it)

# If not found, check your PATH:
echo $PATH

# Add to PATH if needed (in ~/.zshrc or ~/.bashrc):
export PATH="$HOME/bin:$PATH"
```

### Worktree not found

Use `claude-commander status` to see available worktrees. Use the name shown in brackets.

### No prompt found

Make sure you've created the prompt file in `~/Code/claude-commander/prompts/pending/TICKET-ID.md`

## Future Enhancements

- Support for multiple repos
- Configuration file for custom worktree locations
- Auto-create worktrees on demand
- Integration with Jira for fetching ticket details
- Summary reports (time spent, completion rates)
- Template management for prompts

## Contributing

This is a personal tool, but feel free to fork and adapt for your own workflow!
