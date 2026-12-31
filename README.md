# Ukraine Builders Skill

An agent skill that answers questions about Ukraine reconstruction tenders, signed contracts, buyers, sectors and upcoming projects from [Ukraine Builders](https://ukrainebuilders.com) live procurement data: open tenders from Prozorro, the World Bank, EU TED and the EBRD, signed contracts from Prozorro, and upcoming projects from the World Bank and EBRD, refreshed daily.

The skill file contains usage instructions only — no tender or contract data is packaged in this repository. Answers come from the live, read-only MCP server at `https://ukrainebuilders.com/api/mcp` (Streamable HTTP, no sign-in, no API key) or the daily JSON snapshots. Installing this skill does not by itself configure an MCP client, authorize network access, or provide any API key; your agent platform handles those separately.

## Install

```
npx skills add wobuliangren/ukraine-builders-skill
```

Requires Node.js 22.20 or higher for the skills CLI.

## Links

- Site: https://ukrainebuilders.com
- Tender checker: https://ukrainebuilders.com/tools/tender-checker
- Developers and data access: https://ukrainebuilders.com/developers
- Pro daily alerts: https://ukrainebuilders.com/alerts
- Managed screening: https://ukrainebuilders.com/managed

Data reuse is subject to the applicable original-source terms. Attribute Ukraine Builders and the original source. See [Data sources and methodology](https://ukrainebuilders.com/data-sources) for details. The skill files in this repository are MIT-licensed (see LICENSE); that licence covers the skill text, not the procurement data. This is information only, not legal or financial advice; verify every notice at its official source before acting.
