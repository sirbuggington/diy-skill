---
name: diy
description: /diy — manage the always-on autonomy rule. Pushes Claude to use available tools to resolve questions and sub-steps instead of asking you to check things or pasting content into chat. Switches the hook on/off, toggles debug logging, or shows status. While on, every non-trivial prompt gets a Tier A / Tier B safety reminder so Claude defaults to action with appropriate confirmation gates. Equivalent to typing /diy <subcommand>. Read-only when called with no args, `status`, or `help`.
argument-hint: [on | off | status | debug | help]
---

This is a wrapper that delegates to the main /diy skill.

When invoked with /diy <args>, treat the invocation as if the user typed
/diy <args> and follow the rules in ~/.claude/skills/diy/SKILL.md exactly.
Same mode-file format, same slash-command grammar, same fail-open behavior.

If the main /diy skill is not installed at ~/.claude/skills/diy/, abort with:

    /diy wrapper requires the diy skill at ~/.claude/skills/diy/.
    The skill ships with the hook at ~/.claude/hooks/diy-route.py and the
    mode file at ~/.claude/diy-mode.json. Install via the skill's install.py.
