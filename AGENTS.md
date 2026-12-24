# AGENTS.md

Guidance for coding agents and people working in this repository.

## What this is
A Claude Code plugin that customers install to query their NETIX AI Platform data. It holds a
connection to the NETIX MCP server and one skill that teaches Claude the platform's tools. There is
no code: everything here is configuration or text that a customer, or a customer's Claude, acts on.
A mistake breaks installation or makes Claude report wrong facts about real buildings.

## Before you change anything
Read `REVIEWER.md`: it holds the rules a reviewer applies here. Treat every `INV-n` as a
constraint.

## Commands
There is no build and no CI. Validate a change by reading it and with:
- `python3 -m json.tool .mcp.json` proves the file is valid JSON. Do the same for
  `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- `claude plugin validate .` checks the plugin and marketplace manifests, if Claude Code is installed.

## Delivery workflow

- Read `REVIEWER.md` before changing anything: it holds the rules a reviewer applies here.
- Every pull request body has three sections: Summary (what changed and why), Evidence (output
  from running something, not reasoning) and Merge danger (can it be undone by reverting, and
  who is affected if it is wrong).
- This repository is public. Put no customer name, host name, internal repository name or
  internal reasoning in code, commits, issues or pull requests.
- Automated agents never merge, enable auto-merge, push to the default branch or create
  release tags.

## Traps
- The tools live on the server, not here. A tool name or parameter in `skills/netix-ai/SKILL.md` is a
  claim about the server: confirm it against the live tool list before you write it.
- The name `netix-ai` appears in the marketplace, the plugin, the MCP server entry, the skill directory
  and the install commands in `README.md`. Changing one breaks the others.
- `README.md` contains a prompt that customers paste into Claude. Edit it as instructions that will be run.
- Never put a real key in an example, even a revoked one.
