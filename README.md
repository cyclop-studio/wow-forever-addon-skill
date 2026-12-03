# WoW Forever addon skill

An Agent Skill that teaches Claude Code, Codex, Cursor or any AI coding agent to make a World of
Warcraft Forever addon (Interface 16001, Lua 5.1), verify calls against Forever's own API, and
publish it on [wowaddons.gg](https://wowaddons.gg) or anywhere else.

```
npx skills add cyclop-studio/wow-forever-addon-skill
```

Or copy `skills/wow-addon` into your agent's skills folder (`~/.claude/skills/` for Claude Code).
Then tell your AI one sentence: "Make me an addon that ...".

- **No app download required:** the skill writes plain `.toc` and `.lua` files, verifies calls
  against the read-only Forever API or MCP, and lets you upload in your browser at
  [wowaddons.gg/publish](https://wowaddons.gg/publish). It explicitly forbids agents from
  downloading or installing the WowAddons desktop app without asking you first.
- **Optional CLI:** if you already use WowAddons or choose to install it, the skill can also use
  `wowaddons check`, `wowaddons try`, `wowaddons errors` and `wowaddons publish`.
- **The Forever API:** [wowaddons.gg/forever-api](https://wowaddons.gg/forever-api),
  6,623 functions and 1,816 events, each as markdown for your AI.
- **MCP server (read-only, no account):**
  `claude mcp add --transport http wowaddons https://wowaddons.gg/mcp` (tools `forever_api`,
  `forever_api_search`, `addon_guide`).

Free, for creators and players. The copy served at wowaddons.gg/skills/wow-addon is the reference.
