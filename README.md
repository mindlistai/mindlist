# mindlist for Claude and Codex

One install connects Claude or Codex to your mindlist saves and adds a skill that finds, cites and summarizes them. What it reads and never writes: [plugins/mindlist/README.md](plugins/mindlist/README.md).

## Claude (web and desktop, paid plans)

1. Open https://mindlist.ai/connect/claude. Claude opens its Add custom connector box with mindlist filled in: click Continue, Add, then Connect, and sign in with the email code mindlist sends.
2. Ask: "What did I save about onboarding?"

The skill comes with the connector. You don't need this plugin in Claude: if you added it before, you can remove it in Plugins, as two copies may check twice.

## Claude Code

1. Copy this line.

   ```
   claude plugin marketplace add mindlistai/mindlist && claude plugin install mindlist@mindlist && claude mcp login plugin:mindlist:mindlist
   ```

2. Paste it into a Claude Code chat or run it in a terminal. It installs mindlist; in a chat, Claude then shows a sign-in line: run it in a terminal, or in the Claude desktop app type ! and paste it.
3. In the page that opens, click Connect, then start a new Claude Code session.

Already connected mindlist in the Claude app? Then Claude Code has it too, skill included: don't run the line, or you'll have it twice.

## Codex

The Codex app and a terminal each sign in on their own. Connect each one you use.

**In the Codex app**

1. Copy this line and run it once in Terminal. It only adds mindlist; you sign in inside the app, next.

   ```
   codex plugin marketplace add mindlistai/mindlist && codex plugin add mindlist@mindlist
   ```

2. In the Codex app, open Settings, then Plugins, then MCPs. Under From plugins, find mindlist and click Authenticate.
3. In the page that opens, click Connect.

**In a terminal**

1. Run this in your shell. Its last part opens your browser to sign in:

   ```
   codex plugin marketplace add mindlistai/mindlist && codex plugin add mindlist@mindlist && codex mcp login mindlist
   ```

2. In the page that opens, click Connect.

Then start a new chat in the Codex app or a new session in your terminal and ask: "What's the last thing I saved? Check my mindlist."

## Other ways

- **Claude, Free plan:** add the connector at https://mindlist.ai/connect/claude (or by hand at https://claude.ai/customize/connectors: Add custom connector, the address `https://mindlist.ai/api/v1/mcp`), then upload the skill: download `mindlist-skill.zip` from https://github.com/mindlistai/mindlist/releases/latest and choose Plugins, +, Create skill, Upload a skill (code execution must be on).
- **Codex in an editor:** `codex mcp add mindlist --url https://mindlist.ai/api/v1/mcp`, then copy `plugins/mindlist/skills/mindlist` to `~/.agents/skills/mindlist`.
- **Any other AI tool:** the connector's address is `https://mindlist.ai/api/v1/mcp`.

## Updates

Claude Code doesn't update plugins from this catalog until you turn it on: `/plugin`, the Marketplaces tab, mindlist, then Enable auto-update. If you still have the plugin in Claude: Plugins, Manage marketplaces, then turn on Sync automatically for mindlist. In Claude itself the connector's skill stays current with no plugin.

To update now instead: in Claude Code, `claude plugin update mindlist@mindlist`; in Codex, `codex plugin marketplace upgrade`. The changes are in [CHANGELOG.md](CHANGELOG.md).
