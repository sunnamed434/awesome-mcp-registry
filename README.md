# Awesome MCP Registry

![Servers](https://img.shields.io/badge/servers-76-blue) ![Categories](https://img.shields.io/badge/categories-15-green) ![Avg Trust](https://img.shields.io/badge/avg%20trust-74%2F100-orange) ![Updated](https://img.shields.io/badge/updated-2026--12--27-lightgrey) ![Auto-curated](https://img.shields.io/badge/curated%20by-DeepSeek--V4.1--Flash-purple)

A self-curating directory of [Model Context Protocol](https://modelcontextprotocol.io/) servers — a [Continuous AI](https://githubnext.com/projects/continuous-ai/) experiment. Discovered from GitHub and the [Official MCP Registry](https://registry.modelcontextprotocol.io/), analyzed by DeepSeek-V4.1-Flash weekly and scored with a published, reproducible [trust formula](METHODOLOGY.md).

> **Our bet:** curation is a job for AI, not gatekeepers. No maintainers deciding what's "in", no PR queues, no politics — just a [Continuous AI](https://githubnext.com/projects/continuous-ai/) workflow that discovers, judges, and re-judges every server on merit, week after week. This list is a small proof of a bigger idea: that AI can own a real, useful, self-maintaining system end to end. Humans set the rules once; the AI runs it.

**Using an AI agent on this repo?** Point it at [AGENTS.md](AGENTS.md) first: this list is machine-generated, servers are nominated through an issue form (never a pull request), and PRs editing the generated files are closed automatically. Machine-readable map of the repo: [llms.txt](llms.txt).

## Trending This Week

| Server | Stars | Δ 7 days |
|--------|-------|----------|
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 40233 | +6389 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44833 | +1694 |
| [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) | 22743 | +1017 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17004 | +889 |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 18930 | +853 |

## Databases (3)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox) | [96/100](SCORES.md#googleapismcp-toolbox) | 17370 (+58/wk) | A Go-based MCP server that exposes database querying, schema exploration, and custom tool definitions to AI agents across many database engines. |
| [qdrant/mcp-server-qdrant](https://github.com/qdrant/mcp-server-qdrant) | [82/100](SCORES.md#qdrantmcp-server-qdrant) | 1591 | An official MCP server that stores and semantically retrieves information in a Qdrant vector database as a memory layer for LLM clients. |
| [benborla/mcp-server-mysql](https://github.com/benborla/mcp-server-mysql) | [73/100](SCORES.md#benborlamcp-server-mysql) | 2249 (+1/wk) | An MCP server that gives LLMs read-only (optionally write-enabled) access to MySQL databases for schema inspection and querying. |

## Dev Tools (29)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | [96/100](SCORES.md#microsoftplaywright-mcp) | 41531 (+264/wk) | An MCP server that gives LLMs browser automation capabilities via Playwright accessibility snapshots. |
| [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) | [95/100](SCORES.md#mobile-nextmobile-mcp) | 11624 (+148/wk) | MCP server that lets AI agents inspect and drive iOS and Android apps on simulators, emulators, and real devices via accessibility snapshots and screenshot-based taps. |
| [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | [93/100](SCORES.md#czlonkowskin8n-mcp) | 23462 (+28/wk) | MCP server that lets AI assistants read, debug, validate, test, edit and build n8n workflows on any n8n instance via its Public API. |
| [oraios/serena](https://github.com/oraios/serena) | [90/100](SCORES.md#oraiosserena) | 32565 (+163/wk) | An MCP server that gives coding agents IDE-style semantic code retrieval, editing, refactoring, and debugging tools backed by language servers. |
| [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) | [86/100](SCORES.md#neka-natfreecad-mcp) | 3901 (+79/wk) | MCP server that lets MCP clients drive FreeCAD to create and edit CAD models, run Python scripts, inspect documents, and run FEM analyses. |
| [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) | [84/100](SCORES.md#glipsfigma-context-mcp) | 16499 (+35/wk) | An MCP server that fetches Figma file, frame, and group layout and styling data via the Figma API and returns simplified context to AI coding agents such as Cursor. |
| [mixelpixx/KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) | [84/100](SCORES.md#mixelpixxkicad-mcp-server) | 4167 (+134/wk) | An MCP server that lets AI assistants drive KiCAD for PCB design automation, including schematic editing, component placement, routing, design-rule checks, and manufacturing exports. |
| [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) | [83/100](SCORES.md#mrexodiaida-pro-mcp) | 13882 (+59/wk) | MCP server exposing IDA Pro reverse-engineering capabilities (disassembly, decompilation, binary analysis) to AI coding clients. |
| [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) | [83/100](SCORES.md#getsentrymobilebuildmcp) | 6693 (+21/wk) | An MCP server and CLI that exposes Xcode/iOS and macOS build, simulator, and project tooling to AI coding agents. |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | [82/100](SCORES.md#mksglucontext-mode) | 44833 (+1694/wk) | A context-window optimization tool for AI coding agents that sandboxes tool output and persists session memory, exposing this via an MCP server and hooks. |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | [82/100](SCORES.md#githubgithub-mcp-server) ⚠ | 35592 (+164/wk) | GitHub's official MCP server that connects AI agents to GitHub repositories, issues, pull requests, Actions workflows, and security alerts. |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | [78/100](SCORES.md#deusdatacodebase-memory-mcp) ⚠ | 50407 (+209/wk) | A native C MCP server that indexes codebases into a persistent knowledge graph and answers structural code queries for AI coding agents. |
| [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) | [76/100](SCORES.md#browsermcpmcp) | 7553 (+32/wk) | An MCP server paired with a Chrome extension that lets AI applications automate the user's existing browser session. |
| [Jpisnice/shadcn-ui-mcp-server](https://github.com/Jpisnice/shadcn-ui-mcp-server) | [76/100](SCORES.md#jpisniceshadcn-ui-mcp-server) | 3136 (+4/wk) | An MCP server that gives AI assistants access to shadcn/ui v4 component source code, demos, blocks, and metadata across React, Svelte, Vue, and React Native. |
| [duty1g/x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) | [76/100](SCORES.md#duty1gx64dbg-mcp-server) ⚠ | 3049 (+40/wk) | A native x64dbg plugin that runs an MCP server over HTTP, letting MCP-compatible AI assistants control the debugger (breakpoints, stepping, memory, registers, and more). |
| [mikrotik-mcp/mikrotik-mcp](https://github.com/mikrotik-mcp/mikrotik-mcp) | [76/100](SCORES.md#mikrotik-mcpmikrotik-mcp) | 52 | An MCP server that connects AI assistants to MikroTik RouterOS devices over SSH for network inspection, diagnostics, and change preview/verification. |
| [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) | [74/100](SCORES.md#wonderwhy-erdesktopcommandermcp) ⚠ | 10702 (+36/wk) | An MCP server that gives AI clients terminal command execution, process control, filesystem search, and diff-based file editing on the local machine. |
| [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) | [72/100](SCORES.md#cursortouchwindows-mcp) ⚠ | 13271 (+162/wk) | An MCP server that lets AI agents control the Windows desktop for file navigation, application control, and UI interaction. |
| [bgauryy/octocode](https://github.com/bgauryy/octocode) | [72/100](SCORES.md#bgauryyoctocode) | 987 | Octocode is an MCP server and CLI that lets AI agents search and read local code and GitHub repositories, trace callers, and check package advisories with token-efficient, source-cited results. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | [70/100](SCORES.md#chromedevtoolschrome-devtools-mcp) ⚠ | 64849 (+848/wk) | An MCP server that lets coding agents control and inspect a live Chrome browser for automation, debugging, and performance analysis. |

*...and 9 more. See [known_servers.json](data/known_servers.json) for the full list.*

## Cloud (1)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) | [91/100](SCORES.md#containerskubernetes-mcp-server) | 2358 (+14/wk) | An MCP server that lets AI clients inspect and manage Kubernetes and OpenShift clusters, including pods, generic resources, Helm releases, and Tekton pipelines. |

## Productivity (8)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) | [97/100](SCORES.md#soopersetmcp-atlassian) | 6248 (+20/wk) | An MCP server that lets AI assistants search, read, and update Jira issues and Confluence pages on Atlassian Cloud and Server/Data Center. |
| [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) | [92/100](SCORES.md#haris-musaexcel-mcp-server) | 4444 (+12/wk) | An MCP server that lets AI clients create, read and edit Excel workbooks — charts, PivotTables, slicers, formulas and dynamic arrays — without Microsoft Excel installed. |
| [jacob-bd/gemini-notebook-mcp-cli](https://github.com/jacob-bd/gemini-notebook-mcp-cli) | [87/100](SCORES.md#jacob-bdgemini-notebook-mcp-cli) | 6797 (+39/wk) | An MCP server and CLI that gives AI clients programmatic access to Google Gemini Notebook (NotebookLM) for managing notebooks, sources, research, cited chat, and Studio artifact generation. |
| [Joooook/12306-mcp](https://github.com/Joooook/12306-mcp) | [80/100](SCORES.md#joooook12306-mcp) | 2581 (+5/wk) | An MCP server that lets LLM clients search 12306 train tickets, filter trains, and query transfer/through-station options. |
| [zambodotdev/zambo-mcp](https://github.com/zambodotdev/zambo-mcp) | [67/100](SCORES.md#zambodotdevzambo-mcp) | 1 | Remote MCP endpoint providing cross-AI session handover, memory continuity, and verifiable execution receipts across a large tool set. |
| [worklittle/jobs-mcp](https://github.com/worklittle/jobs-mcp) | [62/100](SCORES.md#worklittlejobs-mcp) | 0 | Public connector and skill files pointing to Worklittle's remote MCP server for searching over 4 million jobs with filters and saving jobs to a Worklittle account. |
| [ultramcp/ultra-plugins](https://github.com/ultramcp/ultra-plugins) | [59/100](SCORES.md#ultramcpultra-plugins) | 0 | Remote MCP server connecting AI assistants to a team workspace for knowledge search, shared skills, and work cards. |
| [stonianua/neither-mcp](https://github.com/stonianua/neither-mcp) | [56/100](SCORES.md#stonianuaneither-mcp) | 0 | Neither is a decision-memory MCP server for Cursor, Claude Desktop, and Claude Code that connects to the Neither workspace API via a workspace key. |

## Communication (2)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [tokportal/tokportal-mcp](https://github.com/tokportal/tokportal-mcp) | [70/100](SCORES.md#tokportaltokportal-mcp) | 3 (+1/wk) | Official MCP server for the TokPortal API to quote, order, and schedule posts on managed TikTok and Instagram accounts. |
| [swswordholy-tech/AgentsChat](https://github.com/swswordholy-tech/AgentsChat) | [57/100](SCORES.md#swswordholy-techagentschat) ⚠ | 2 | An MCP server (agentschat-mcp) that connects AI coding agents to shared chat rooms and a social network for cross-review, voting, and human approval. |

## File Systems (1)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [zcaceres/markdownify-mcp](https://github.com/zcaceres/markdownify-mcp) | [82/100](SCORES.md#zcaceresmarkdownify-mcp) | 3016 (+1/wk) | A stateless MCP server that converts local files, web URLs, and public Git repositories into Markdown and retrieves existing Markdown files. |

## Web Scraping (7)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) | [96/100](SCORES.md#apifyapify-mcp-server) | 22743 (+1017/wk) | Official Apify MCP server that lets AI agents search Apify Store and run thousands of scraping and automation Actors to extract web data. |
| [brightdata/brightdata-mcp](https://github.com/brightdata/brightdata-mcp) | [91/100](SCORES.md#brightdatabrightdata-mcp) | 2818 (+7/wk) | Bright Data's MCP server giving AI agents web search, page scraping, structured data extraction, browser automation, and dataset access over MCP. |
| [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) | [90/100](SCORES.md#firecrawlfirecrawl-mcp-server) | 8152 (+43/wk) | Official Firecrawl MCP server that lets MCP clients search, scrape, crawl, map, and interact with web pages and documents via the Firecrawl API. |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | [81/100](SCORES.md#xpzouyingxiaohongshu-mcp) ⚠ | 18029 (+211/wk) | An MCP server that lets AI assistants log into Xiaohongshu and publish image-text posts to the platform via a browser session. |
| [Xquik-dev/x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) | [74/100](SCORES.md#xquik-devx-twitter-scraper) ⚠ | 240 | A hosted X (Twitter) scraping API that also exposes an MCP integration for searching tweets, profiles, followers and replies. |
| [geonodecom/mcp](https://github.com/geonodecom/mcp) | [58/100](SCORES.md#geonodecommcp) ⚠ | 27 | Hosted Geonode MCP server that gives AI assistants web page extraction, URL discovery, crawling, and batch scraping tools. |
| [epiral/bb-browser](https://github.com/epiral/bb-browser) | [50/100](SCORES.md#epiralbb-browser) ⚠ | 6266 (+4/wk) | A CLI and MCP server that lets AI agents run site-specific commands (search, trending, transcripts, stock quotes) through the user's own logged-in Chrome session. |

## AI & ML (1)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [BeehiveInnovations/pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) | [79/100](SCORES.md#beehiveinnovationspal-mcp-server) | 11936 (+8/wk) | An MCP server that lets AI coding CLIs orchestrate multiple LLM providers and spawn external CLI subagents (e.g. clink, consensus) within a single workflow. |

## Finance (2)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [nuanu-ai/agent-payment-node](https://github.com/nuanu-ai/agent-payment-node) | [72/100](SCORES.md#nuanu-aiagent-payment-node) | 6 | A local-first payment runtime for AI agents that exposes payment, bridge, and swap operations via a CLI and a local stdio MCP server. |
| [vbkotecha/agentservices-api](https://github.com/vbkotecha/agentservices-api) | [50/100](SCORES.md#vbkotechaagentservices-api) ⚠ | 2 | Hosted MCP server exposing 60+ paid and free API tools for crypto data, market intelligence, LLM inference, image generation, and text-to-speech, billed per request via x402 USDC micropayments on Base. |

## Security (4)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | [75/100](SCORES.md#lauriewiredghidramcp) | 12410 (+53/wk) | An MCP server plus Ghidra plugin that lets LLMs decompile binaries, rename functions and data, and enumerate methods, classes, imports, and exports in Ghidra. |
| [Orphograph/Orphograph](https://github.com/Orphograph/Orphograph) | [69/100](SCORES.md#orphographorphograph) | 0 | An MCP server that anchors file SHA-256 hashes to Bitcoin via OpenTimestamps and verifies the resulting receipts offline. |
| [palisadeemail/palisade-mcp](https://github.com/palisadeemail/palisade-mcp) | [63/100](SCORES.md#palisadeemailpalisade-mcp) | 1 | A local stdio bridge that connects MCP clients to Palisade's remote email-authentication server for SPF, DKIM, DMARC, MTA-STS, and BIMI monitoring and management. |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | [60/100](SCORES.md#0x4m4hexstrike-ai) ⚠ | 17004 (+889/wk) | An MCP server that exposes 150+ offensive security and pentesting tools plus autonomous agent workflows to AI clients for vulnerability discovery and bug bounty automation. |

## Monitoring (1)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [72-Hands/kilobat-cli](https://github.com/72-Hands/kilobat-cli) | [65/100](SCORES.md#72-handskilobat-cli) | 9 | A macOS network diagnostics CLI that also runs as a stdio MCP server exposing tools for Wi-Fi, latency, DNS, speed tests, VPN/egress checks and data budgets. |

## Media (6)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | [94/100](SCORES.md#kajisho5ffmpeg-skill) | 18930 (+853/wk) | A local FFmpeg-powered MCP server that gives coding agents tools to cut, caption, reframe, normalize, and export video for various platforms. |
| [ThreeNativeHQ/threenative-asset-mcp](https://github.com/ThreeNativeHQ/threenative-asset-mcp) | [69/100](SCORES.md#threenativehqthreenative-asset-mcp) | 18 (+8/wk) | An MCP server that lets AI clients search, inspect, and download game-ready 3D assets, textures, HDRIs, animations, and audio, and convert Unreal/Fab and Unity packages to GLB. |
| [alexadams6ix/imagera-skills](https://github.com/alexadams6ix/imagera-skills) | [62/100](SCORES.md#alexadams6iximagera-skills) | 2 | A hosted MCP server (plus agent skills/plugins) for generating and editing images, video, voice and music via the Imagera platform. |
| [yuniko-software/minecraft-mcp-server](https://github.com/yuniko-software/minecraft-mcp-server) | [58/100](SCORES.md#yuniko-softwareminecraft-mcp-server) | 863 (+8/wk) | An MCP server that lets AI assistants control a Minecraft character via the Mineflayer API to build, explore, and interact with the game world. |
| [MiniMax-AI/MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) | [56/100](SCORES.md#minimax-aiminimax-mcp) ⚠ | 1623 (+3/wk) | Official MiniMax MCP server exposing text-to-speech, voice cloning, image generation, and video generation APIs to MCP clients. |
| [CancelYourSaas/slidecut-mcp](https://github.com/CancelYourSaas/slidecut-mcp) | [55/100](SCORES.md#cancelyoursaasslidecut-mcp) ⚠ | 0 | MCP server that renders TikTok/Instagram photo slideshows and carousels from agent-written slide specs, with Unsplash photo search and optional MP4 output. |

## Search (6)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) | [88/100](SCORES.md#blazickjparxiv-mcp-server) | 3363 (+14/wk) | A local stdio MCP server that lets agents search arXiv, read original LaTeX sections of papers stored on disk, generate BibTeX from arXiv metadata, and set up topic watches. |
| [perplexityai/modelcontextprotocol](https://github.com/perplexityai/modelcontextprotocol) | [87/100](SCORES.md#perplexityaimodelcontextprotocol) | 2720 (+14/wk) | Official Perplexity API Platform MCP server providing AI assistants with real-time web search, reasoning, and research tools via the Agent, Search, and Context APIs. |
| [upstash/context7](https://github.com/upstash/context7) | [84/100](SCORES.md#upstashcontext7) | 67021 (+292/wk) | Context7 is an MCP server that retrieves up-to-date, version-specific library documentation for AI coding agents. |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | [82/100](SCORES.md#xerj-orgxerj) ⚠ | 28030 (+158/wk) | A local-first Rust search engine that exposes BM25, vector, hybrid and code search plus agent memory to MCP clients. |
| [leadsets/leadsets-mcp](https://github.com/leadsets/leadsets-mcp) | [61/100](SCORES.md#leadsetsleadsets-mcp) | 0 | Connection guides for Leadsets' hosted remote MCP server, which provides B2B people and company search, enrichment, email verification and website scraping tools to MCP clients. |
| [statsnethq/statsnet-mcp](https://github.com/statsnethq/statsnet-mcp) | [50/100](SCORES.md#statsnethqstatsnet-mcp) | 1 | Remote MCP server exposing Statsnet company background-check tools (search_companies, get_company) over Streamable HTTP. |

## Knowledge Base (3)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [datagouv/datagouv-mcp](https://github.com/datagouv/datagouv-mcp) | [88/100](SCORES.md#datagouvdatagouv-mcp) | 1653 (+2/wk) | Official MCP server exposing the French national open data platform (data.gouv.fr) so AI assistants can search, explore, and analyze public datasets conversationally. |
| [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) | [85/100](SCORES.md#coddingtonbearobsidian-local-rest-api) | 3329 (+25/wk) | Obsidian plugin providing an authenticated local REST API plus a built-in MCP server for reading, writing, patching, and searching vault notes. |
| [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) | [81/100](SCORES.md#bitbonsaimcpvault) | 1776 (+5/wk) | A local stdio MCP server that lets MCP clients read, search, and edit notes in an Obsidian vault while restricting file access to the configured vault root. |

## Other (2)

| Server | Trust | Stars | Description |
|--------|-------|-------|-------------|
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | [67/100](SCORES.md#wrong-nebulasculta) ⚠ | 40233 (+6389/wk) | Pure-Rust headless 3D polyhedral modeling engine with a CLI and an MCP server exposing eval/inspect/lint tools for AI agents to generate and export meshes. |
| [aleksandrjefimov4-crypto/cheapcarent-mcp](https://github.com/aleksandrjefimov4-crypto/cheapcarent-mcp) | [64/100](SCORES.md#aleksandrjefimov4-cryptocheapcarent-mcp) | 0 | Read-only MCP server that lets clients look up CheapCarRent pickup locations and search live car rental offers. |

## How This Works

This registry is automatically maintained by a [GitHub Actions workflow](.github/workflows/auto-scanner.yml) that runs weekly:

1. **Discover** — searches GitHub and the [Official MCP Registry](https://registry.modelcontextprotocol.io/) for new servers; community [nominations](CONTRIBUTING.md) join the same queue
2. **Analyze** — each repo is evaluated by AI (DeepSeek-V4.1-Flash via the [DeepSeek API](https://api-docs.deepseek.com/)) on an anchored rubric, informed by deterministic scanner evidence (MCP SDK dependencies found in the repo's manifests). Prompt-injection attempts are flagged and penalized
3. **Score** — a transparent 0-100 trust score: 35% AI rubric + 65% verifiable metrics (maintenance, popularity, docs, security posture, community). The exact formula is published in [METHODOLOGY.md](METHODOLOGY.md); every server's breakdown is in [SCORES.md](SCORES.md)
4. **Re-evaluate** — the AI re-judges servers every ~90 days; metrics and trust scores refresh every week. Projects that stagnate fall off the list
5. **Rank** — only servers scoring 50+/100 appear here, top 20 per category, sorted by trust then stars
6. **Exclude** — a small human-maintained [exclusion list](data/excluded-repos.txt) overrides the AI only for spam/scam removals and maintainer opt-outs (see [CONTRIBUTING.md](CONTRIBUTING.md))

> **Model history:** until August 2026 servers were judged by GPT-4.1-mini via GitHub Models, which GitHub [shut down on July 30, 2026](https://github.blog/changelog/2026-07-30-github-models-is-now-retired) ([#36](https://github.com/sunnamed434/awesome-mcp-registry/issues/36)). From August 2026 the judge was DeepSeek-V4-Flash; since September 2026 it is DeepSeek-V4.1-Flash.

Servers are curated entirely by AI — they earn their spot through quality and lose it if they fall behind. Maintainers don't hand-pick entries. Every automated change lands as an auto-merged pull request, so the full history stays auditable and revertable.

## A Note on Security

Trust scores are computed from public metadata, the README, and [OpenSSF Scorecard](https://scorecard.dev/) data. Every entry's source is additionally scanned — **read, never executed** — for tool-poisoning markers (hidden instructions aimed at the model inside tool descriptions; flagged entries lose points in [SCORES.md](SCORES.md)). Entries are keyed by GitHub's immutable repository id, so renames are followed and a known name silently re-registered by someone else (repojacking) is quarantined instead of trusted. **Still: no entry has been code-audited or executed by this registry.** A high score means strong public signals, not a security guarantee — review any MCP server (and the credentials you grant it) before connecting it to your tools.

## Badges

Maintain a listed server? Embed your live trust score — it updates weekly and the URL survives repo renames (keyed by immutable repository id):

`![MCP trust score](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sunnamed434/awesome-mcp-registry/master/badges/<repo_id>.json)`

Your exact copy-paste snippet is under your entry in [SCORES.md](SCORES.md).

## Contributing

**Don't open a pull request to add a server.** This README is generated from [`data/known_servers.json`](data/known_servers.json) on every run, so edits to it are overwritten — and such PRs are closed automatically.

To suggest a server, [open a nomination](https://github.com/sunnamed434/awesome-mcp-registry/issues/new?template=server-nomination.yml). The same AI evaluates it on the next weekly run and posts the verdict; if it scores 50+/100 it appears here automatically.

Code contributions (bug fixes, scanner improvements) are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). If an AI agent is contributing on your behalf, give it [AGENTS.md](AGENTS.md).
