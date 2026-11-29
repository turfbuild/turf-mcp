---
name: guide
description: A hands-on walkthrough of Turf on real examples, one use case at a time. Runs only when the user types /turf:guide.
argument-hint: "[topic]"
disable-model-invocation: true
---

# Turf guide

Topic the user asked for, if any: `$ARGUMENTS`

Call the Turf server's `skill_deployment` tool, then its `skill_guide` tool (in this plugin,
`mcp__plugin_turf_turf__skill_deployment` and `mcp__plugin_turf_turf__skill_guide`). The guide hub
holds the menu of journeys, the tone and the ground rules: follow it exactly. With a topic, map it
to the best-fitting journey in the hub's menu; with none, offer the menu.

If the Turf tools are missing, tell the user the plugin needs Node 18 or later, and that the first
start downloads Turf, which takes about a minute. The way through is the terminal: once they have
read the terms (https://turf.build/license/v1/), they run `npx -y @turfbuild/turf-mcp-server@1.5.1 license accept`,
which downloads Turf and records their acceptance, then restart Claude Code. Never accept the terms
for them. The server starts the engine itself; if a call says the engine is still starting, call
again.
