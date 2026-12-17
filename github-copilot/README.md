# Sally for GitHub Copilot

The GitHub Copilot implementation of the Sally agents and skills. The Claude Code mirror lives in [../claude](../claude).

- Custom agents: [.github/agents](.github/agents)
- Skills: [.agents/skills](.agents/skills)

Templates, documentation, and the Graph RAG tooling are shared at the Sally repository root.

## Workspace setup

VS Code discovers `.github/agents` and `.agents/skills` at the root of a workspace folder. Since they now live in this `github-copilot/` folder, open this folder in VS Code instead of the Sally repository root.

To give the agents access to the shared templates, docs and Graph RAG, also add the Sally repository root to the workspace. Then add the target project with **File** > **Add Folder to Workspace...**

The rest of the flow is unchanged. See the [GitHub quickstart guide](../docs/github-quickstart-guide.md).
