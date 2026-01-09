# Prompt Queue

This directory contains prompts for tickets in various stages.

## Directory Structure

- **pending/** - Prompts ready to be assigned to worktrees
- **active/** - Prompts currently being worked on by Claude
- **completed/** - Finished work, ready for review/PR creation

## Prompt Template

Save prompts as `TICKET-ID.md` (e.g., `HSD-12345.md`):

```markdown
# [TICKET-ID] [Short Title]

## Context
- Current behavior: Describe what currently happens
- Expected behavior: Describe what should happen
- Related files: List relevant files or modules
- Related tickets: Link to dependencies or related work

## Requirements
1. Specific requirement 1
2. Specific requirement 2
3. etc.

## Acceptance Criteria
- [ ] Criteria 1
- [ ] Criteria 2
- [ ] Tests pass
- [ ] No breaking changes (or document if needed)

## Technical Notes
- Platform: iOS / Android / Both
- Architecture: Any specific patterns to follow
- Edge cases: Important scenarios to handle
- Performance: Any concerns or requirements

## Testing
- Unit tests required: Yes/No
- Integration tests required: Yes/No
- Manual testing steps: List if applicable

## Notes
Any additional context, warnings, or information Claude should know.
```

## Tips for Writing Good Prompts

1. **Be specific** - Vague requirements lead to iteration
2. **Include context** - Help Claude understand the "why"
3. **List edge cases** - Don't make Claude guess
4. **Specify tests** - What needs to be tested?
5. **Reference existing patterns** - Point to similar code
6. **Set constraints** - Performance, compatibility, etc.
7. **Include success criteria** - How do you know it's done?

## Workflow

1. **Batch create prompts** in `pending/` during focused time
2. **Assign with** `claude-commander assign <worktree> <ticket-id>`
3. **Auto-moves to** `active/` when assigned
4. **Auto-moves to** `completed/` when marked complete
5. **Review and cleanup** `completed/` periodically
