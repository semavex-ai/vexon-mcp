# Vexon: Database Analysis

Vexon, the AI agent in Semavex, answers questions in plain language about your own databases. This plugin connects
Claude to Semavex and adds a skill, `get-started`, that takes you from no setup to a first answer.

You get the figures back with the query that produced them. It works with PostgreSQL, SQL Server, MySQL and MariaDB.

## Connect it to Semavex

Once you have added the plugin, connect it:

1. Open Semavex's sign-in.
   - **In claude.ai, the Claude desktop app and Cowork:** open the plugin's page and connect Semavex under
     **Connectors**. On a Team or Enterprise plan, an Owner adds it for the organization first.
   - **In Claude Code:** run `/mcp`, choose the plugin's `semavex` server and select **Authenticate**.
2. On Semavex's page, sign in with your Microsoft or Google work account, choose the Semavex workspace Claude may use,
   and approve. If you are new to Semavex, you get your own workspace at this step.

To add the plugin to Claude Code from a terminal, see [Install it in Claude Code](#install-it-in-claude-code).

## Use it

To be guided from the start, type `/vexon:get-started`, or say "Help me get started with Vexon". You can also ask in
your own words:

- "Which databases can I ask questions about in Semavex?"
- "Connect our PostgreSQL sales database to Semavex."
- "What was our total revenue last month?"
- "Break that down by product category, highest first, then export it as a CSV file."

## Your data

- **What Claude sends to Semavex:** what each tool needs. That is your question, the name and type of a database you
  add, the tables you choose, your answers to the model's business questions, and the ids Semavex gave Claude.
- **What Semavex sends back:** the rows of each answer with the SQL that ran and a one-line summary of its scope, the
  description of your semantic model, the state of your connections, and your credits.
- **What Vexon's AI model receives:** Vexon is built on Claude, by Anthropic. To answer a question or build your
  semantic model, Semavex sends Anthropic the request and the parts of the model it needs, which can include example
  values from your database.
- **Database credentials:** you type them on Semavex's secure page, never in the chat.
- **Your databases:** Semavex only runs read queries on them. We recommend connecting each one with a read-only
  database account.
- **The plugin itself:** it runs no code. It holds the server's address and the text of the skill.

Semavex records each request, with your question and the SQL that ran, and keeps that record as long as your workspace
exists. It keeps no copy of the rows. You see your requests in Semavex's Settings under AI tools, and you can disconnect
Claude there at any time. The [privacy policy](https://semavex.ai/en/privacy) has the details.

Asking questions and building models use credits from your Semavex workspace, and each reply says what it used.

## If something does not work

- **Claude asks you to sign in again.** A connection ends after 30 days without use, 90 days after you approved it, or
  when you or your workspace's owner disconnect it. Connect it again as you did the first time.
- **Semavex cannot reach your database.** The database must be reachable on a public address. The
  [setup guide](https://semavex.ai/en/mcp) says which address to allow in its firewall.
- **Anything else.** See the [support page](https://semavex.ai/en/support).

## Install it in Claude Code

In a terminal, with Claude Code 2.1.292 or later:

```
claude plugin install vexon --marketplace semavex-ai/vexon-mcp
```

Or in a Claude Code session, with version 2.1.275 or later:

```
/plugin install vexon --marketplace semavex-ai/vexon-mcp
```

On an earlier version, run these two commands in a terminal:

```
claude plugin marketplace add semavex-ai/vexon-mcp
claude plugin install vexon@semavex
```

If you already added Semavex's server to Claude Code yourself, Claude Code keeps using that one.

## Links

- Website: https://semavex.ai/en
- Setup guide: https://semavex.ai/en/mcp
- Support: https://semavex.ai/en/support
- Privacy policy: https://semavex.ai/en/privacy
- Terms of service: https://semavex.ai/en/terms

Published by Technologies Semavex inc. The files of this plugin are under the MIT licence, in [LICENSE](LICENSE). The
licence does not cover the Semavex and Vexon names and logo.
