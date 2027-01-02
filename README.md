### Hi, I'm Scotty.

I build AI agents that do real work and can show their receipts. I started with C in 2005 and haven't stopped since; these days most of that code is about getting language models to change software safely.

What I care about:
- **Any model.** Claude, GPT, Grok, Gemini, a local Ollama model: the agent shouldn't care which one you use.
- **Ask first.** An agent that edits files or runs commands should ask before it does, unless you've told it not to.
- **Check the evidence.** In a multi-agent pipeline, a handoff only goes through when the files, test runs and reviews it depends on are actually there.
- **Same rules for every agent.** Claude Code or Codex on a team answers to the same policy, sandbox and audit trail as fuseraft's own agents.

#### Coding agents
- **[fuseraft](https://github.com/fuseraft/fuseraft-cli)** — a model-agnostic coding agent for the terminal that scales into verified multi-agent teams, which can [include Claude Code, Codex or Gemini CLI](https://fuseraft.ai/fuseraft-cli/external-agents/) under fuseraft's rules ([docs](https://fuseraft.ai/fuseraft-cli/))
- **[anchor](https://github.com/fuseraft/anchor)** — a small, safe-by-default coding agent for the terminal ([docs](https://fuseraft.ai/anchor/))
- **[fuseraft for VS Code](https://github.com/fuseraft/fuseraft-vscode)** — the same agent in a VS Code chat panel, with each edit shown as a diff to approve
- **[fuseraft Command](https://github.com/fuseraft/fuseraft-web)** — assign the work, approve what matters: a self-hosted app where your team runs its agents, from a single chat to a whole software factory, on this machine or others, and [governs Claude Code](https://fuseraft.ai/fuseraft-web/guides/outside-agents/) there too ([docs](https://fuseraft.ai/fuseraft-web/))

#### Giving agents context
- **[compendium](https://github.com/fuseraft/compendium)** — connects AI agents to the documents a business already has
- **[sql-mcp](https://github.com/fuseraft/sql-mcp)** — a lightweight MCP server for SQL Server, Oracle, Postgres and MySQL
- **[skills](https://github.com/fuseraft/skills)** — agent skills for day-to-day work in a .NET shop

#### Keeping them honest
- **[fuseraft-evals](https://github.com/fuseraft/fuseraft-evals)** — end-to-end evals for fuseraft's multi-agent teams

Outside AI, I also wrote **[kiwi](https://github.com/fuseraft/kiwi)**, a scripting language.

Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/scottcstauffer) or [X](https://x.com/scottyislegit).

**Fun facts:** I've played guitar most of my life. Ruby is my favorite language, but .NET pays the bills.
