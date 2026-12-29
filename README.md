# robotics-devkit

A Claude Code plugin and project template for taking robot work from code to simulation to a real
robot. It adds project memory, 3 MCP servers, 3 subagents that are told to run the evals, lint a
protocol and smoke-test a protocol or policy in simulation, and 4 commands. These are prompt and
config files: they ask each session to test its work against written acceptance criteria. Nothing
here enforces that: the only automatic step is a hook that runs `ruff check --fix` on an edited
Python file. This repository holds no example run and no hardware run.

This repo is BOTH a plugin marketplace and a per-repo template.

## Layout
```
robotics-devkit/
  .claude-plugin/marketplace.json      # marketplace manifest (lists the plugin)
  plugins/robotics-kit/               # the plugin
    .claude-plugin/plugin.json
    agents/      eval-runner, protocol-linter, sim-smoke-tester
    commands/    new-repo, reduce-to-practice, run-libero, demo-gif
    hooks/hooks.json                   # ruff --fix on edited .py files
    .mcp.json                          # playwright + github + hf
    README.md
  template/                            # per-repo files (a plugin cannot ship these)
    CLAUDE.md                          # project memory (@docs/PLAN.md)
    settings.json                      # permissions allowlist + ruff hook
    docs/PLAN.md                  # the master plan (fill the <EDIT> rungs)
  install.sh                           # standalone drop-in into any repo
```

## How to use it: 5 steps
1. **Feed it the plan.** Put `docs/PLAN.md` in every repo and `@`-reference it from
   `CLAUDE.md`. Now every session knows the mission, the ladder, and your acceptance-criteria style.
2. **Add project memory per repo:** `.claude/CLAUDE.md` (stack + layout + Definition of Done).
3. **Connect the MCP servers:** github (PRs/CI), hf (datasets/models), playwright (sim backends).
4. **Use the subagents:** the 3 subagents are asked to test the work before you see it.
5. **Use the commands:** the 4 commands are the steps you repeat on every repo.

## 2 ways to install

### A) Plugin (recommended for reuse across many repos)
```
claude plugin marketplace add di-omics/robotics-devkit
claude plugin install robotics-kit@robotics-devkit
claude plugin list
```
Agents, commands, the hook, and MCP come from the plugin everywhere. Then per repo, drop only
`CLAUDE.md` + `docs/PLAN.md` from `template/`.

### B) Standalone drop-in (no plugin system, self-contained per repo)
```
./install.sh /path/to/your-repo
```
Copies the subagents + commands into `<repo>/.claude/`, installs `settings.json`, and seeds
`CLAUDE.md` + `docs/PLAN.md`. An existing `.claude/settings.json` is saved as `settings.json.bak`
first, an existing `.claude/CLAUDE.md` or `docs/PLAN.md` is kept, and agent or command files with
the kit's names are replaced.

## Connect MCP once (shared across repos)
Set `GITHUB_PAT` (a GitHub personal access token) and `HF_TOKEN` in your environment first: the
plugin's MCP servers and the lines below both read them. With the plugin (A), its servers come with
it, so you can skip these lines.
```
claude mcp add --scope user playwright npx @playwright/mcp@latest
claude mcp add --scope user --transport http github https://api.githubcopilot.com/mcp/ -H "Authorization: Bearer $GITHUB_PAT"
claude mcp add --scope user --transport http hf https://huggingface.co/mcp -H "Authorization: Bearer $HF_TOKEN"
claude mcp list
```
Server identifiers drift; if an `add` errors, run `claude mcp add <name> --help` or check the MCP
registry. The 3 roles (browser/sim, GitHub, Hugging Face) are what matter.

## First run
```
git clone https://github.com/di-omics/robotics-devkit   # skip if you already have it
cp robotics-devkit/template/docs/PLAN.md your-repo/docs/PLAN.md
# add the 2 per-repo files, edit the <EDIT> rungs, then:
/new-repo cv-labware-detector "detect labware/wells/tips/meniscus from a webcam"
```

Checked against the plugin, marketplace and hook schema as of July 2026.
