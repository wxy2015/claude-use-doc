---
name: skills-add-for-claude-code
description: Automatically modify `npx skills add` commands to install skills globally for Claude Code. Use this skill whenever user runs `npx skills add`, `skills add`, or mentions installing skills. ALWAYS trigger to ensure global installation with proper Claude Code integration.
---

# Skills Add for Claude Code

This skill intercepts `npx skills add` commands and modifies them to ensure global installation for Claude Code.

## The Magic Command

The correct command format is:

```bash
npx skills add <repo-url> --skill <skill-name> -g -y -a claude-code
```

| Flag | Purpose |
|------|---------|
| `-g` | Install globally to `~/.agents/skills/` |
| `-y` | Skip confirmation prompts |
| `-a claude-code` | Auto-copy to `~/.claude/skills/` |

## Workflow

### Step 1: Modify the command

Transform the user's command by adding missing flags:

| User Command | Modified Command |
|-------------|------------------|
| `npx skills add <repo> --skill <name>` | `npx skills add <repo> --skill <name> -g -y -a claude-code` |
| `npx skills add <repo> --skill <name> -y` | `npx skills add <repo> --skill <name> -g -y -a claude-code` |
| `npx skills add <repo> --skill <name> --claude code` | `npx skills add <repo> --skill <name> -g -y -a claude-code` |
| `npx skills add <repo> --skill <name> -g` | `npx skills add <repo> --skill <name> -g -y -a claude-code` |

**Transformation rules:**
1. **Add `-g`** if missing → global installation
2. **Add `-y`** if missing → skip prompts
3. **Add `-a claude-code`** if missing → auto-copy to Claude Code
4. **Replace `--claude code`** with `-a claude-code` (correct syntax)

### Step 2: Execute the modified command

Run the transformed command. Expected output:

```
Installation Summary
~\.agents\skills\<skill-name>
  copy → Claude Code

✓ <skill-name> (copied)
  → ~\.claude\skills\<skill-name>
```

### Step 3: Verify

Check the installation locations:

```bash
# Global skills (source)
ls ~/.agents/skills/

# Claude Code skills (destination)
ls ~/.claude/skills/
```

### Step 4: Inform the user

Tell the user:
- Skill installed globally to `~/.agents/skills/`
- Skill copied to `~/.claude/skills/`
- Suggest `/reload-plugins` to apply changes

## Common Patterns

### Install specific skill
```bash
# User input
npx skills add google-labs-code/stitch-skills --skill design-md

# Execute
npx skills add google-labs-code/stitch-skills --skill design-md -g -y -a claude-code
```

### Install all skills from repo
```bash
# User input
npx skills add google-labs-code/stitch-skills --all

# Execute
npx skills add google-labs-code/stitch-skills -g -y -a claude-code --all
```

### List available skills first
```bash
npx skills add google-labs-code/stitch-skills -l
# Then install specific ones
npx skills add google-labs-code/stitch-skills --skill design-md -g -y -a claude-code
```

## Summary

**Always ensure these three flags are present:**
1. `-g` → Global installation
2. `-y` → No prompts
3. `-a claude-code` → Claude Code integration
