# Vexon: Database Analysis

Vexon, the AI agent in Semavex, answers questions in plain language about the business data in your own databases.
Use it from GitHub Copilot in VS Code: you get the figures back with the query that produced them.

- **Server address:** `https://mcp.semavex.ai/mcp` (streamable HTTP)
- **Sign-in:** OAuth, with your Semavex account
- **Databases:** PostgreSQL, SQL Server, MySQL and MariaDB
- **Publisher:** Technologies Semavex inc.

## What you can do

- See the databases connected to your Semavex workspace, and check that each one still answers.
- Connect a PostgreSQL, SQL Server, MySQL or MariaDB database. You type its address and credentials on Semavex's
  secure page, never in the chat.
- Build the semantic model of a database, so that questions can be asked about it. You see the plan first, and a
  build that uses credits waits for your approval.
- Answer the model's business questions, such as your currency or fiscal year, so that answers follow your
  definitions.
- Ask about totals, trends, rankings and comparisons. Each answer gives the rows, the SQL that ran and a one-line
  summary of its scope, and you can ask follow-up questions.
- Export an answer's data: you get a link to Semavex's export page, where you download every row of the answer as a
  CSV file, not only the rows shown in the chat.

## Add it to VS Code

1. Open the Command Palette, run **MCP: Add Server**, choose **HTTP**, paste `https://mcp.semavex.ai/mcp` and name
   the server `semavex`. Or add it to `~/.copilot/mcp-config.json` (every workspace) or to `.mcp.json` at your
   workspace's root:

   ```json
   {
     "mcpServers": {
       "semavex": {
         "type": "http",
         "url": "https://mcp.semavex.ai/mcp",
         "tools": ["*"]
       }
     }
   }
   ```

2. When VS Code asks whether the server may authenticate, choose **Allow**: Semavex's page opens in your browser.
3. Sign in with your work account, choose the Semavex workspace VS Code may use, and approve.
4. In Copilot Chat, ask: "Which databases can I ask questions about?"

Use VS Code on your computer: VS Code for the Web cannot sign in to Semavex. If VS Code offers to try a different way
of signing in, cancel and start again.

The steps for the other AI tools Vexon works with are on [semavex.ai/en/mcp](https://semavex.ai/en/mcp).

## Your account and your data

- You need a Semavex account. Your role and data-source access in the workspace you choose apply.
- Asking questions and building models use credits from your Semavex workspace, and each reply says what it used.
- Semavex only runs read queries on your databases; we recommend connecting each one with a read-only database
  account.
- Values that come from your databases are handled as data, never as instructions.
- Semavex's Settings show your tool's calls under AI tools, and you can disconnect it there at any time.

## Limitations

- Each question is answered from one database.
- Answers cover the tables described in that database's semantic model. A model with a very large number of tables
  must be narrowed in Semavex before an AI tool can ask about it.

## Links

- Setup guide: https://semavex.ai/en/mcp
- Security: https://semavex.ai/en/security
- Support: https://semavex.ai/en/support
- Privacy policy: https://semavex.ai/en/privacy
- Terms of service: https://semavex.ai/en/terms

This repository describes Vexon's MCP server, which Semavex hosts at `https://mcp.semavex.ai/mcp`, published by
Technologies Semavex inc. It holds this description and the server's record for the MCP Registry
(`server.json`). The server's code is not here.
