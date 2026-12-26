# Vexon: Database Analysis

Vexon, the AI agent in Semavex, answers questions in plain language about your own databases. This plugin connects
Claude Code to Semavex and adds a skill, `get-started`, that takes you from no setup to a first answer.

You get the figures back with the query that produced them. It works with PostgreSQL, SQL Server, MySQL and MariaDB.

## Install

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

## Sign in

1. In Claude Code, run `/mcp`, choose the plugin's `semavex` server and select **Authenticate**. Semavex's page opens
   in your browser.
2. Sign in with your Microsoft or Google work account, choose the Semavex workspace Claude may use, and approve.
   If you are new to Semavex, you get your own workspace at this step.

If you already added Semavex's server to Claude Code yourself, Claude Code keeps using that one.

## Use it

Run `/vexon:get-started` to be guided from the start, or ask in your own words:

- "Which databases can I ask questions about in Semavex?"
- "Connect our PostgreSQL sales database to Semavex."
- "What was our total revenue last month?"
- "Break that down by product category, highest first, then export it as a CSV file."

## Your data

- **What Claude sends to Semavex:** what each tool needs. That is your question, the name and type of a database you
  add, the tables you choose, your answers to the model's business questions, and the ids Semavex gave Claude.
- **What Semavex sends back:** the rows of each answer with the SQL that ran and a one-line summary of its scope, the
  description of your semantic model, the state of your connections, and your credits.
- **Database credentials:** you type them on Semavex's secure page, never in the chat.
- **Your databases:** Semavex only runs read queries on them. We recommend connecting each one with a read-only
  database account.
- **On your computer:** the plugin runs no code. It holds the server's address and the text of the skill.

Semavex records each call. You see yours in Semavex's Settings under AI tools, and you can disconnect Claude there at
any time. The [privacy policy](https://semavex.ai/en/privacy) has the details.

Asking questions and building models use credits from your Semavex workspace, and each reply says what it used.

## If something does not work

- **Claude Code asks you to sign in again.** A connection ends after 30 days without use, 90 days after you approved
  it, or when you or your workspace's owner disconnect it. Run `/mcp` and authenticate again.
- **Semavex cannot reach your database.** The database must be reachable on a public address. The
  [setup guide](https://semavex.ai/en/mcp) says which address to allow in its firewall.
- **Anything else.** See the [support page](https://semavex.ai/en/support).

## Links

- Website: https://semavex.ai/en
- Setup guide: https://semavex.ai/en/mcp
- Support: https://semavex.ai/en/support
- Privacy policy: https://semavex.ai/en/privacy
- Terms of service: https://semavex.ai/en/terms

Published by Technologies Semavex inc. The files of this plugin are under the MIT licence, in [LICENSE](LICENSE). The
licence does not cover the Semavex and Vexon names and logo.
