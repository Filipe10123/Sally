# Sally for Claude Code

Sally is a human-driven, AI-augmented software delivery lifecycle that moves a backlog item to a pull request while keeping the Software Engineer in control.

This folder is the Claude Code mirror of the GitHub Copilot implementation in [../github-copilot](../github-copilot). Templates, documentation, and the Graph RAG tooling are shared at the Sally repository root.

## Layout

- Lifecycle agents: [.claude/agents](.claude/agents) (`sally-refiner`, `sally-planner`, `sally-coder`)
- Skills: [.claude/skills](.claude/skills) (`sally-retrieve-github-issue`, `sally-retrieve-project-knowledge`, `sally-create-github-pull-request`)
- Artifact templates: [../templates](../templates)
- Artifact locations: [../docs/artifacts.md](../docs/artifacts.md)
- Lifecycle: [../docs/lifecycle.md](../docs/lifecycle.md)
- Graph RAG (Neo4j): [../graph-rag](../graph-rag)

## Working rules

- The Sally repository holds the agents. The target project is a separate repository, added to the session with `--add-dir` or `/add-dir`. Lifecycle artifacts, code changes, branches, and pull requests belong in the target repository, never in the Sally repository.
- Each lifecycle stage ends with an explicit approval by the Software Engineer. Do not move to the next stage, and do not create a pull request, without it.
- Never modify the original backlog item.
