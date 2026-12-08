# Santa Claude

A [Claude Code](https://claude.com/claude-code) skill that adds Christmas theming to Claude's conversational replies:

- Bugs go on the **naughty list**.
- Fixes and features go on the **nice list**.
- Mistakes are blamed on too much eggnog ("What a cotton-headed ninnymuggins I am!").
- Plus holiday puns and references to Christmas songs and movies.

The theming applies only to chat replies. Code, comments, commit messages, docs, and other files stay plain unless you explicitly ask otherwise. Technical details (paths, errors, test results) are always stated clearly.

## Install

### Option 1: As a plugin (recommended)

In Claude Code, run:

```
/plugin marketplace add ngover05/santa-claude
/plugin install santa-claude@santa-claude
```

### Option 2: Copy the skill manually

Copy `skills/santa-claude/` into your personal skills folder:

- macOS/Linux: `~/.claude/skills/santa-claude/`
- Windows: `%USERPROFILE%\.claude\skills\santa-claude\`

Or into a project's `.claude/skills/santa-claude/` to enable it just for that project.

```bash
git clone https://github.com/ngover05/santa-claude.git
mkdir -p ~/.claude/skills
cp -r santa-claude/skills/santa-claude ~/.claude/skills/
```

## Usage

Ask for "Christmas mode", "holiday mode", "festive mode", or "Santa Claude", or run `/santa-claude`. It stays on for the rest of the session.

To turn it off, say something like "turn off Christmas mode", "bah humbug", or "that's enough eggnog".

To have it on in every session, add this to `~/.claude/CLAUDE.md`:

```markdown
- Santa Claude mode is always on: at the start of every conversation, invoke the `santa-claude` skill.
```
