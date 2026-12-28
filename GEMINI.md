# Turf

The `turf` MCP server connects you to Turf, a self-hosted, autonomous
infrastructure-as-code tool, built on OpenTofu. A configuration is a directory of
ordinary `.tf` files; Turf plans and applies it through the Turf engine.

Before you plan, apply or destroy anything, or answer a question about a plan, call the
server's `skill_deployment` tool and follow it. Call `skill_authoring` before you write
or change a `.tf` or `*.turf.hcl` file, and `skill_guide` for use-case walkthroughs.
These are MCP tools with no arguments, not Gemini skills.

By default, apply a low-risk plan yourself only as the server's instructions define it, and show
the user every other plan, always a destroy plan, calling `apply` only after they answer yes. The
user's own instructions (their context files, or what they tell you) override these defaults;
name the rule you applied. Destroy only on the user's explicit words.

The server starts the Turf engine when a tool first needs it. If a call says the engine
is still starting, call again. If a call returns the license notice, show it to the user:
accepting the terms is theirs to do. Docs: https://turf.build/docs/
