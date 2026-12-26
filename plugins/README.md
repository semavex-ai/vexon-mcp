# Add Vexon to Claude Code

The [vexon](vexon/README.md) plugin connects Claude to Semavex, so that you can ask questions in plain language about
your own databases. Its page says how to connect it, what its tools can do and what happens with your data. This page
says how to add it to Claude Code.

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

Then [connect it to Semavex](vexon/README.md#connect-it-to-semavex): run `/mcp`, choose the plugin's `semavex` server and
select **Authenticate**. If you already added Semavex's server to Claude Code yourself, Claude Code keeps using that one.
