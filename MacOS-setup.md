Set up MXC, Claude Code, Codex, and the C0 evaluation environment on this Mac. Work from the repository root.

Read:
1. mxc-sandbox/README.md
2. geeky-orchestration/evals/QUICKSTART.md
3. geeky-orchestration/evals/mxc-litellm-runbook.md
4. geeky-orchestration/evals/telemetry/README.md
5. geeky-orchestration/evals/analyses/windows-mxc-setup-20261025/README.md

Adapt the documented setup to macOS/Seatbelt and this Mac’s CPU architecture. Install the required runtimes, native Claude Code, Codex 0.164.0 including its Code Mode host, Python environments, MCP dependencies, and pinned telemetry tools. Use ~/repos/.eval-tools unless already configured.

Configure both harnesses and their subagents for LiteLLM model claudex-001. Load credentials from the supplied environment file without displaying or committing them. Use Langfuse environment mxc-mac, families codex-mxc-mac / claude-mxc-mac, and the repo’s agent-specific identity metadata.

Validate with the MXC host probe, then run the model-free C0 preflight from geeky-orchestration:

pwsh -NoProfile -File evals/scripts/run-mock-matrix.ps1 -Case c0-wordstat -KeepWorkspaces

Both harnesses must pass with telemetry=delivered. Verify the exact mock sessions on the configured Langfuse server using langfuse-cli; confirm environment, session names, agent user IDs, and metadata.

Fix macOS setup issues within this scope. Do not start paid evaluations or LLM judges. Report installed versions, evidence paths, remaining issues, and the commands for loading the environment and rerunning the free preflight.