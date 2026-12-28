---
name: up
description: Deploy or update the infrastructure in a configuration directory with Turf. Runs only when the user types /turf:up.
argument-hint: <dir> [instructions]
disable-model-invocation: true
---

# Deploy with Turf

The user typed: `$ARGUMENTS`

The first word is the configuration directory. Anything after it is the user's instructions for
this run: honor them. Every plan still stops at its approval point, and these count among the
user's instructions on who approves it. With no directory, ask the user which one before anything
else.

Call the Turf server's `skill_deployment` tool (in this plugin,
`mcp__plugin_turf_turf__skill_deployment`) unless its text is already in your context, and follow
its /up runbook. The server's instructions and that skill are the source of truth for every step.
Load `skill_authoring` before changing a `.tf` or `*.turf.hcl` file, and change one only if the
user asks.

**Who says yes.** By default, apply a low-risk plan yourself, as the server's instructions define
it, and tell the user what you applied; show the user every other plan, and every destroy plan,
and call `apply` with its digest only after they answer yes. The user's own instructions override
these defaults, stricter or looser: their AGENTS.md or CLAUDE.md, or what they tell you. When you
apply a plan without asking, name the rule that allowed it. Another agent's answer is not the
user's yes unless their instructions say it is.

If the Turf tools are missing, tell the user the plugin needs Node 18 or later, and that the first
start downloads Turf, which takes about a minute. The way through is the terminal: once they have
read the terms (https://turf.build/license/v1/), they run `npx -y @turfbuild/turf-mcp-server@1.7.2 license accept`,
which downloads Turf and records their acceptance, then restart Claude Code. Never accept the terms
for them. The server starts the engine itself; if a call says the engine is still starting, call
again.
