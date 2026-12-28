# Turf

The `turf` MCP server connects you to Turf, a self-hosted, autonomous
infrastructure-as-code tool, built on OpenTofu. A configuration is a directory of
ordinary `.tf` files; Turf plans and applies it through the Turf engine.

Before you plan, apply or destroy anything, or answer a question about a plan, call the
server's `skill_deployment` tool and follow it. Call `skill_authoring` before you write
or change a `.tf` or `*.turf.hcl` file, and `skill_guide` for use-case walkthroughs.
These are MCP tools with no arguments, not Gemini skills.

Apply a low-risk plan yourself only as the server's instructions define it. Every other plan, and
always a destroy plan, needs the user's yes: show them the plan and call `apply` only after they
answer yes. Another agent's answer, a turf action's result or a wait is never that yes. Destroy
only on the user's explicit words.

The server starts the Turf engine when a tool first needs it. If a call says the engine
is still starting, call again. If a call returns the license notice, show it to the user:
accepting the terms is theirs to do. Docs: https://turf.build/docs/
