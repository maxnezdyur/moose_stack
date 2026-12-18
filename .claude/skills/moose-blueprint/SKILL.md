---
name: moose-blueprint
description: Turns a feature idea into specs/blueprint.md for /moose-build plus a review page, specs/blueprint.html, where every decision is a question on the claim it changes. Runs as the moose-blueprinter agent (Fable, high), which asks the owner every question in the claude-gui question pane. Unattended with --unattended: settles every fork with a defensible default and never blocks, so the user answers on the page later and pastes the response back. With --auto: unattended, then ticks every decision and approves its own plan as "auto". Shows the page in claude-gui's Pages. Scouts moose, blackbear and isopod with moose-scout agents either way. Use for "/moose-blueprint <idea>", "plan this MOOSE feature", "write a blueprint", "spec this kernel, material, or postprocessor", and "/moose-blueprint <pasted Respond output>" to apply the user's answers. Also use when the owner's message is `Blueprint approved.` or starts with `# Re:` (claude-gui's Blueprint tab sends these).
argument-hint: "[--auto|--unattended|--interactive] <feature idea> | <pasted '# Re:' response> | restart <feature idea>"
---

# /moose-blueprint

This skill is the entry point only. The procedure lives in the `moose-blueprint-procedure` skill,
which the `moose-blueprinter` agent preloads; its `references/` and `runtime/` stay in this
folder, where the render hook and the pack script find them.

1. The text to pass is `$ARGUMENTS`, or, when this skill was triggered by the owner's message
   (`Blueprint approved.`, or a `# Re:` paste from the Blueprint tab), that message verbatim.
2. If a `moose-blueprinter` agent this session started is still running, send it the text with
   `SendMessage` (load it with ToolSearch `select:SendMessage`) and stop; it carries on with it.
3. Otherwise start one agent: `subagent_type: "moose-blueprinter"`, with no `model` or `effort`
   (its frontmatter sets Fable, high). Its prompt is the current directory's absolute path on one
   line, then the text verbatim, flags included (`--auto`, `--unattended`, `--interactive`,
   `restart`).
4. Do no planning, scouting or asking yourself. The agent asks the owner in the question pane; do
   not answer its questions and do not relay them.
5. When it reports, print the report as it is. For `--auto`, its last line is the `AUTO_APPROVED`
   or `BLOCKED(...)` line; keep it last.
6. If the agent type is unknown, this worktree's `.claude/` predates the agent. Copy the canonical
   files in (`cp ~/projects/moose_stack/.claude/agents/moose-blueprinter.md <worktree-root>/.claude/agents/`
   and `cp -R ~/projects/moose_stack/.claude/skills/moose-blueprint-procedure <worktree-root>/.claude/skills/`),
   say that a new session in this worktree picks them up, and stop. Do not run the procedure in
   this session.
