# Sally for Claude Code

The Claude Code mirror of the Sally agents and skills. The GitHub Copilot implementation lives in [../github-copilot](../github-copilot).

## How it maps to the Copilot implementation

| GitHub Copilot | Claude Code |
| --- | --- |
| `github-copilot/.github/agents/refiner.agent.md` (Sally Refiner) | `claude/.claude/agents/sally-refiner.md` |
| `github-copilot/.github/agents/planner.agent.md` (Sally Planner) | `claude/.claude/agents/sally-planner.md` |
| `github-copilot/.github/agents/coder.agent.md` (Sally Coder) | `claude/.claude/agents/sally-coder.md` |
| `github-copilot/.agents/skills/<skill>/SKILL.md` | `claude/.claude/skills/<skill>/SKILL.md` |
| Selecting an agent in the Copilot chat agent picker | Starting Claude Code with `claude --agent <name>` |
| GitHub MCP Server extension in VS Code | GitHub MCP server added to Claude Code, or the `gh` CLI |

Differences from the Copilot version:

- Claude Code agent names must be lowercase with hyphens, so `Sally Refiner` becomes `sally-refiner`. The display name is kept in the description.
- Claude Code subagents normally run delegated and report back once, but Sally agents need a conversation with the Software Engineer. Run each one as the main session with `--agent`. If one is delegated anyway, it returns its draft and open questions instead of deciding on its own.
- The GitHub skills fall back to the `gh` CLI when no GitHub MCP server is connected.
- The project-knowledge skill points to `../graph-rag/compose.yaml` explicitly, because Claude Code is started from this folder.

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- A local checkout of Sally
- A local checkout of the target project
- GitHub access: the [GitHub MCP server](https://github.com/github/github-mcp-server) added to Claude Code, or the [GitHub CLI](https://cli.github.com/) signed in with `gh auth login`
- Optional: Docker, with the Graph RAG Neo4j service running (see [Code graph](../graph-rag/README.md))

## Start a stage

Claude Code finds `.claude/agents` and `.claude/skills` in the folder it starts in, so start it from this `claude/` folder and add the target project as an extra directory.

```powershell
cd claude
claude --agent sally-refiner --add-dir ..\..\NerdyWeirdWords
```

Use `sally-planner` and `sally-coder` the same way for the later stages. Run `/agents` and `/skills` in a session to check that the agents and skills are listed.

## Run the Refiner

```powershell
claude --agent sally-refiner --add-dir <path-to-target-project>
```

> Refine this backlog item:
>
> https://github.com/fabioscagliola/NerdyWeirdWords/issues/11
>
> Target project: NerdyWeirdWords

The refined backlog item is written to the target repository at the location defined in [Artifacts](../docs/artifacts.md). Review it, iterate with the agent, and explicitly approve it.

## Run the Planner

```powershell
claude --agent sally-planner --add-dir <path-to-target-project>
```

> Create an implementation plan for this approved refined backlog item:
>
> .sally/github-000011/refined-backlog-item.md
>
> Target project: NerdyWeirdWords

Review the implementation plan, iterate with the agent, and explicitly approve it.

## Run the Coder

```powershell
claude --agent sally-coder --add-dir <path-to-target-project>
```

> Implement this approved implementation plan:
>
> .sally/github-000011/implementation-plan.md
>
> Target project: NerdyWeirdWords

Review the implementation, iterate with the agent, and explicitly approve it.

## Create the pull request

In the same Sally Coder session:

> Approved. Create the pull request.

Sally Coder uses the `sally-create-github-pull-request` skill to create a branch and a commit, push the changes, and open the pull request with code, tests, and the Sally artifacts.
