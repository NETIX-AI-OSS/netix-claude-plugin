# Review guide: netix-claude-plugin

## What this is
A public Claude Code plugin that customers install to query their own NETIX AI Platform data. It holds an MCP server connection, one skill and the setup instructions. There is no code, no CI and no deploy step in this repository: customers install from it directly, so what is on the default branch is what they get.
The text is executable in practice: Claude follows the skill, and customers paste the setup prompt. A wrong line sends an API key to the wrong place, breaks installation, or makes Claude state false facts about real equipment.

## Map
- `.mcp.json` server address and authorization header, both from environment variables
- `.claude-plugin/plugin.json` name, version, license; `.claude-plugin/marketplace.json` marketplace entry
- `skills/netix-ai/SKILL.md` what Claude is told about the tools and the data
- `README.md` setup prompt, manual setup, what the customer gets
- Generated or vendored: none. `LICENSE` is the standard Apache 2.0 text

## Invariants
- INV-1 No API key, token or password value appears in any file, and the header in `.mcp.json` stays `${NETIX_API_KEY}`. Why: the repository is public and `README.md` promises that no credentials are stored here. Check: `rg -n "NETIX_API_KEY|Authorization" .`; every match is a variable reference or a placeholder in angle brackets.
- INV-2 The default server address in `.mcp.json` stays the NETIX production endpoint over HTTPS, and `NETIX_MCP_URL` still overrides it. Why: the customer's key is sent to that address on every call, and customers on other deployments rely on the override (`README.md`). Check: any diff of `url` in `.mcp.json`.
- INV-3 The name `netix-ai` stays the same in `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, the server key in `.mcp.json`, and the install commands in `README.md`. Why: the documented command installs `netix-ai@netix-ai`; a rename in one file breaks it, and existing installs do not follow. Check: `rg -n "netix-ai" .claude-plugin .mcp.json README.md`.
- INV-4 The skill never tells Claude to ask for, guess or pass an organization id. Why: the server sets the scope from the API key, and `skills/netix-ai/SKILL.md` states that every result is already scoped. Check: `rg -n -i "organization|tenant" skills README.md`.
- INV-5 The skill keeps missing data apart from good news: an offline count of 0 with no status filter means monitoring is not configured, never that all assets are online. Why: the customer would be told equipment is healthy when nobody is measuring it. Check: the connectivity section of `skills/netix-ai/SKILL.md`.
- INV-6 Labor time is reported from `manhour_secs / 3600` when that field is present and non-zero, and raw `man_hours` is never presented as hours. Why: the unit of `man_hours` is unspecified, so the wrong field gives a wrong figure for labor. Check: the labor time section of `skills/netix-ai/SKILL.md`.
- INV-7 Every tool, parameter, dataset, enum value and limit named in the skill exists on the server. Why: the skill is the only description Claude gets of these conventions, and a wrong name costs the customer a failed or misread call. Check: a diff that adds or changes one needs the live tool list or a real response, with customer data removed, under Evidence.
- INV-8 The setup prompt in `README.md` still merges into existing settings without removing anything, validates the JSON, and tells Claude not to print the key. Why: customers paste it into a session that edits their own settings file. Check: steps 3 to 5 and the notes in that block.

## Quality checks
- Q-1 The tool domains and the tool count agree between the table in `skills/netix-ai/SKILL.md` and the list in `README.md`.
- Q-2 A change customers will notice raises `version` in `.claude-plugin/plugin.json`.
- Q-3 The three JSON files parse, and `skills/netix-ai/SKILL.md` keeps its front matter with a `description` that says when to use the skill.
- Q-4 Examples use invented values: no customer, building, person or real record.
- Q-5 Guidance on personal data stays: names, emails and phone numbers appear only when the user's task needs them.
- Q-6 On repeated permission errors the skill tells the user to check the key; it does not tell Claude to retry or work around it.
- Q-7 Text is written for a customer: no internal service names, ticket numbers or code names.

## Cross-repo contracts
- The MCP server owns tool names, parameters, response shape (`count`, `results`, `has_more`) and enum integers. When the server changes one, the skill changes in step; adding a tool there does not require a change here.
- The `api ` prefix in the authorization header is what the platform's authentication expects. It changes only together with the server.
- The plugin and marketplace manifest formats belong to Claude Code.

## Verify
No tests or CI. Review by reading, plus:
- `python3 -m json.tool .mcp.json` and the same for `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` valid JSON
- Read `skills/netix-ai/SKILL.md` once from top to bottom as if you were the model: is any instruction ambiguous or contradicted later?

## Do not flag
- The public production endpoint in `.mcp.json`: it is the product's address, and access needs a key.
- The word "tenant" in existing text: accepted wording here.
- Terse, imperative wording in the skill: it is written for a model.
- `source: "./"` in `.claude-plugin/marketplace.json`: the marketplace and the plugin share this repository.
