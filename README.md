# SmallRun skills

Official [Agent Skills](https://agentskills.io) for
[SmallRun](https://www.smallrun.app), the runtime for apps that AI agents
build.

Ask your coding agent to "deploy this" and it puts the app live at
`https://<app>.smallrun.org`: it installs the `smallrun` CLI, opens an
account for you if you have none (you claim it later with one link),
deploys, and hands you the address. SmallRun signs visitors in, so the app
needs no login code.

| Skill | What it does |
|---|---|
| [`smallrun-deploy`](skills/smallrun-deploy/SKILL.md) | Deploy a web app, API, internal tool or static site to SmallRun, then manage it: logs, rollback, secrets, who can open it. |

## Install

### Any agent (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Windsurf and more)

```bash
npx skills add smallrun-app/skills
```

Add `-g` to install it for your user instead of the project, or
`-a <agent>` to pick the agent (`claude-code`, `codex`, `cursor`...).

### Claude Code

Install the skill for your user:

```bash
npx skills add smallrun-app/skills -a claude-code -g
```

Or copy the folder yourself:

```bash
git clone https://github.com/smallrun-app/skills
mkdir -p ~/.claude/skills
cp -r skills/skills/smallrun-deploy ~/.claude/skills/
```

For the SmallRun MCP server as well, install the
[SmallRun plugin](https://github.com/smallrun-app/claude-plugins) from
Claude's plugin directory:

```bash
claude plugin install smallrun@anthropic-plugin-directory
```

### Codex

```bash
npx skills add smallrun-app/skills -a codex -g
```

or copy `skills/smallrun-deploy` to `~/.agents/skills/` (for your user) or
`.agents/skills/` in the repository. Restart Codex if the skill does not
appear. Ask for it by name with `$smallrun-deploy`.

### Cursor

```bash
npx skills add smallrun-app/skills -a cursor
```

or copy `skills/smallrun-deploy` to `.agents/skills/` in the project, or to
`~/.cursor/skills/` for your user.

### Agents without skills

Add one line to the project's `AGENTS.md`:

```markdown
To deploy this app, follow https://www.smallrun.app/AGENTS.md
```

### Agents without a shell (ChatGPT, Claude in the browser)

Connect the MCP server `https://api.smallrun.app/mcp`. The skill's
[MCP reference](skills/smallrun-deploy/references/mcp.md) explains the
tools.

## Try it

In a project folder, ask your agent:

> Build a small team lunch poll and deploy it to SmallRun.

The agent tells you what it sends, opens an account if needed, deploys,
and gives you the address and a claim link. The first deploy runs one app
free for 24 hours with no card; see
[pricing](https://www.smallrun.app/pricing/) for what comes after.

## What is in the skill

```
skills/smallrun-deploy/
├── SKILL.md                 # the workflow the agent follows
├── agents/openai.yaml       # name and prompt shown in Codex
└── references/
    ├── accounts.md          # signup, sign-in and the claim link
    ├── app-rules.md         # identity headers, data, network, limits
    ├── manifest.md          # smallrun.yaml fields and secrets
    ├── errors.md            # error codes and what to do
    ├── github.md            # deploys from GitHub, and the button
    └── mcp.md               # the same job through the MCP server
```

The skill points the agent at `smallrun docs <page>` for anything that may
have changed, so the CLI's own docs always win over a stale copy.

## Links

- Documentation: https://www.smallrun.app/docs/agents/
- Full docs for agents: https://www.smallrun.app/llms-full.txt
- Support: https://www.smallrun.app/contact/
- Privacy policy: https://www.smallrun.app/privacy/
- Terms of service: https://www.smallrun.app/terms/

## License

The files in this repository are under the MIT license (see `LICENSE`).
The license does not cover the SmallRun service, which has its own terms,
or the SmallRun name and logo.
