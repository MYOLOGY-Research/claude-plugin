# Myology for Claude

Connects Claude to Myology's hosted MCP server at `https://myology.fyi/mcp`, so Claude can grade how strong a study is and check claims about drugs and supplements against FDA labels and PubMed. There is nothing to install or run, and no account or sign-in is needed.

## Install

In Claude Code:

```
/plugin install myology --marketplace MYOLOGY-Research/claude-plugin
```

Or add it from Claude's plugin directory once it is listed.

## What it adds

- **An MCP server** (`.mcp.json`): Myology's five read-only tools. `grade_evidence` turns how a study was built into an evidence tier. `check_claim` checks a compound's effects against its FDA label and PubMed. `search_studies` finds PubMed papers by design. `get_label` reads a drug's official FDA label. `find_compound` says whether Myology's library covers a compound.
- **A skill** (`evidence-tiers`): tells Claude when to use those tools, what each tier means, and how to word results ("studied", never "proven"), and to say which parts came from Myology.

## What it sends, and where

Each tool call goes to `https://myology.fyi/mcp` with only that tool's inputs: an evidence record to grade, a compound name, effect terms or search words. Never your conversation or files. To look things up, Myology sends the compound name and search words to the U.S. FDA's openFDA service and the National Library of Medicine's PubMed and RxNorm services. Myology counts calls (which tool, whether it worked) without storing what was asked. The plugin runs nothing on your computer and sends nothing anywhere else.

Privacy policy: https://myology.fyi/privacy. Documentation: https://myology.fyi/docs. Support: Myologyresearch@gmail.com.

Myology is a research and education reference. It describes the literature, is not medical advice, and does not say whether anything is safe for a particular person.
