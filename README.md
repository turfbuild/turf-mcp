# Turf plugin

Turf™ is a self-hosted, autonomous infrastructure-as-code tool, built on OpenTofu®. This
repository is the Turf plugin for Claude Code and other agents: it connects your agent to the Turf
Model Context Protocol® (MCP) server, so your agent plans, applies and destroys your
Terraform®-compatible configurations. By default your agent applies a low-risk plan itself and asks
you before any other plan or a destroy, and your own instructions can change that:
[Who approves a plan](#who-approves-a-plan).

The plugin is configuration only. It runs Turf's MCP server through npx, which downloads it at the
first start, and the server starts the Turf engine on your machine when a tool first needs it.

## Before you install

The plugin needs Node 18 or later, on macOS or Linux (arm64 or x64), and nothing else.

The first start downloads Turf, which takes about a minute, so let it happen in your terminal:
run the accept line in [Accept the license](#accept-the-license) before you install the plugin.
Later starts take several seconds. The engine keeps running when
Claude Code quits, so a rollout keeps going after the conversation that started it ends.

In Claude Code, Turf runs on your Claude subscription. No model API key is needed.

The `turf` CLI is not part of the plugin. It comes with Homebrew or the install script, and
shares the engine and the license acceptance in `~/.turf` with the plugin:
[Install locally](https://turf.build/docs/start/install/).

## Accept the license

Turf is proprietary software under the
[Turf Community Edition License 1.0](https://turf.build/license/v1/): free for individuals,
education and small businesses within the Community limits; government and larger organizations
need a [commercial license](https://turf.build/licensing/). No Turf tool does any work until you
accept the terms. Read them, then, once on this machine:

```sh
npx -y @turfbuild/turf-mcp-server@1.8.0 license accept
```

That records your acceptance in `~/.turf/license.json`, which the server and the engine read; no
restart is needed. It also downloads Turf, the same version the plugin runs (`1.8.0`), so the minute
passes here, in the terminal, and not inside Claude Code. Or set `TURF_ACCEPT_EULA=yes` yourself in the `env` of the Turf
server's entry in your client's configuration: setting it accepts the terms. The plugin's own
manifests carry no acceptance. Until you accept, the server lists its tools but every call
returns the license notice. Every way to accept:
[Accept the license](https://turf.build/docs/start/install/#accept-the-license).

## Install the plugin

From your shell:

```sh
claude plugin marketplace add turfbuild/turf-mcp
claude plugin install turf@turfbuild
```

Or inside a Claude Code session: `/plugin marketplace add turfbuild/turf-mcp`, then
`/plugin install turf@turfbuild`. Restart Claude Code, then run `/mcp` and look for
`plugin:turf:turf`.

Already registered `turf-mcp-server` with `npx add-mcp` or `claude mcp add`? Remove that entry so
Claude Code runs one Turf server, not two:

```sh
claude mcp remove turf
```

## What you get

- **The Turf tools.** `init`, `open`, `up`, `plan`, `apply`, `destroy`, `show`, `output` and the
  rest, with the server's instructions and its skills, so Claude knows the plan and approval loop
  and the safety rules before its first call.
- **Three commands.**
  - `/turf:guide [topic]`: a hands-on walkthrough of Turf on real examples.
  - `/turf:up <dir> [instructions]`: deploy or update the configuration in `<dir>`.
  - `/turf:destroy <dir> [instructions]`: tear down what `<dir>` manages, after you approve the
    plan.

The server's own prompts also appear in the `/` menu as `/plugin:turf:turf:guide`,
`/plugin:turf:turf:up` and `/plugin:turf:turf:destroy`. The `/turf:` commands do the same work and
take free-form instructions after the directory.

## Who approves a plan

Every plan stops before anything applies, and calling `apply` with the plan's digest applies that
plan and no other.

These are Turf's defaults:

- **Claude applies a low-risk plan itself** and tells you what it applied. Low-risk means creates
  and in-place updates only: nothing replaced, nothing that holds data or state deleted, no IAM or
  network-exposure change, and no warning Claude cannot explain.
- **Every other plan, and always a destroy plan, needs your yes.** Claude shows you the plan, asks,
  and calls `apply` only after you answer yes.

**Your instructions decide over the defaults,** stricter or looser: a rule in your project's
`AGENTS.md` or `CLAUDE.md` (Claude Code reads `AGENTS.md` when there is no `CLAUDE.md`), or what
you tell Claude. For example, "ask me about every plan in `prod/`", or "replaces in `staging` need
no yes". When Claude applies a plan without asking, it names the rule that allowed it.

For a prompt from Claude Code itself before every `apply` call, put `mcp__plugin_turf_turf__apply`
in your `permissions.ask` rules; an organization can set the same rule in its managed settings.

[Approval](https://turf.build/docs/concepts/approval/) in the docs has the rest.

## What the plugin runs

The plugin runs one local command, `npx -y @turfbuild/turf-mcp-server@1.8.0`, which Claude Code starts
as an MCP server. npx downloads the server from the npm registry at the first start (about 180 MB,
about 550 MB unpacked). The plugin pins the server's version: each Turf release comes with a plugin
release that moves the pin, and Claude Code picks it up when the plugin updates.
The plugin contains no code of its own and sends nothing anywhere. The server reads the OpenTofu
registry (`registry.opentofu.org`, `api.opentofu.org`) to look up providers. Plans and applies run
in the Turf engine, which the server starts when a tool first needs it. Providers run there and
find credentials in their usual files (the default AWS profile, `~/.kube/config`); a variable one
needs reaches them when you name it in `TURF_PROVIDER_ENV`, beside the variable, in the `env` of
the Turf server's entry in your client's configuration, and they reach the APIs you configure
them for. The engine keeps those named values for the drift checks it runs between your runs, and
when you point the server at an engine on another machine (`TURF_RESTATE_URL`), they go to that
engine. The engine sends anonymous usage telemetry to `telemetry.turf.build` (the version, the
platform, counts and an anonymous installation id; never resource contents, credentials, state or
variables), and Restate's npm package, which the server depends on, reports anonymous install
analytics through Scarf (`scarf.sh`). How to turn each off:
[turf.build/telemetry](https://turf.build/telemetry/).

Two commands manage the engine:

```sh
npx -y @turfbuild/turf-mcp-server@1.8.0 engine status
npx -y @turfbuild/turf-mcp-server@1.8.0 engine stop
```

After an upgrade the engine that is running stays the old one until you stop it; the next call
starts the new one.

## Other agents

Turf works in any MCP client. This repository also carries the manifests for:

- **Gemini CLI:** `gemini extensions install https://github.com/turfbuild/turf-mcp`
- **Factory:** `droid plugin marketplace add turfbuild/turf-mcp`
- **Cursor, VS Code and GitHub Copilot, Kiro:** add this repository's GitHub URL in the agent's
  plugin manager.
- **Any other MCP client:** [Connect your agent](https://turf.build/docs/start/connect/)

Each one runs the same server through npx, so [Accept the license](#accept-the-license) above
comes first. Gemini CLI asks at install whether you accept the terms (type `yes`, or leave it
empty if you ran the accept command).

## License

The files in this repository are under the [MIT License](LICENSE).

That license covers this plugin's configuration only, not Turf itself. The Turf engine and
`turf-mcp-server` are proprietary software under the Turf Community Edition License 1.0:
[turf.build/license/v1](https://turf.build/license/v1/). Accept those terms before Turf runs
([Accept the license](#accept-the-license)). Questions: licensing@turf.build.

So the manifests' `license` field names both: `MIT AND LicenseRef-Turf-Community-1.0`.

## Links

- Docs: [turf.build/docs](https://turf.build/docs/)
- Website: [turf.build](https://turf.build)
- Examples: [github.com/turfbuild/turf-examples](https://github.com/turfbuild/turf-examples)
- Questions, ideas, show and tell: [Discord](https://turf.build/discord/)
- Community: [turf.build/community](https://turf.build/community/)
- Privacy: [turf.build/privacy](https://turf.build/privacy/)

---

Turf™ is a trademark of Turf LLC. Terraform® is a trademark of HashiCorp. OpenTofu® and
Model Context Protocol® are registered trademarks of LF Projects, LLC. All other trademarks are
the property of their respective owners. Turf is not affiliated with, endorsed by, or sponsored
by HashiCorp, IBM, LF Projects or the OpenTofu project.
