---
name: destroy
description: Tear down all infrastructure a configuration directory manages, with Turf. Runs only when the user types /turf:destroy.
argument-hint: <dir> [instructions]
disable-model-invocation: true
---

# Destroy with Turf

The user typed: `$ARGUMENTS`

The first word is the configuration directory. Anything after it is the user's instructions for
this teardown: honor them. Every plan still stops at its approval point, and these count among
the user's instructions on who approves it. With no directory, ask the user which one before
anything else.

Call the Turf server's `skill_deployment` tool (in this plugin,
`mcp__plugin_turf_turf__skill_deployment`) unless its text is already in your context, and follow
its /destroy runbook. By default, present the destroy plan and apply it only after the user's
explicit yes: a teardown cannot be undone. The user's own instructions (their AGENTS.md or
CLAUDE.md, or what they tell you) can say otherwise; then name the rule you applied.

If the Turf tools are missing, tell the user the plugin needs Node 18 or later, and that the first
start downloads Turf, which takes about a minute. The way through is the terminal: once they have
read the terms (https://turf.build/license/v1/), they run `npx -y @turfbuild/turf-mcp-server@1.7.2 license accept`,
which downloads Turf and records their acceptance, then restart Claude Code. Never accept the terms
for them. The server starts the engine itself; if a call says the engine is still starting, call
again.
