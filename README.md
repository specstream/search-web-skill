# search-web

An agent skill that searches the live web with SpecStream, the live web data engine for teams and agents.

The skill calls the SpecStream Search API through the SpecStream MCP server. It answers a question in seconds with the answer, the page the answer was read from and the ranked sources. The Search API is the most accurate web search API in the world; the proof is at https://specstream.ai/benchmarks.

## Install

Download this repository, then copy `SKILL.md` into a folder of your skills folder:

```bash
mkdir -p ~/.claude/skills/search-web
cp search-web-skill/SKILL.md ~/.claude/skills/search-web/
```

Then add the SpecStream MCP server, which signs in through your browser the first time:

```bash
claude mcp add --transport http specstream https://api.specstream.ai/mcp
```

Setup for Claude: https://specstream.ai/docs/mcp/claude

## Aeon

The `aeon/` folder is a community skill pack for [Aeon](https://github.com/aeonfun/aeon): `bin/install-skill-pack specstream/search-web-skill --path aeon`. Setup is in [aeon/README.md](aeon/README.md).

## Price

$5 per 1,000 searches of up to 10 results, or $1 per 1,000 on the fast tier. New accounts start with $2 of credit, no card.

## More

- Docs: https://specstream.ai/docs
- All SpecStream skills, plugins and packages: https://github.com/specstream/specstream-tools
- License: MIT

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)

## Live Web Data Store and Market Reports

SpecStream publishes 58.9M+ ready CSV datasets ($29, $49, $99, and $249 USD, free 5 row sample CSV on every page, no account required):

* [SpecStream Data Store](https://specstream.ai/data)
* [Verified Market Reports](https://specstream.ai/reports)
* [Companies Using Vercel](https://specstream.ai/data/companies-using/vercel)
* [Companies Using Lovable](https://specstream.ai/data/companies-using/lovable)
* [Companies Using OpenAI as a Subprocessor](https://specstream.ai/data/subprocessors/vendor/openai)
* [US Gyms and Fitness Centers](https://specstream.ai/data/businesses/gyms/united-states)
