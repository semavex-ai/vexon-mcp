# Vexon: Database Analysis

Vexon, the AI agent in Semavex, answers questions in plain language about your own databases. This plugin connects
Claude to Semavex and adds a skill, get-started, that takes you from connecting a database to a first answer.

You get the figures back with the query that produced them. It works with PostgreSQL, SQL Server, MySQL and MariaDB.

## Connect it to Semavex

1. Open Semavex's sign-in.
   - **In Claude on the web, the Claude desktop app and Cowork:** open the plugin's page and connect Semavex under
     **Connectors**. On a Team or Enterprise plan, an Owner adds it for the organization first.
   - **In Claude Code:** open the list of MCP servers, choose "semavex" and select **Authenticate**.
2. On Semavex's page, sign in with your Microsoft or Google work account, choose the Semavex workspace Claude may use,
   and approve. If you are new to Semavex, you get your own workspace at this step.

Semavex's own pages are all on semavex.ai, which Technologies Semavex inc. runs.

## Use it

To be guided from the start, say "Help me get started with Vexon". You can also ask in your own words:

- "Which databases can I ask questions about in Semavex?"
- "Connect our PostgreSQL sales database to Semavex."
- "What was our total revenue last month?"
- "Break that down by product category, highest first, then export it as a CSV file."

## Who writes the answers

Vexon is a separate AI service that Semavex runs. It uses Claude models, which Anthropic makes and runs.

- **Vexon** works out the query for each question. It also writes the question it asks back when something is unclear,
  the reason when it cannot answer, and parts of your semantic model: its descriptions, some links between tables, a
  first business context and the questions about your business. Semavex shows what no person has reviewed yet.
- **Your database** gives the figures. Semavex checks the query, runs it and returns the rows.
- **Claude** presents the result in your conversation.

## What the tools can do

Claude gets nine tools. They work as you, with your permissions in the Semavex workspace you chose.

**Three tools only read:**

- list_data_sources lists the databases you can ask about.
- describe_model describes a semantic model: its tables, its open questions and its progress.
- get_credits shows your credits and recent charges.

**Two tools use credits from your workspace,** and tell you how much. The other tools are free.

- ask answers one question. It only reads your database, and Semavex saves the question in your conversations with
  Vexon. It also uses credits when Vexon asks something back or cannot answer, but not when it fails. Because of the
  credits, Claude can ask for your approval first.
- build_model builds a semantic model. It shows you the plan and the cost first, and a paid build starts only after you
  approve the charge yourself. After your database changed, it can also update the model, free and at once. The update
  takes out of the model what the database no longer has. Saved reports, schedules and alerts that used it stop working
  until they are changed, and Semavex tells their owners. The earlier version of the model is kept.

If your workspace has a saved card and automatic top-ups, using credits can lead to a charge on that card when the
balance is low. The workspace's owner controls this in Billing. On a subscription, billing managers can too.

**Four other tools save something in your Semavex workspace:**

- add_data_source starts a new connection, which you finish on Semavex's secure page. You choose there who can use it:
  every member of the workspace, or only you.
- test_connection checks a connection and records the result.
- answer_business_questions saves your answers about your business. A new answer replaces the earlier one.
- export_data starts a CSV export of an answer's rows. You get the file on Semavex's export page, where the rows are
  read from your database. Semavex keeps no copy of the file.

The tools cannot change anything in your databases. They cannot delete a data source or a report, publish anything, or
invite anyone to your workspace.

## Your data

- **What Claude sends to Semavex:** what each tool needs. That is your question, the name and type of a database you
  add, the tables you choose, your answers to the model's business questions, and the ids Semavex gave Claude.
- **What Semavex sends back:** the rows of each answer with the SQL that ran and a one-line summary of its scope, the
  description of your semantic model, the state of your connections, and your credits. The rows come only from the
  databases you connect.
- **What Semavex sends to Anthropic, for Vexon:** the request and the parts of your semantic model it needs, which can
  include example values from your database.
- **Your database's sign-in details:** you type them on Semavex's secure page, never in the chat.
- **Your databases:** Semavex only runs read queries on them. We recommend a database account that can only read.
- **The plugin itself:** it holds the address of Semavex's server and the text of one skill. It runs nothing on your
  computer.

Semavex records each request, with your question, the SQL that ran and its values, and keeps that record as long as your
workspace exists. It keeps no copy of the rows. On Semavex's AI tools page, you see your requests and can disconnect
Claude at any time. Your workspace's owner and admins can see its members' requests in the audit log. The
[privacy policy](https://semavex.ai/en/privacy) has the details.

## If something does not work

- **Claude asks you to sign in again.** A connection ends after 30 days without use, 90 days after you approved it, or
  when you or your workspace's owner disconnect it. Connect it again as you did the first time.
- **Semavex cannot reach your database.** The database must be reachable on a public address. The
  [connection guide](https://semavex.ai/en/mcp) says which address to allow in its firewall.
- **Anything else.** See the [support page](https://semavex.ai/en/support).

## Links

- [Semavex](https://semavex.ai/en)
- [Connection guide](https://semavex.ai/en/mcp)
- [Support](https://semavex.ai/en/support)
- [Privacy policy](https://semavex.ai/en/privacy)
- [Terms of service](https://semavex.ai/en/terms)

Published by Technologies Semavex inc. This plugin's text files are free to use under the MIT terms. The Semavex and
Vexon names and logo are not.
