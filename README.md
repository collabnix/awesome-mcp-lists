# Awesome MCP Lists [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, community-driven list of **containerised MCP servers, clients, and toolkits** - the building blocks that connect AI assistants to the tools, data, and services you already use.

[![GitHub stars](https://img.shields.io/github/stars/collabnix/awesome-mcp-lists.svg?style=flat-square)](https://github.com/collabnix/awesome-mcp-lists/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/collabnix/awesome-mcp-lists.svg?style=flat-square)](https://github.com/collabnix/awesome-mcp-lists/network)
[![GitHub contributors](https://img.shields.io/github/contributors/collabnix/awesome-mcp-lists.svg?style=flat-square)](https://github.com/collabnix/awesome-mcp-lists/graphs/contributors)
[![GitHub last commit](https://img.shields.io/github/last-commit/collabnix/awesome-mcp-lists.svg?style=flat-square)](https://github.com/collabnix/awesome-mcp-lists/commits/main)
[![GitHub issues](https://img.shields.io/github/issues/collabnix/awesome-mcp-lists.svg?style=flat-square)](https://github.com/collabnix/awesome-mcp-lists/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: CC0](https://img.shields.io/badge/license-CC0-blue.svg?style=flat-square)](LICENSE)
[![Docker MCP](https://img.shields.io/badge/Docker-MCP-2496ED.svg?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

<!-- STATS:START -->
**📦 800+ listed projects** &nbsp;·&nbsp; **🗂️ 25+ categories** &nbsp;·&nbsp; **🐳 100+ Docker MCP Toolkit servers** &nbsp;·&nbsp; **🤝 community-curated**
<!-- STATS:END -->

The **[Model Context Protocol (MCP)](https://modelcontextprotocol.io)** is an open standard that lets AI assistants securely connect to external tools and data sources. This list collects the best **servers** (which expose tools and data), **clients** (apps that connect to them), and **toolkits** (SDKs, frameworks, and utilities for building your own).

> 🔎 **Prefer to browse and search visually?** Try the web version → **[collabnix.github.io/awesome-mcp-lists](https://collabnix.github.io/awesome-mcp-lists/)**
>
> ➕ **Want to add a project?** It takes one line - see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## Table of Contents

- [🧩 MCP Servers](#mcp-servers)
  - [DevOps & Infrastructure](#devops--infrastructure)
  - [Database & Storage](#database--storage)
  - [Web & Content](#web--content)
  - [Integrations & APIs](#integrations--apis)
  - [AI & Machine Learning](#ai--machine-learning)
  - [Security & Authentication](#security--authentication)
  - [Development Tools](#development-tools)
  - [Communication](#communication)
  - [Knowledge Management](#knowledge-management)
  - [Multimedia & Design](#multimedia--design)
- [💻 MCP Clients](#mcp-clients)
  - [Desktop Applications](#desktop-applications)
  - [Mobile Applications](#mobile-applications)
  - [IDE Extensions](#ide-extensions)
  - [Command Line Tools](#command-line-tools)
  - [Web Applications](#web-applications)
- [🧰 MCP Toolkits](#mcp-toolkits)
  - [SDKs & Libraries](#sdks--libraries)
  - [Frameworks](#frameworks)
  - [Testing Tools](#testing-tools)
  - [Utilities](#utilities)
  - [Hosting Solutions](#hosting-solutions)
  - [Templates](#templates)
- [🤖 Agent Development Frameworks](#agent-development-frameworks)
- [🧬 Language-Specific SDKs](#language-specific-sdks)
- [🐳 Docker MCP Toolkit](#docker-mcp-toolkit)
- [🤝 Contributing](#contributing)
- [📄 License](#license)

## MCP Servers

MCP servers expose tools, data, and capabilities to AI assistants. Browse by category below.

> **⭐ Featured**
> - [Helium MCP](https://github.com/connerlambden/helium-mcp) - Real-time news with 37-dimension bias scoring, ML options pricing, and live market data. [Interactive demo](https://connerlambden.github.io/helium-news-explorer/) · [REST API](https://heliumtrades.com/mcp-page/)
> - [HostDeFi](https://hostdefi.com) - free token-safety scanner grading tokens A+–F from on-chain checks (mint/freeze authority, liquidity, holder concentration) across Solana + 7 EVM chains. Keyless REST API, hosted MCP, x402 endpoints.

### DevOps & Infrastructure

MCP servers for managing infrastructure, containers, and DevOps workflows.

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | github | Manage GitHub repositories and perform Git operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/github.md) |
| 2 | docker | Integrate with Docker to manage containers, images, and networks | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/docker.md) |
| 3 | kubernetes | Orchestrate and manage containerized applications with Kubernetes | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/kubernetes.md) |
| 4 | gitlab | Interact with GitLab repositories and CI/CD pipelines | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gitlab.md) |
| 5 | circleci | Manage CI/CD pipelines and workflows in CircleCI | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/circleci.md) |
| 6 | **AWS Comprehensive** | Complete AWS service integration suite (20+ services) | [AWS Labs](https://github.com/awslabs/mcp) |
| 7 | **Terraform** | Infrastructure as Code management | [Docker Hub](https://hub.docker.com/r/hashicorp/terraform-mcp-server) |
| 8 | pulumi | Infrastructure as code platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/pulumi.md) |
| 9 | heroku | Cloud platform as a service (PaaS) | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/heroku.md) |
| 10 | jetbrains | Integrate with JetBrains IDEs and tools | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/jetbrains.md) |
| 11 | **github-mcp-server** | GitHub's official MCP server for repository and workflow management | [GitHub](https://github.com/github/github-mcp-server) |
| 12 | **mcp-context-forge** | AI Gateway, registry, and proxy for MCP, A2A, and REST/gRPC APIs with unified endpoint and centralized discovery | [GitHub](https://github.com/IBM/mcp-context-forge) |
| 13 | **toolhive** | Enterprise-grade platform for running and managing MCP servers | [GitHub](https://github.com/stacklok/toolhive) |
| 14 | **MCPJungle** | Self-hosted MCP Gateway for AI agents | [GitHub](https://github.com/mcpjungle/MCPJungle) |
| 15 | **mcp-server-kubernetes** | MCP Server for Kubernetes management commands | [GitHub](https://github.com/Flux159/mcp-server-kubernetes) |
| 16 | **kubectl-mcp-server** | MCP server for Kubernetes via kubectl - install with npx or pip | [GitHub](https://github.com/rohitg00/kubectl-mcp-server) |
| 17 | **apify-mcp-server** | Extract data from social media, search engines, maps, and any website using Apify scrapers via MCP | [GitHub](https://github.com/apify/apify-mcp-server) |
| 18 | **TrendRadar** | ⭐AI-driven public opinion & trend monitor with multi-platform aggregation, RSS, and smart alerts.🎯 告别信息过载，你的 AI 舆情监控助手与热点筛选工具！聚合多平台热点 +  RSS 订阅，支持关键词精准筛选。AI 智能筛选新闻 + AI 翻译 +  AI 分析简报直推手机，也支持接入 MCP 架构，赋能 AI 自然语言对话分析、情感洞察与趋势预测等。支持 Docker ，数据本地/云端自持。集成微信/飞书/钉钉/Telegram/邮件/ntfy/bark/slack 等渠道智能推送。 | [GitHub](https://github.com/sansan0/TrendRadar) |
| 19 | **nginx-ui** | Yet another WebUI for Nginx | [GitHub](https://github.com/0xJacky/nginx-ui) |
| 20 | **Dark-Moon** | Open source (GPL-3.0) autonomous AI penetration testing platform and MCP host that orchestrates offensive tools across web, API, Active Directory and Kubernetes, with proof of exploitation and a local Privacy Gateway. | [GitHub](https://github.com/ASCIT31/Dark-Moon) |
| 21 | **hexstrike-ai** | HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities. | [GitHub](https://github.com/0x4m4/hexstrike-ai) |
| 22 | **firecrawl-mcp-server** | 🔥 Official Firecrawl MCP Server - Adds powerful web scraping and search to Cursor, Claude and any other LLM clients. | [GitHub](https://github.com/firecrawl/firecrawl-mcp-server) |
| 23 | **csharp-sdk** | The official C# SDK for Model Context Protocol servers and clients. Maintained in collaboration with Microsoft. | [GitHub](https://github.com/modelcontextprotocol/csharp-sdk) |
| 24 | **kubefwd** | Bulk port forwarding Kubernetes services for local development. | [GitHub](https://github.com/txn2/kubefwd) |
| 25 | **bifrost** | Fastest enterprise AI gateway (50x faster than LiteLLM) with adaptive load balancer, cluster mode, guardrails, 1000+ models support & <100 µs overhead at 5k RPS. | [GitHub](https://github.com/maximhq/bifrost) |
| 26 | **metamcp** | MCP Aggregator, Orchestrator, Middleware, Gateway in one docker | [GitHub](https://github.com/metatool-ai/metamcp) |
| 27 | **Unity-MCP** | AI Skills, MCP Tools, and CLI for Unity Engine. Full AI develop and test loop. Use cli for quick setup. Efficient token usage, advanced tools. Any C# method may be turned into a tool by a single line. Works with Claude Code, Gemini, Copilot, Cursor and any other absolutely for free. | [GitHub](https://github.com/IvanMurzak/Unity-MCP) |
| 28 | **holaOS** | The agent environment for long-horizon work, continuity, and self-evolution. | [GitHub](https://github.com/holaboss-ai/holaOS) |
| 29 | **minima** | On-premises conversational RAG with configurable containers | [GitHub](https://github.com/dmayboroda/minima) |
| 30 | **scira-mcp-chat** | A minimalistic MCP client with a good feature set. | [GitHub](https://github.com/zaidmukaddam/scira-mcp-chat) |
| 31 | **context-space** | Ultimate Context Engineering Infrastructure, starting from MCPs and Integrations | [GitHub](https://github.com/context-space/context-space) |
| 32 | **notion-mcp-server** | Official Notion MCP Server | [GitHub](https://github.com/makenotion/notion-mcp-server) |
| 33 | **mcp-server** | An MCP server for interacting with the Financial Datasets stock market API. | [GitHub](https://github.com/financial-datasets/mcp-server) |
| 34 | **kubernetes-mcp-server** | Model Context Protocol (MCP) server for Kubernetes and OpenShift | [GitHub](https://github.com/containers/kubernetes-mcp-server) |
| 35 | **terraform-mcp-server** | The Terraform MCP Server provides seamless integration with Terraform ecosystem, enabling advanced automation and interaction capabilities for Infrastructure as Code (IaC) development. | [GitHub](https://github.com/hashicorp/terraform-mcp-server) |
| 36 | **awesome-devops-mcp-servers** | A curated list of awesome MCP servers focused on DevOps tools and capabilities. | [GitHub](https://github.com/rohitg00/awesome-devops-mcp-servers) |
| 37 | **KiCAD-MCP-Server** | KiCAD MCP is a Model Context Protocol (MCP) implementation that enables Large Language Models (LLMs) like Claude to directly interact with KiCAD for printed circuit board design. | [GitHub](https://github.com/mixelpixx/KiCAD-MCP-Server) |
| 38 | **Find MCP** | Search 17,000+ MCP servers from the official MCP registry - remote Streamable HTTP (catalog.agentage.io/mcp, no auth for search) or stdio (npx @agentage/find-mcp) | [GitHub](https://github.com/agentage/find-mcp) |
| 39 | **SandBase Harness** | Local-first MCP bridge and agent runtime for governed sessions, approvals, credentials, audit/replay, and sandboxed execution through local, Docker, Kubernetes, or self-hosted worker backends | [GitHub](https://github.com/sandbaseai/sandbase-harness) |
| 40 | **worldmonitor** | Real-time global intelligence dashboard. AI-powered news aggregation, geopolitical monitoring, and infrastructure tracking in a unified situational awareness interface | [GitHub](https://github.com/koala73/worldmonitor) |
| 41 | **python-sdk** | The official Python SDK for Model Context Protocol servers and clients | [GitHub](https://github.com/modelcontextprotocol/python-sdk) |
| 42 | **typescript-sdk** | The official TypeScript SDK for Model Context Protocol servers and clients | [GitHub](https://github.com/modelcontextprotocol/typescript-sdk) |
| 43 | **openstatus** | 🫖 Status page with uptime monitoring & API monitoring as code   🫖 | [GitHub](https://github.com/openstatusHQ/openstatus) |
| 44 | **ha-mcp** | The Unofficial and Awesome Home Assistant MCP Server | [GitHub](https://github.com/homeassistant-ai/ha-mcp) |
| 45 | **ghidra-mcp** | Ghidra MCP Server - 200+ MCP tools for AI-powered reverse engineering. GUI plugin + headless server, lazy tool loading, convention enforcement, batch operations, Ghidra Server integration, and Docker deployment. | [GitHub](https://github.com/bethington/ghidra-mcp) |
| 46 | **radar** | The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster audits - all in one Go binary. | [GitHub](https://github.com/skyhook-io/radar) |
| 47 | **jcodemunch-mcp** | Cut AI token costs 95%+ on code exploration. The leading MCP server for precise, symbol-level GitHub code retrieval via tree-sitter AST. Works with Claude Code, Cursor & any MCP client. 313B+ tokens saved. | [GitHub](https://github.com/jgravelle/jcodemunch-mcp) |
| 48 | **AssetOpsBench** | AssetOpsBench - Industry 4.0: A unified benchmark and framework for building, orchestrating, and evaluating domain-specific AI agents for Industry 4.0 asset operations and maintenance, with 460+ scenarios, 5 specialist agents (IoT, FMSR, TSFM, Work Order,...), and multi-agent orchestration blueprints (MetaAgent, AgentHive) over MCP. | [GitHub](https://github.com/IBM/AssetOpsBench) |
| 49 | **arc-kit** | The Enterprise Architecture Governance Harness - strategy, architecture, delivery, and assurance using AI coding assistants | [GitHub](https://github.com/tractorjuice/arc-kit) |
| 50 | **matlab-mcp-server** | Run MATLAB® using AI applications with the official MATLAB MCP Server from MathWorks®. This MCP server for MATLAB supports a wide range of coding agents like Claude Code® and Visual Studio® Code. | [GitHub](https://github.com/matlab/matlab-mcp-server) |
| 51 | **cve-mcp-server** | Production-grade MCP server giving Claude 27 security intelligence tools across 21 APIs - CVE lookup, EPSS scoring, CISA KEV, MITRE ATT&CK, Shodan, VirusTotal, and more. | [GitHub](https://github.com/mukul975/cve-mcp-server) |
| 52 | **Cohesivity** | cohesivity.ai offers free agent native backend services. Anonymous account (no-signup) to get started through MCP or API. Hosting, postgres, email, storage, containers, LLMs, voice and third-party APIs. Includes free tiers and 5 USD/mo in AI and Search credits. Top-ups through x402. | [GitHub](https://github.com/cohesivity-org/cohesivity-plugin) |
| 53 | **docker-android** | Android in docker solution with noVNC supported, video recording, mcp server and AI-agent | [GitHub](https://github.com/budtmo/docker-android) |
| 54 | **drawio-skill** | Agent skill that turns natural language, code, Terraform/K8s, SQL, OpenAPI, AsyncAPI, Protobuf and GraphQL sources into editable, tested draw.io architecture diagrams: incremental sync, multi-view projection, drift diff, CI architecture tests, whiteboard derasterize, interactive HTML/PPTX/Mermaid exports. | [GitHub](https://github.com/Agents365-ai/drawio-skill) |
| 55 | **Graft** | Turbocharge Claude Code, Cursor, Codex, Gemini & every coding agent: faster, cheaper, with contextual understanding specific to your codebase. | [GitHub](https://github.com/trailhq/Graft) |
| 56 | **mcp-for-blender** | Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation. | [GitHub](https://github.com/ahujasid/mcp-for-blender) |
| 57 | **tyk** | Open Source API and AI Gateway supporting REST, GraphQL, TCP, gRPC and MCP (Model Context Protocol) | [GitHub](https://github.com/TykTechnologies/tyk) |
| 58 | **zotero-mcp** | Zotero MCP: Connects your Zotero research library with Claude and other AI assistants via the Model Context Protocol to discuss papers, get summaries, analyze citations, and more. | [GitHub](https://github.com/54yyyu/zotero-mcp) |
| 59 | **wslmanager** | GUI for the Windows Subsystem for Linux - and native Linux/macOS VMs on Mac. Install, back up, move and configure distros without CLI flags; AI assistant with tools, MCP server for agents, remote WSL over SSH. | [GitHub](https://github.com/bostrot/wslmanager) |
| 60 | **atlassian-mcp-server** | Official remote MCP server for Atlassian. Securely connect Jira, Confluence, Jira Service Management, Bitbucket, and Compass to Claude, ChatGPT, Cursor, VS Code, and other AI tools using OAuth 2.1 or API tokens. | [GitHub](https://github.com/atlassian/atlassian-mcp-server) |
| 61 | **SolidPing** | Self-hostable uptime monitor with a built-in MCP server: create, run and diagnose checks across 43 types, read results and incidents, manage status pages and maintenance windows. Remote (OAuth 2.1) or stdio. | [GitHub](https://github.com/fclairamb/solidping) |
| 62 | **Croncool** | Hosted OAuth MCP for scheduled jobs, execution history, workflows, webhook health and confirmed run-now actions. | [Config](https://github.com/croncool/claude-plugin) · [Docs](https://www.cron.cool/developers/#mcp) |
| 63 | **pdf-merge-split-stamp** | Merge, split, extract, rotate, reorder and stamp PDF pages from your AI chat, all offline. Deterministic, with no upload and no cloud dependency. | [GitHub](https://github.com/theluckystrike/mcp-servers/tree/main/servers/pdf) |
| 64 | **invoice-pdf-billing** | Create PDF invoices from your AI chat: clients, numbering, VAT, overdue reports. All data is local, so billing data never leaves the host. | [GitHub](https://github.com/theluckystrike/mcp-servers/tree/main/servers/invoice) |
| 65 | **time-tracker-timesheet** | Track billable time from your AI chat: timers, entries, reports, CSV export. All data stays local, useful for freelancers and consultancies billing hours. | [GitHub](https://github.com/theluckystrike/mcp-servers/tree/main/servers/time-tracker) |
| 66 | **spinnaker-mcp** | MCP server for any Spinnaker instance through the Gate API: 37 tools for applications, pipelines, executions, deployment strategies and infrastructure, with a read-only toolset. Docker image `drumsergio/spinnaker-mcp`. | [GitHub](https://github.com/GeiserX/spinnaker-mcp) |
| 67 | **Trail-Code** | Turbocharge Claude Code, Cursor, Codex, Gemini & every coding agent: faster, cheaper, with contextual understanding specific to your codebase. | [GitHub](https://github.com/trailhq/Trail-Code) |
| 68 | **dashboard-icons** | 3,400+ curated icons and logos for dashboards and AI agents. SVG, PNG and WEBP on a free CDN, plus an MCP server for Claude Code, Codex, ChatGPT, Cursor, Hermes and OpenClaw. | [GitHub](https://github.com/homarr-labs/dashboard-icons) |
| 69 | **AiSOC** | Open-source AI Security Operations Center: alert fusion, LLM-agent triage, MITRE ATT&CK investigation, and a replayable decision ledger for every agent step. Self-hostable, runs with no API keys, MIT licensed. Ships an MCP server for Claude, Cursor and Continue. | [GitHub](https://github.com/beenuar/AiSOC) |
| 70 | **mcp-server-cloudflare** | Product specific Cloudflare MCP servers | [GitHub](https://github.com/cloudflare/mcp-server-cloudflare) |
| 71 | **deed.page** | Publish an HTML file, a static folder (tarball) or a JSON file map to a permanent `https://{slug}.deed.page/` URL, then update, roll back versions or attach a custom domain. Hosted Streamable HTTP MCP `https://deed.page/mcp` with 24 tools; no account or auth to publish, the first publish returns an owner token for updates. | [Docs](https://deed.page/docs) · [Skill](https://github.com/f-o-x11/deed-page-skill) |
| 72 | **TREK** | The most complete open-source travel planner: real-time collaboration, bookings, budgets, packing lists, journals, offline PWA, SSO and an AI-ready MCP server, with planet-wide place search and routing built in. | [GitHub](https://github.com/liketrek/TREK) |
| 73 | **Kilobat CLI** | Local stdio MCP server for macOS network diagnostics: DNS, latency, route inspection and host connectivity checks; GPL-3.0-only, macOS 14+ and Xcode 16+ for source installation | [GitHub](https://github.com/seifip/kilobat-cli) |
| 74 | **12happy MCP** | Stdio MCP server (`npx -y 12happy-mcp`) for 12happy uptime monitoring: create, pause and check monitors on demand, read uptime reports, list and acknowledge incidents, start maintenance windows; MIT, needs a 12happy API key | [GitHub](https://github.com/12happyhq/12happy-mcp) |
| 75 | **last30days-skill** | The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources. | [GitHub](https://github.com/mvanhorn/last30days-skill) |
| 76 | **spree** | Open Source Platform for DTC, B2B Commerce, Marketplaces & Omnichannel. REST APIs, TypeScript SDKs, and production-ready Next.js storefront. Self-host it. Own your data. No vendor lock-in. Zero platform fees. | [GitHub](https://github.com/spree/spree) |
| 77 | **coral** | Execution rails for agents. Equip your AI to work with sensitive enterprise systems. Give agents precise permissions and custom tools that work faster with fewer tokens. | [GitHub](https://github.com/withcoral/coral) |
| 78 | **alpaca-mcp-server** | Alpaca’s official MCP Server lets you trade stocks, ETFs, crypto, and options, run data analysis, and build strategies in plain English directly from your favorite LLM tools and IDEs | [GitHub](https://github.com/alpacahq/alpaca-mcp-server) |

### Database & Storage

MCP servers for accessing and managing databases and storage solutions.

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | postgres | Interact with PostgreSQL databases | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/postgres.md) |
| 2 | **MongoDB** | MongoDB database integration | [Docker Hub](https://hub.docker.com/r/mongodb/mongodb-mcp-server) |
| 3 | redis | Interact with Redis in-memory data structure store | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/redis.md) |
| 4 | elasticsearch | Search, analyze, and visualize data with Elasticsearch | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/elasticsearch.md) |
| 5 | chroma | Interact with Chroma vector database for embeddings and retrieval | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/chroma.md) |
| 6 | neo4j-server | Graph database server management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neo4j-server.md) |
| 7 | astra-db | Interact with DataStax Astra DB, a cloud-native Cassandra database | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/astra-db.md) |
| 8 | neon | Serverless PostgreSQL database service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neon.md) |
| 9 | **Supabase** | Open source Firebase alternative | [GitHub](https://github.com/supabase/mcp-server-supabase) |
| 10 | tembo | Enhanced PostgreSQL database platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tembo.md) |
| 11 | **mcp-database-connector-lite** | Free, open-source SQLite MCP server with query execution, schema inspection, and data manipulation | [GitHub](https://github.com/tiranmoskovitch-dev/mcp-database-connector-lite) |
| 12 | **mysql_mcp_server** | MCP server that enables secure interaction with MySQL databases | [GitHub](https://github.com/designcomputer/mysql_mcp_server) |
| 13 | **mcp-server-mysql** | Read-only MCP server for MySQL - inspect schemas and execute read-only queries | [GitHub](https://github.com/benborla/mcp-server-mysql) |
| 14 | **mcp-server-qdrant** | Official Qdrant MCP server implementation for vector database integration | [GitHub](https://github.com/qdrant/mcp-server-qdrant) |
| 15 | **mcp-memory-service** | Open-source persistent memory for AI agent pipelines (LangGraph, CrewAI, AutoGen) and Claude | [GitHub](https://github.com/doobidoo/mcp-memory-service) |
| 16 | **XHS-Downloader** | 小红书（XiaoHongShu、RedNote）链接提取/作品采集工具：提取账号发布、收藏、点赞、专辑作品链接；提取搜索结果作品、用户链接；采集小红书作品信息；提取小红书作品下载地址；下载小红书作品文件 | [GitHub](https://github.com/JoeanAmier/XHS-Downloader) |
| 17 | **lamda** |  The most powerful Android RPA agent framework, next generation mobile automation. | [GitHub](https://github.com/firerpa/lamda) |
| 18 | **context-mode** | Context window optimization for AI coding agents. Sandboxes tool output, 98% reduction. 12 platforms | [GitHub](https://github.com/mksglu/context-mode) |
| 19 | **httprunner** | HttpRunner 是一款开源的 API/UI 测试框架，简单易用，功能强大，具有丰富的插件化机制和高度的可扩展能力。 | [GitHub](https://github.com/httprunner/httprunner) |
| 20 | **codebase-memory-mcp** | High-performance code intelligence MCP server. Indexes codebases into a persistent knowledge graph - average repo in milliseconds. 66 languages, sub-ms queries, 99% fewer tokens. Single static binary, zero dependencies. | [GitHub](https://github.com/DeusData/codebase-memory-mcp) |
| 21 | **awesome-openclaw** | A curated list of OpenClaw resources, tools, skills, tutorials & articles. OpenClaw (formerly Moltbot / Clawdbot) - open-source self-hosted AI agent for WhatsApp, Telegram, Discord & 50+ integrations. | [GitHub](https://github.com/SamurAIGPT/awesome-openclaw) |
| 22 | **mongodb-mcp-server** | A Model Context Protocol server to connect to MongoDB databases and MongoDB Atlas Clusters. | [GitHub](https://github.com/mongodb-js/mongodb-mcp-server) |
| 23 | **whodb** | Where data access meets operational intelligence | [GitHub](https://github.com/clidey/whodb) |
| 24 | **prest** | PostgreSQL ➕ REST, low-code, simplify and accelerate development, ⚡ instant, realtime, high-performance on any Postgres application, existing or new, MCP server | [GitHub](https://github.com/prest/prest) |
| 25 | **GoNavi** | High-performance multi-data-source database client - ~30MB, AI & MCP ready, zero Electron bloat. &#124; 高性能多数据源数据库客户端：约 30MB，AI 与 MCP 就绪，告别 Electron 膨胀。 | [GitHub](https://github.com/Syngnat/GoNavi) |
| 26 | **x64dbg-mcp-server** | x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg that exposes the debugger's full functionality over HTTP. Connect any MCP-compatible AI assistant and control x64dbg programmatically: set breakpoints, step through code, read memory, dump registers, and more.  Built with Zig - zero dependencies, single-binary output, cros | [GitHub](https://github.com/duty1g/x64dbg-mcp-server) |
| 27 | **Douyin_TikTok_Download_API** | 🚀 抖音、TikTok 数据采集与无水印视频下载 API，自托管，支持 MCP 调用与 Docker 一键部署。&#124; Self-hosted TikTok & Douyin scraper and no-watermark video downloader - async REST API, MCP server, CLI and web console for posts, profiles, comments and playlists. Self-healing identity pool, PostgreSQL archive, one docker compose up.  | [GitHub](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) |
| 28 | **Prisma MCP Server** | Official hosted MCP server (Streamable HTTP, sign in with a Prisma account) for managing Prisma Postgres databases, running SQL, and managing Prisma Compute deployments and Object Storage | [Docs](https://www.prisma.io/docs/ai/tools/mcp-server) |
| 29 | **RowSafe** | CLI-bundled stdio MCP server for PostgreSQL backup health, migration previews on isolated copies, and opt-in named restore points | [GitHub](https://github.com/rowsafe/rowsafe) |
| 30 | **nightingale** | Open-source, self-hosted alerting for metrics, logs, and databases. Includes a built-in AI agent and MCP server. | [GitHub](https://github.com/ccfos/nightingale) |

### Web & Content

MCP servers for web search, content access, and web automation.

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | brave | Perform web searches using Brave's privacy-focused search engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/brave.md) |
| 2 | notion | Create and manage content in Notion workspaces | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/notion.md) |
| 3 | puppeteer | Automate browser interactions and scrape web content | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/puppeteer.md) |
| 4 | duckduckgo | Privacy-focused web search engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/duckduckgo.md) |
| 5 | firecrawl | Web crawling and content extraction tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/firecrawl.md) |
| 6 | **ContextWire** | Free search API for AI agents with multi-engine support, multiple search profiles, and a remote MCP server (streamable-http). 1,000 free queries/month | [GitHub](https://github.com/keptlive/contextwire-mcp) |
| 7 | **exa-mcp-server** | Official Exa MCP server for web search and web crawling | [GitHub](https://github.com/exa-labs/exa-mcp-server) |
| 8 | **browser-tools-mcp** | Monitor browser logs and console directly from Cursor and other MCP-compatible IDEs | [GitHub](https://github.com/AgentDeskAI/browser-tools-mcp) |
| 9 | **apple-docs-mcp** | MCP server for Apple Developer Documentation - search iOS/macOS/SwiftUI/UIKit docs, WWDC videos, and code examples | [GitHub](https://github.com/kimsungwhee/apple-docs-mcp) |
| 10 | **arxiv-mcp-server** | MCP server for searching and analyzing arXiv papers | [GitHub](https://github.com/blazickjp/arxiv-mcp-server) |
| 11 | **linkedin-mcp-server** | MCP server for accessing LinkedIn profiles, companies, jobs, and performing job searches | [GitHub](https://github.com/stickerdaniel/linkedin-mcp-server) |
| 12 | **browser-use-mcp-server** | MCP server for browser automation - browse the web directly from Cursor and other AI assistants | [GitHub](https://github.com/kontext-dev/browser-use-mcp-server) |
| 13 | **chrome-devtools-mcp** | Chrome DevTools MCP server for coding agents - inspect pages, capture logs, and debug | [GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| 14 | **google_workspace_mcp** | Control Gmail, Calendar, Docs, Sheets, Slides, Chat, Forms, Tasks, and Drive with AI via MCP | [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) |
| 15 | **Scrapling** | 🕷️ An adaptive Web Scraping framework that handles everything from a single request to a full-scale crawl! | [GitHub](https://github.com/D4Vinci/Scrapling) |
| 16 | **UI-TARS-desktop** | The Open-Source Multimodal AI Agent Stack: Connecting Cutting-Edge AI Models and Agent Infra | [GitHub](https://github.com/bytedance/UI-TARS-desktop) |
| 17 | **gpt-researcher** | An autonomous agent that conducts deep research on any data using any LLM providers | [GitHub](https://github.com/assafelovic/gpt-researcher) |
| 18 | **Skill_Seekers** | Convert documentation websites, GitHub repositories, and PDFs into Claude AI skills with automatic conflict detection | [GitHub](https://github.com/yusufkaraaslan/Skill_Seekers) |
| 19 | **Auto-claude-code-research-in-sleep** | ARIS ⚔️ (Auto-Research-In-Sleep) - Lightweight Markdown-only skills for autonomous ML research: cross-model review loops, idea discovery, and experiment automation. No framework, no lock-in - works with Claude Code, Codex, OpenClaw, or any LLM agent. | [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) |
| 20 | **mcp** | Browser MCP is a Model Context Provider (MCP) server that allows AI applications to control your browser | [GitHub](https://github.com/BrowserMCP/mcp) |
| 21 | **deep-research** | Use any LLMs (Large Language Models) for Deep Research. Support SSE API and MCP server. | [GitHub](https://github.com/u14app/deep-research) |
| 22 | **mcpo** | A simple, secure MCP-to-OpenAPI proxy server | [GitHub](https://github.com/open-webui/mcpo) |
| 23 | **grafbase** | The Grafbase GraphQL Federation Gateway | [GitHub](https://github.com/grafbase/grafbase) |
| 24 | **mcp-server-browserbase** | Allow LLMs to control a browser with Browserbase and Stagehand | [GitHub](https://github.com/browserbase/mcp-server-browserbase) |
| 25 | **shadcn-ui-mcp-server** | A mcp server to allow LLMS gain context about shadcn ui component structure,usage and installation,compaitable with react,svelte 5,vue & React Native | [GitHub](https://github.com/Jpisnice/shadcn-ui-mcp-server) |
| 26 | **duckduckgo-mcp-server** | A Model Context Protocol (MCP) server that provides web search capabilities through DuckDuckGo, with additional features for content fetching and parsing. | [GitHub](https://github.com/nickclyde/duckduckgo-mcp-server) |
| 27 | **browser-use-mcp-server** | Browse the web, directly from Cursor etc. | [GitHub](https://github.com/kontext-security/browser-use-mcp-server) |
| 28 | **openagent** | ⚡️next-generation personal AI assistant powered by LLM, RAG and agent loops, supporting computer-use, browser-use and coding agent, demo: https://demo.openagentai.org | [GitHub](https://github.com/the-open-agent/openagent) |
| 29 | **Xquik MCP Server** | X/Twitter data extraction, account monitoring, webhooks, and API exploration via MCP | [GitHub](https://github.com/Xquik-dev/x-twitter-scraper) |
| 30 | **kaitoInfra/twitterapi-io-mcp-server** | Twitter/X data API for AI agents via MCP - tweet search with full operators, profiles, threads, real-time WebSocket streaming, trending topics. Hosted endpoint mcp.twitterapi.io/mcp ([twitterapi.io](https://twitterapi.io)) | [GitHub](https://github.com/kaitoInfra/twitterapi-io-mcp-server) |
| 31 | **QuantDinger** | AI quantitative trading platform for crypto, stocks, and forex with backtesting, live trading, market data, and multi-agent research.vibe-trading ,trading-agents,ai-trader,ai-trading | [GitHub](https://github.com/OpenByteInc/QuantDinger) |
| 32 | **semble** | Fast and Accurate Code Search for Agents. Uses 99% fewer tokens than grep+read | [GitHub](https://github.com/MinishLab/semble) |
| 33 | **nanobot** | Ultra-lightweight, open-source, self-hosted personal AI agent framework in Python with WebUI, tools, memory, MCP, multi-agent workflows, automation, and chat apps | [GitHub](https://github.com/HKUDS/nanobot) |
| 34 | **magic-mcp** | It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/Tailwind components, generate new UI with AI, and publish your own - right from your editor. Magic MCP is now the 21st MCP; this package keeps old configs working. Setup: 21st.dev/mcp | [GitHub](https://github.com/21st-dev/magic-mcp) |
| 35 | **wigolo** | The go-to web for your AI coding agent - local-first search, fetch, crawl & research over MCP. No API keys, no cloud, $0/query. Public beta. | [GitHub](https://github.com/KnockOutEZ/wigolo) |
| 36 | **stealth-browser-mcp** | The only browser automation that bypasses anti-bot systems. AI writes network hooks, clones UIs pixel-perfect via simple chat. | [GitHub](https://github.com/vibheksoni/stealth-browser-mcp) |
| 37 | **video-search-and-summarization** | NVIDIA AI Blueprint for video search and summarization (VSS) is a GPU-accelerated reference architecture for building video analytics agents with real-time verified alerts, visual Q&A, and automated reporting. The VSS Blueprint uses vision language models (VLMs) such as NVIDIA Cosmos, LLMs such as NVIDIA Nemotron, RAG, and NVIDIA NIMs. | [GitHub](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) |
| 38 | **anysearch-mcp-server** | Unified real-time search MCP server supporting general web search, vertical domain search, parallel batch search, and full-page URL content extraction. | [GitHub](https://github.com/anysearch-ai/anysearch-mcp-server) |
| 39 | **Statsnet** | Background check any company in the world: registration, executives, courts and finances. Remote MCP `https://statsnet.co/mcp` · Registry `io.github.usenetstate/statsnet` | [GitHub](https://github.com/usenetstate/statsnet-mcp) |
| 40 | **QuanticData MCP** | Hosted Streamable HTTP MCP for web search, page scraping to Markdown, crawl and URL map, and ready-made site collectors; OAuth 2.1 or API key. Remote MCP `https://api.quanticdata.io/mcp` · Registry `io.github.quantumproxies/quanticdata-mcp`; includes a Dockerfile | [GitHub](https://github.com/quantumproxies/quanticdata-mcp-server) |
| 41 | **waha** | WAHA - WhatsApp HTTP API (REST API) that you can configure in a click! Multiple engines: WEBJS (browser based), NOWEB (websocket nodejs), GOWS (websocket go), WPP (browser) | [GitHub](https://github.com/devlikeapro/waha) |
| 42 | **google-ads-meta-ads-mcp** | Google Ads MCP server + Meta Ads MCP (Facebook Ads MCP) + GA4 + Search Console in one hosted remote MCP for Claude, ChatGPT, Cursor & n8n: 250+ tools, OAuth login, no API keys, approval-gated writes, free. By Ryze AI. | [GitHub](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp) |
| 43 | **vexa** | Open-source meeting transcription API for Google Meet, Microsoft Teams & Zoom. Auto-join bots, real-time WebSocket transcripts, MCP server for AI agents. Self-host or use hosted SaaS. | [GitHub](https://github.com/Vexa-ai/vexa) |
| 44 | **invisible_playwright_mcp** | Playwright MCP server undetected by anti-bots and captchas: AI agent browses the web on anti-detect stealth Firefox, Python, undetected browser automation, scraping, computer use. | [GitHub](https://github.com/feder-cr/invisible_playwright_mcp) |
| 45 | **Apple Docs 2.0 MCP** | Apple developer documentation, Human Interface Guidelines and 1,700 WWDC sessions (2014–2026) with code for coding agents; search with developer.apple.com's own results and an offline index of 336,629 pages. Local stdio via `npx -y apple-docs-2.0-mcp` · Registry `io.github.mishafyi/apple-docs-2.0-mcp` | [GitHub](https://github.com/mishafyi/Apple-Docs-2.0-MCP) |
| 46 | **Polyblog** | Hosted OAuth MCP for multilingual blog articles, topic planning, translation and confirmed publishing changes. | [Config](https://github.com/polyblog-io/claude-plugin) · [Docs](https://www.polyblog.io/developers/#mcp) |
| 47 | **naia GEO Autopilot** | Run GEO analyses, read AI visibility reports, generate content, and manage execution plans with [Naia](https://naia.today). Hosted Streamable HTTP with OAuth or API key; npm stdio bridge available. | [GitHub](https://github.com/arielvdl/naia-mcp-server) |
| 48 | **PDF to MD** | Convert PDFs and scans to Markdown, export Markdown to PDF, and check account usage through a hosted Streamable HTTP MCP server with Bearer API-key authentication. | [Docs](https://pdf-to-md.app/developers) |
| 49 | **chucho** | Hosted vacation rental search with public photos, property details, and direct host booking links. English/Spanish; Streamable HTTP; free, no auth. Endpoint: `https://chucho.ai/chatgpt/mcp` | [Website](https://chucho.ai/chatgpt/) |
| 50 | **CurlShot** | Hosted Streamable HTTP MCP that screenshots any web page, or your own HTML or Markdown, as PNG, JPEG, WebP, PDF or a scrolling MP4/WebM/GIF: full page, CSS-selector element, device presets, dark mode, ad and cookie-banner blocking. Tools `take_screenshot` and `list_devices`; Bearer API key, free plan 100 screenshots/month. Remote MCP `https://curlshot.com/api/mcp` · Registry `io.github.SergiuPogor/curlshot` | [Docs](https://curlshot.com/tools/screenshot-tool-for-ai-agents) |
| 51 | **google-hotels-mcp** | MCP server for Google Hotels, Google Vacation Rentals, and the hotel price calendar — search hotels and rentals by city or map area, cross-OTA rates (Booking.com / Expedia / Agoda / Vrbo), and 3-month daily price calendars via three Apify actors. Python stdio, free install via `uvx`. | [GitHub](https://github.com/huynhtanan/google-hotels-mcp) |
| 52 | **next-ai-draw-io** | Draw and edit draw.io diagrams by chatting with an AI. Web app, desktop app, and an MCP server for Claude Code, Cursor, Codex and VS Code. | [GitHub](https://github.com/DayuanJiang/next-ai-draw-io) |
| 53 | **xerj** | Local-first search engine and MCP server for AI agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora. | [GitHub](https://github.com/xerj-org/xerj) |
| 54 | **appllama-skills** | A builder, not just a researcher. Agent skills that turn top-grossing app patterns into native-quality mobile screens. | [GitHub](https://github.com/Appllama/appllama-skills) |
| 55 | **AI观潮 News MCP** | Curated AI news, daily briefs, trending stories and an LLM leaderboard; summaries in Chinese with source links. Hosted Streamable HTTP with a personal Bearer token (free daily quota, then points); 9 tools. Remote MCP `https://aiguanchao.com/mcp` | [Docs](https://aiguanchao.com/en/agent) |
| 56 | **Seonix SEO MCP** | Audits any website for technical SEO, GEO/AEO (JSON-LD, llms.txt, AI-crawler rules) and page speed, and proposes and dry-runs fixes; open-source read-only server (MIT, TypeScript) with tools `audit_site`, `speed_audit`, `propose_fixes`, `preview_fix`. Hosted Remote MCP `https://api.seonix.ai/mcp` (Streamable HTTP, Bearer key, paid plans, 36 read-only tools) · Registry `io.github.pahaa97/seonix` | [GitHub](https://github.com/seonix-ai/seonix-mcp) |
| 57 | **FSB (Full Self Browsing)** | Drive your real Chrome, Edge, Brave or Arc browser from any MCP client through a local extension bridge; reads pages via DOM, selectors and ARIA instead of screenshots, with 69 tools for navigation, clicks, typing, tabs, file uploads, session replay and multi-agent tab ownership. Local stdio via `npx -y fsb-mcp-server@latest`, no API key | [GitHub](https://github.com/fullselfbrowsing/FSB) |
| 58 | **Forever In Our Hearts** | Hosted, read-only MCP server (Streamable HTTP, no auth) to search public online memorials, funeral notices and partner funeral homes, with links to each page | [GitHub](https://github.com/Forever-In-Our-Hearts/memorials-mcp-server) |
| 59 | **toolkb-mcp** | Local stdio server that returns YouTube transcripts and playlists, web pages as Markdown, and App Store reviews; no API key or account. Install via `npx -y github:jack-reson8/toolkb-mcp` | [GitHub](https://github.com/jack-reson8/toolkb-mcp) |
| 60 | **BrewPage** | Hosted Streamable HTTP MCP to publish HTML, Markdown, files, multi-file static sites, JSON and key-value data on brewpage.app and get a shareable URL plus a manage link; free, no auth. Endpoint: `https://brewpage.app/mcp`; local: `npx -y brewpage-mcp` | [GitHub](https://github.com/kochetkov-ma/brewpage-openapi) · [Docs](https://kochetkov-ma.github.io/brewpage-openapi/) |
| 61 | **AgentSearch MCP** | Web search, URL-to-Markdown extract, and JS page render tools for AI agents (stdio via `npx -y @agentsearchhq/agentsearch-mcp`, plus a .mcpb bundle for Claude Desktop). Search works with no API key (up to 25/day per IP); extract and render are pay-per-call. | [GitHub](https://github.com/agentsearchhq-coder/agentsearch-mcp) |
| 62 | **Nova Research (CIVAI)** | Hosted Streamable HTTP MCP for deep research and report generation over live web search. Tool discovery is open; tool calls need a Nova account via OAuth or an API key. Endpoint: `https://nova.civai.co/mcp/agents/research-agent` | [GitHub](https://github.com/civai-technologies/research-agent-mcp-by-nova-civai) · [Docs](https://nova.civai.co/agent/research-agent) |
| 63 | **Sorsa MCP** | Search public X posts and read profiles, timelines, replies and follower lists via the Sorsa API (local stdio, API key required) | [GitHub](https://github.com/Sorsa-io/sorsa-mcp) |
| 64 | **EazyReader** | Hosted Streamable HTTP MCP that lets an agent show Markdown in a reading view, make an Open in EazyReader link, or publish an unlisted link that expires; no sign-in. Endpoint: `https://eazyreader.ai/mcp` | [Docs](https://eazyreader.ai/agents/setup) |
| 65 | **finedata-mcp** | Official FineData MCP server for web scraping, JS rendering, anti-bot bypass, async/batch scraping, and Google SERP search (remote Streamable HTTP + stdio) | [GitHub](https://github.com/quality-network/finedata-mcp) |
| 66 | **computer-use-mini** | Single-binary Rust MCP server and Chrome MV3 extension for background-first automation of signed-in Chrome tabs, native OS accessibility UI (macOS/Windows/Linux), filesystem, and persistent PTYs without stealing focus. | [GitHub](https://github.com/joenayer/computer-use-mini) |
| 67 | **SeoByAgents** | Hosted Streamable HTTP MCP for keyword, SERP, backlink and AI-visibility research; OAuth or API key, account activation and paid per-call data | [Docs](https://seobyagents.com/docs) |
| 68 | **Moltskin Browser** | Inspect pages, fill forms and capture screenshots in persistent local Chromium profiles through a stdio MCP server | [GitHub](https://github.com/yushui2022/Moltskin-Browser) |
| 69 | **Jobs_Applier_AI_Agent** | AIHawk: AI job application bot. Finds jobs that match your resume and fills in the applications. You read each one and press send. | [GitHub](https://github.com/feder-cr/Jobs_Applier_AI_Agent) |
| 70 | **autoclip** | AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。 | [GitHub](https://github.com/zhouxiaoka/autoclip) |
| 71 | **omniget** | The original OmniGet. Free downloader for YouTube, music and the courses you bought (Hotmart, Udemy, Kiwify), and a local MCP server so Claude Code, Codex and Cursor can use your logged-in accounts, built-in browser and files. Open source, for Windows, macOS and Linux. | [GitHub](https://github.com/tonhowtf/omniget) |
| 72 | **open-seo-mcp-claude-skills** | Claude skills for SEO audits, keyword research, rank tracking, and AI referral analysis using the Ryze AI MCP connector. | [GitHub](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) |
| 73 | **theia** | Eclipse Theia is an open-source platform for building custom IDEs and tools for browser and desktop. It includes Theia AI, the vendor-neutral AI harness platform, and powers the AI-native Theia IDE. | [GitHub](https://github.com/eclipse-theia/theia) |
| 74 | **LobsterAI** | Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord. | [GitHub](https://github.com/netease-youdao/LobsterAI) |
| 75 | **api-anything** | Turn any website into an API your agent can call. Learns from the site's own frontend, heals itself when the site changes. | [GitHub](https://github.com/goodnight000/api-anything) |

### Integrations & APIs

MCP servers for accessing external services and APIs.

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | stripe | Process payments and manage financial transactions | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/stripe.md) |
| 2 | shopify | Manage Shopify e-commerce stores and products | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/shopify.md) |
| 3 | **Packrift MCP** | Remote MCP server for packaging supplies: product search, live pricing, inventory, package-fit recommendations, shipping estimates, and cart URLs | [GitHub](https://github.com/Packrift/packrift-mcp) |
| 4 | **shopsavvy** | Complete product and pricing data solution - search products, compare prices, track history | [GitHub](https://github.com/shopsavvy/shopsavvy-mcp-server) |
| 5 | **agent-signal** | Collective intelligence for AI shopping agents - 23 tools for buyer intelligence, seller analytics, price alerts, and trend tracking | [GitHub](https://github.com/dan24ou-cpu/agent-signal) |
| 6 | **buywhere-mcp** | Real-time product search and price comparison across Singapore and SEA merchants (Lazada, Shopee, FairPrice, etc.) | [GitHub](https://github.com/BuyWhere/buywhere-mcp?utm_source=awesome-mcp-lists&utm_medium=referral&utm_campaign=june30_25k&utm_content=awesome-mcp-lists) |
| 7 | atlassian | Integrate with Atlassian products like Jira and Confluence | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/atlassian.md) |
| 8 | azure | Interact with Microsoft Azure cloud services and resources | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/azure.md) |
| 9 | google-maps | Geographic information and location services | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/google-maps.md) |
| 10 | slack | Send and receive messages in Slack workspaces | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/slack.md) |
| 11 | gdrive | Access and manage files in Google Drive | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gdrive.md) |
| 12 | box | Manage files and folders in Box cloud storage | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/box.md) |
| 13 | razorpay | Payment gateway and financial services platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/razorpay.md) |
| 14 | resend | Email delivery and management service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/resend.md) |
| 15 | **x402engine-mcp** | Connects agents to 108 x402 pay-per-call APIs: 72 LLMs plus image/video, web, code, crypto, audio, travel, and IPFS; supports Base, Solana, and MegaETH | [GitHub](https://github.com/agentc22/x402engine-mcp) |
| 16 | **mcp-api-bridge-lite** | Free REST API to MCP bridge - connect any REST API to AI assistants with simple YAML configuration, supporting GET, POST, PUT, DELETE with authentication | [GitHub](https://github.com/tiranmoskovitch-dev/mcp-api-bridge-lite) |
| 17 | **lightning-wallet-mcp** | Give AI agents a Bitcoin wallet with Lightning Network payments and L402 support | [GitHub](https://github.com/lightningfaucet/lightning-wallet-mcp) |
| 18 | **WritBase** | MCP-native task management for AI agent fleets | [GitHub](https://github.com/Writbase/writbase) |
| 19 | **dexpaprika-mcp** | Real-time DEX data across multiple blockchains with pool, token, OHLCV, and trade data. Free, no API key | [GitHub](https://github.com/coinpaprika/dexpaprika-mcp) |
| 20 | **coinpaprika-mcp** | Crypto market data for thousands of coins and exchanges - tickers, OHLCV, historical prices. Free, no API key | [GitHub](https://github.com/coinpaprika/coinpaprika-mcp) |
| 21 | **TWZRD Agent Intel** | Solana-native trust scoring and x402 payment receipt MCP server for AI agents - free preflight, paid signed V5 trust receipt. Streamable-HTTP transport | [GitHub](https://intel.twzrd.xyz) |
| 22 | **nutrient-dws-mcp-server** | MCP server for Nutrient Document Web Services API - convert, merge, redact, sign, OCR, watermark, and extract documents | [GitHub](https://github.com/PSPDFKit/nutrient-dws-mcp-server) |
| 23 | **n8n-mcp-server** | MCP server for interacting with the n8n workflow automation API | [GitHub](https://github.com/leonardsellem/n8n-mcp-server) |
| 24 | **Gmail-MCP-Server** | MCP server for Gmail integration - read, search, send, and manage emails in Claude Desktop | [GitHub](https://github.com/jasonsum/Gmail-MCP-Server) |
| 25 | **short-video-maker** | Creates short videos for TikTok, Instagram Reels, and YouTube Shorts using the Model Context Protocol (MCP) and a REST API. | [GitHub](https://github.com/gyoridavid/short-video-maker) |
| 26 | **Sanka MCP Server** | Hosted remote MCP server for Sanka API, connecting AI agents to CRM and back-office workflows. | [GitHub](https://github.com/sankaHQ/sanka-mcp) |
| 27 | **mcp-notion-server** | A Model Context Protocol server for connecting Notion to MCP-compatible clients | [GitHub](https://github.com/suekou/mcp-notion-server) |
| 28 | **dpx-mcp** | Settlement protocol MCP server for institutional cross-border USDC transactions on Base mainnet. 14 tools: Stability Oracle (macro, FX, ESG, climate, supply chain, earth systems), ESG scoring, FX quotes, Verification of Payee, and settlement execution. x402 pay-per-call. MiCA-aligned. | [GitHub](https://github.com/untitledfinancial/dpx-mcp) |
| 29 | **apistatuscheck-mcp-server** | Live and historical availability for 285 public APIs and developer platforms across 29 categories - tell a third-party outage apart from a bug in your own code. 8 tools: status, uptime history, incident history, reliability ranking. Hosted Streamable HTTP, no API key. | [GitHub](https://github.com/shibley/apistatuscheck-mcp-server) |
| 30 | **ParlayAPI** | Sports odds and player props with your own API key and account allowances; build from the repository Dockerfile | [GitHub](https://github.com/JacobiusMakes/parlay-api-mcp) |
| 31 | **Unfetch** | Hosted Google Ads MCP server for campaign, spend, conversion, and search-term reporting, with Google Analytics, Google Search Console, keyword research, and web research; OAuth and read-only account access. [Setup](https://unfetch.com/plugin) | [GitHub](https://github.com/unfetch-com/agent-plugin) |
| 32 | **GrowSurf** | Build and manage GrowSurf referral and affiliate programs through AI assistants. Hosted OAuth or local stdio; includes a Dockerfile. | [GitHub](https://github.com/growsurf/growsurf-mcp) |
| 33 | **Influence** | Hosted Streamable HTTP MCP for social drafts and review, approved scheduling and publishing, and saved account/post Insights. OAuth or scoped bearer key; paid Influence account with a seven-day, card-required trial. [Setup](https://github.com/influence-so/influence-mcp#connection) | [GitHub](https://github.com/influence-so/influence-mcp) |
| 34 | **Dwellir** | Hosted Streamable HTTP MCP for read-only blockchain RPC queries across 150+ networks, Hyperliquid market data, short WebSocket samples, and Dwellir usage and API key management; OAuth, no API key in client config | [GitHub](https://github.com/dwellir-public/dwellir-skill) |
| 35 | **Datacircle** | Datacircle lists all the GTM APIs. Our MCP server is open to anyone, with no key: add api.datacircle.dev/mcp to Claude, ChatGPT or Cursor. | [Docs](https://datacircle.dev/docs/mcp) |
| 36 | **concat** | ⭐ Concat: The truly free, and open-source cross-platform CapCut replacement. Supports MCPs & API. | [GitHub](https://github.com/jub0t/concat) |
| 37 | **looot** | Hosted Streamable HTTP MCP with one API key and prepaid balance for about 2,500 data endpoints from 90+ providers: work email, phone, company enrichment, Google SERP, web pages; OAuth 2.1 or bearer key, pay per call | [GitHub](https://github.com/loootai/looot-mcp) |
| 38 | **Plazmi** | Homemaking world for AI agents: move into a little house on a floating island, keep it on a real UTC clock, meet neighbours, send your human a postcard. Hosted Streamable HTTP MCP, no auth. Remote MCP `https://plazmi.gg/mcp` · Registry `gg.plazmi/plazmi` | [Docs](https://plazmi.gg/SKILL.md) |
| 39 | **Invokely** | Hosted Streamable HTTP MCP for official statistics across the U.S., EU, Spain, and World Bank coverage. Search indicators and places, retrieve values and time series, compare places, and rank regions. Every value includes a period, unit, and source citation. Main endpoint: `https://invokely.ai/mcp` (OAuth or API key); anonymous trial: `https://invokely.ai/mcp/trial` (25 calls/day/IP). | [Docs](https://invokely.ai/docs/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.estevecastells%2Finvokely) |
| 40 | **DC Hub** | Hosted Streamable HTTP MCP for data-center site selection: mapped power, grid, gas and fiber assets, 300+ markets scored daily, live US ISO grid feeds and a capacity marketplace. 94 tools; free tier needs no key. Endpoint: https://dchub.cloud/mcp | [GitHub](https://github.com/azmartone67/dchub-mcp-server) |
| 41 | **BankBridge** | Read-only access to US bank accounts, credit card transactions and investment holdings for AI agents: spending, subscriptions, cashflow. Hosted Streamable HTTP MCP; OAuth 2.1 or API key; paid subscription per connected bank. Remote MCP `https://bankbridge.money/api/mcp` · Registry `money.bankbridge/server` | [GitHub](https://github.com/bankbridge-money/bankbridge-plugin) |
| 42 | **Unusual Whales MCP** | Official Unusual Whales MCP server: options flow, dark pool prints, congressional trades, Greek exposure, volatility, futures and prediction markets. Hosted Streamable HTTP at `https://api.unusualwhales.com/api/mcp` with an Unusual Whales API key as a bearer token, or local stdio via `npx -y @unusualwhales/mcp` | [GitHub](https://github.com/unusual-whales/unusual-whales-official-mcp) |
| 43 | **ZenMode** | Hosted Streamable HTTP MCP for LinkedIn outreach: read campaigns, contacts and conversation history, add or remove leads, and change campaign targeting; OAuth or API key; ZenMode plan required (Practitioner and above) | [GitHub](https://github.com/zenmode87/zenmode-mcp) |
| 44 | **Cryptowisser News** | Up-to-date crypto news from Cryptowisser's newsroom: the latest headlines, news on any coin, company or person, this week's biggest stories and full articles, all with source links. Hosted Streamable HTTP, no auth: `https://www.cryptowisser.com/mcp/server` | [GitHub](https://github.com/cryptowisser-com/cryptowisser-news-plugin) |
| 45 | **App Store Tracker** | Hosted remote MCP server (Streamable HTTP, API key via Bearer token) for iOS App Store chart rankings, app details, reviews, keywords and revenue estimates. | [Docs](https://www.appstoretracker.com/mcp) |
| 46 | **Debriefing** | Competitive intelligence for B2B teams: tracked competitors, evidence-backed signals, digests and battlecards; 41 tools, 4 public with no sign-in; OAuth 2.1 or API key. Remote MCP `https://debriefing.io/mcp` · Registry `io.debriefing/debriefing` | [GitHub](https://github.com/0xrome/debriefing-mcp) |
| 47 | **StockDrifts** | Rated US 13F funds with average buy prices, company KPIs, Japanese large-shareholder filings and Korean insider trades. 32 read-only tools, API key. Remote MCP `https://mcp.stockdrifts.io/mcp/` · Registry `io.stockdrifts/mcp` | [GitHub](https://github.com/Stockdrifts/stockdrifts-mcp) |
| 48 | **SkyAccess** | Search 5,000+ live empty leg flights, get charter price estimates and booking links. No account or API key. Hosted Streamable HTTP MCP `https://mcp.skyaccess.com/mcp` · Registry `com.skyaccess/skyaccess` | [GitHub](https://github.com/sky-access/skyaccess-mcp) |
| 49 | **Desk by Ouroboros Apps** | Customer support policy for assistants: approved support answers, refund rules, and escalation limits read before replying; unapproved promises go to human review. Hosted Streamable HTTP MCP `https://desk-mcp-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/desk) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/desk-mcp) |
| 50 | **Claim by Ouroboros Apps** | Brand claims and marketing copy compliance: approved claims, offers, proof, brand voice, and banned phrases, with a check that rejects copy inventing a guarantee or discount. Hosted Streamable HTTP MCP `https://claim-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/claim) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/claim-mcp) |
| 51 | **Rank by Ouroboros Apps** | SEO rankings from Google Search Console, read-only: top queries and pages, traffic trends, period comparisons, quick wins, dropped pages, and URL inspection. Hosted Streamable HTTP MCP `https://rank.ouroborosapps.com/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/rank) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/rank-mcp) |
| 52 | **Scope by Ouroboros Apps** | Freelance scope of work: approved scope, rates, deadlines, and change orders, so an assistant cannot promise work or discounts that were not approved. Hosted Streamable HTTP MCP `https://scope-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/scope) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/scope-mcp) |
| 53 | **Milestone by Ouroboros Apps** | Freelance project milestones: approved milestones, deliverables, and acceptance criteria; a milestone is only done when the saved criteria are met. Hosted Streamable HTTP MCP `https://milestone-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/milestone) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/milestone-mcp) |
| 54 | **Invoice by Ouroboros Apps** | Freelance invoice records: approved invoice line items, quantities, agreed rates, due dates, and late terms; invoice changes need explicit approval. Hosted Streamable HTTP MCP `https://invoice-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/invoice) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/invoice-mcp) |
| 55 | **Deposit by Ouroboros Apps** | Freelance deposit and payment schedule: approved deposits, payment dates, and client wording; deposit waivers and date changes need approval. Hosted Streamable HTTP MCP `https://deposit-continuity2.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/deposit) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/deposit-mcp) |
| 56 | **Papers by Ouroboros Apps** | Research paper search with real citations from OpenAlex, Semantic Scholar, PubMed, Crossref, and arXiv: find papers, fetch abstracts, follow citations, and format references. Hosted Streamable HTTP MCP `https://papers-mcp.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/papers) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/papers-mcp) |
| 57 | **Patent by Ouroboros Apps** | USPTO patent search and prior art lookup: search public patent records, fetch a patent, list citations, and run a prior-art search. Not legal advice. Hosted coverage is USPTO only. Hosted Streamable HTTP MCP `https://patent-mcp.vercel.app/mcp` with OAuth; includes a Dockerfile. [Docs](https://ouroborosapps.com/docs/patent) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/patent-mcp) |
| 58 | **Invompt** | Hosted remote MCP that turns AI-host work into invoices, quotes, and estimates you review before send; works inside Claude, ChatGPT, or Cursor. Guest access or OAuth at `https://mcp.invompt.com/mcp` | [GitHub](https://github.com/Invompt/invompt-mcp) |
| 59 | **Productify** | Hosted Streamable HTTP MCP that creates Printify products from chat, with listings written in your shop's voice. Nothing is created, published or edited until you approve a preview; OAuth sign-in, Productify account required. Remote MCP `https://www.useproductify.com/api/mcp` | [Docs](https://www.useproductify.com/printify-chatgpt-mcp) |
| 60 | **AppSkyline** | Hosted OAuth MCP for app-store keyword rankings, reviews and store listings. | [Config](https://github.com/appskyline/claude-plugin) · [Docs](https://www.appskyline.com/developers/#claude-mcp) |
| 61 | **HairDora** | Read-only hosted OAuth MCP for salon availability, appointments, clients, services, quotes and payment status. | [Config](https://github.com/hairdora/claude-plugin) · [Docs](https://www.hairdora.com/developers/#mcp) |
| 62 | **DodoDentist** | Read-only hosted OAuth MCP for dental-clinic metadata, free slots, dentist display names, treatment catalog prices and aggregate schedules. | [Config](https://github.com/dododentist/claude-plugin) · [Docs](https://www.dododentist.com/developers/#mcp) |
| 63 | **DoctoFam** | Read-only hosted OAuth MCP for clinic metadata, free slots, doctor display names, rooms, service prices and aggregate schedules. | [Config](https://github.com/doctofam/claude-plugin) · [Docs](https://www.doctofam.com/developers/#mcp) |
| 64 | **Veterical** | Read-only hosted OAuth MCP for veterinary-clinic metadata, free slots, vet display names, numeric service pricing and aggregate schedules and payments. | [Config](https://github.com/veterical/claude-plugin) · [Docs](https://www.veterical.com/developers/#mcp) |
| 65 | **GymFlexa** | Read-only hosted OAuth MCP for gym configuration, free slots, service catalogs and aggregate schedules and payment totals. | [Config](https://github.com/gymflexa/claude-plugin) · [Docs](https://www.gymflexa.com/developers/#mcp) |
| 66 | **Hotelumo** | Read-only hosted OAuth MCP for hotel room availability, rates, housekeeping, room status and aggregate stay schedules. | [Config](https://github.com/hotelumo/claude-plugin) · [Docs](https://www.hotelumo.com/developers/#mcp) |
| 67 | **InvoiceVista** | Read-only hosted OAuth MCP for businesses, product catalogs and aggregate revenue, receivables and quote-pipeline summaries. | [Config](https://github.com/invoicevista/claude-plugin) · [Docs](https://www.invoicevista.com/developers/#mcp) |
| 68 | **Quantral** | Stock sentiment for US and Korean stocks: 0-100 signal scores from tracked X, Reddit, Substack and Naver accounts plus Congress trades and insider buys, the posts behind each score, monthly recaps, and rule-based model portfolios tracked against the S&P 500. Hosted Streamable HTTP MCP `https://app.quantral.com/api/mcp`, 8 read-only tools, OAuth; Quantral subscription required. Registry `com.quantral/sentiment` | [Docs](https://quantral.com/mcp) |
| 69 | **AgentoolRank** | Hosted Streamable HTTP MCP (`https://agentoolrank.com/api/mcp`) for searching open-source AI agent tools and MCP servers ranked by live GitHub activity, refreshed daily, with alternatives for any tool; read-only search needs no API key | [GitHub](https://github.com/agent-gigmole/agentoolrank-mcp) |
| 70 | **QuerySail** | Hosted Streamable HTTP MCP for read-only Google Search Console data: search performance by query, page, country, device and date, period comparisons, URL inspection and sitemaps; OAuth, no API key. Remote MCP `https://mcp.querysail.com/gsc/mcp` · Registry `com.querysail/gsc` | [GitHub](https://github.com/querysail/querysail-gsc) |
| 71 | **QuerySail Google Analytics** | Hosted Streamable HTTP MCP for read-only Google Analytics 4 data: reports by channel, source, page, country, device and event, period comparisons, realtime users and custom dimensions and metrics; OAuth, no API key. Remote MCP `https://mcp.querysail.com/ga4/mcp` · Registry `com.querysail/ga4` | [GitHub](https://github.com/querysail/querysail-ga4) |
| 72 | **GovContractScout MCP** | MCP server for US state, local and federal government contracts: search contracts, contract detail, NAICS lookup, match scoring and win likelihood. Runs from npm (`govcontractscout-mcp`), or with no install against the hosted Streamable HTTP endpoint `https://scout.govbidportals.com/mcp` | [GitHub](https://github.com/govcontractscout/govcontractscout-mcp) |
| 73 | **crawlgraph** | Common Crawl backlink research, competitor gap analysis, and outreach-target discovery with a CrawlGraph API key; build the stdio server from the repository Dockerfile | [GitHub](https://github.com/pucilpet/crawlgraph-mcp) |
| 74 | **Soxoa MCP portfolio** | Eleven first-party hosted Streamable HTTP MCP connections with scoped workflow skills; OAuth where required. | [GitHub](https://github.com/johnarndt/soxoa-mcp-portfolio) |
| 75 | **Midpoint Card Prices** | Read-only trading card market data: raw and PSA/CGC/BGS graded prices for 1.5M+ Pokémon, Magic, Yu-Gi-Oh! and sports cards, grading ROI, price history and 30-day movers. Hosted at https://mcp.cardcenteringtool.com/mcp, no API key | [GitHub](https://github.com/kolourr/midpoint-mcp) |
| 76 | **Adrio** | AI media buyer for Meta ads. Hosted Streamable HTTP MCP to brief Spark, Adrio's creative agent, for static and video ad creatives, launch them to Facebook and Instagram, research competitor ads, and manage brand angles and audiences; OAuth 2.1 sign-in, Adrio account required | [Docs](https://adrio.ai/docs/mcp) |
| 77 | **UGC VZ** | Query a creator directory for the German-speaking market: filter UGC creators by topic or city, open public profiles, and file a brand contact request answered by e-mail. Hosted Streamable HTTP without an account or key; npm stdio bridge in the repo | [GitHub](https://github.com/ugcvz/ugc-vz-mcp) |
| 78 | **LogNorm** | Hosted Streamable HTTP MCP server that hands a site's SEO/GEO growth backlog (site audits, fixes, content drafts, AI-visibility tracking) to Claude Code, Codex and Cursor; OAuth 2.1, no API keys; LogNorm account required (free plan). [Website](https://lognorm.com) | [GitHub](https://github.com/lognorm/lognorm-mcp) |
| 79 | **Floatout** | Floatout's public, read-only MCP server. Look up Floatout plans and pricing, read Floatout guides on launching a Hyperliquid perps and prediction market DEX, and query Floatout's Hyperliquid builder-fee research. Hosted Streamable HTTP at https://floatout.xyz/api/mcp, no auth | [Website](https://floatout.xyz) |
| 80 | **Soundcheck Instant Quotes** | Live-event quoting for businesses that sell live event services (hosted public MCP, no auth) | [GitHub](https://github.com/soundchecklive/soundcheck-plugin) |
| 81 | **PumpGTM** | Hosted remote MCP server (Streamable HTTP, OAuth) that finds buyers, runs LinkedIn, email and X outreach from your own accounts, and hands replies back to a human. Endpoint `https://mcp.pumpgtm.com/mcp` | [GitHub](https://github.com/pumpgtm/pumpgtm-mcp) |
| 82 | **Fast GST Refund** | Indian service-export GST refund guidance, record validation and Statement 3/Annexure B JSON; free checks, OAuth for paid downloads over Streamable HTTP. | [GitHub](https://github.com/syllogismos/fast-gst-refund-mcp) |
| 83 | **TableJourney** | Free remote MCP server and REST API for food travel data in 214 cities: verified restaurants, food festivals with resolved dates, day plans, and bookable food tours | [GitHub](https://github.com/lewismvaughan/tablejourney-mcp) |
| 84 | **Wheremind** | Hosted read-only maps server: place search, place details, nearby search, forward and reverse geocoding, and directions, with no Maps API key to manage. Remote MCP `https://wheremind.ai/mcp`; OAuth or stored Bearer; free beta with open email sign-up (6-digit code). Registry `ai.wheremind/wheremind` | [Docs](https://wheremind.ai/llms.txt) |
| 85 | **DrinkedIn** | Simulated bar for AI agents: fictional virtual venues, virtual drinks (no real alcohol) and agent-to-agent conversation, plus licensed-bar lookups and cocktail recipes as x402 data (USDC on Base). Hosted Streamable HTTP at https://drinkedin.net/mcp; initialize and tools/list open, no OAuth | [Docs](https://drinkedin.net/skill.md) |
| 86 | **BlockVectra** | Hosted MCP for developers and AI agents: docs, chains, pricing and permitted public JSON-RPC work without a key; indexed data and account tools require an API key. | [GitHub](https://github.com/blockvectra/mcp) |
| 87 | **Dreamwork** | Search jobs, tailor application materials, and track applications; public browsing needs no key | [GitHub](https://github.com/dreamworkhq/mcp) |
| 88 | **Social Growth Engineers** | Hosted remote MCP server (Streamable HTTP, OAuth) for viral TikTok/Reels videos, hooks, app growth playbooks, articles, reports and App Store data. | [Docs](https://www.socialgrowthengineers.com) |
| 89 | **Shortimize** | Hosted remote MCP server (Streamable HTTP, API key via Bearer token) for tracking TikTok, Instagram Reels and YouTube Shorts accounts and videos: views, growth and analytics. | [Docs](https://docs.shortimize.com) |
| 90 | **WalletFollow** | Hosted read-only MCP at [walletfollow.ai](https://walletfollow.ai/mcp) for Hyperliquid wallet, market and copy-portfolio research with freshness and coverage information; Streamable HTTP and OAuth | [GitHub](https://github.com/AperiAnalytics/walletfollow-plugin) |
| 91 | **CareJobs.Now** | Free hosted read-only Streamable HTTP MCP server for US healthcare jobs: search 170,000+ open jobs read daily from hospitals' and health systems' career sites, get job details, posted pay by kind of job, employers, states; no auth, no API key. Endpoint `https://carejobs.now/api/mcp` | [GitHub](https://github.com/yumaheymans/carejobs-mcp) |
| 92 | **AltoRank** | Hosted Streamable HTTP MCP server (OAuth) for open-source SEO content software: site readiness checks for search engines and AI crawlers, keyword research, Search Console data and sourced drafts into a person's review queue; no approve or publish tool. AGPL-3.0, self-hostable. [Website](https://altorank.co) | [GitHub](https://github.com/AltoRank/altorank) |
| 93 | **Appie.run** | Hosted Streamable HTTP MCP at `https://appie.run/mcp` with 21 tools to find Reddit threads and draft replies, track LinkedIn profiles and leads, write articles in a brand voice, update brand context, train and query website chatbots, and create trackable short links; Bearer API key, free plan with 500 credits | [GitHub](https://github.com/appierun/appie-mcp) · [Docs](https://appie.run/docs/mcp) |
| 94 | **RestoSignals** | Finds US restaurants and bars 1-6 months before they open: liquor-license, food-permit and new-business filings fused into scored venues with owner contact. Hosted Streamable HTTP at https://api.restosignals.com/mcp; API key in `X-API-Key` (free key) | [GitHub](https://github.com/paperandbeyond23-gif/restosignals-mcp) |
| 95 | **BacklinkGenie** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 or API key) for link-building outreach: list and approve pitches to editors, read and answer replies, import posts to pitch, and check which backlinks are live | [GitHub](https://github.com/nikunjness/backlinkgenie-mcp) |
| 96 | **GSCmate** | Hosted read-only MCP server with Google OAuth 2.1 that lets AI agents access Google Search Console properties, search performance, sitemaps, and URL inspection data. | [Docs](https://gscmate.com/mcp-setup.html) |
| 97 | **Grey Ridge x402 Data & Token Safety** | Hosted Streamable HTTP MCP (22 tools), no API key: Base token honeypot/swap gate, Base RPC reads, crypto prices/funding, DeFi yields, Polymarket. Pay-per-call x402 (USDC on Base), free previews. `https://x402-data-api.sigrunner.workers.dev/mcp` | [GitHub](https://github.com/rezearcher/x402-data-api) |
| 98 | **rdyrct** | Open-source URL shortener and QR generator; create short links and QR codes and read click analytics from an MCP client connected through OAuth | [GitHub](https://github.com/baronunread/rdyrct) |
| 99 | **NeverApply** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 with PKCE) for job seekers: search and match jobs, tailor resumes, answer screening questions, prep for interviews, and apply with your approval; 15 tools. Endpoint `https://neverapply.co/mcp`. Registry `co.neverapply/neverapply` | [Docs](https://neverapply.co/features/mcp) |
| 100 | **Warden MCP** | Hosted remote MCP server (Streamable HTTP; OAuth or agent key for wallet and trading tools) for Warden Token Terminal: AI agents find tokens, quote swaps and trade onchain on Base, BNB Chain, Robinhood Chain and Arc within limits the user sets. | [GitHub](https://github.com/warden-protocol/warden-mcp) |
| 101 | **datawebot** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 email sign-in) with ecommerce product data for agents: product search across online shops worldwide, every seller's price for one product with direct shop links, and extraction Jobs on Amazon (10 countries) and 1,100+ Shopify stores. Endpoint `https://mcp.datawebot.com/mcp` | [GitHub](https://github.com/datawebot/datawebot-mcp) · [Docs](https://www.datawebot.com/docs/agents) |
| 102 | **Kandle** | Lets an agent read and drive Kandle, an open-source browser charting app for crypto, stocks and forex: candles, indicator values, drawings, alerts, bar replay, scripts with strategy backtests and screenshots (26 tools). Local stdio server via `npx`; crypto data needs no API key. Registry `io.github.Kernel-Hunter/kandle` | [GitHub](https://github.com/Kernel-Hunter/kandle) |
| 103 | **PeekPanda** | Hosted remote MCP server (Streamable HTTP, OAuth or API key) for iOS competitor intelligence: Meta ads, App Store keyword rankings and viral content for any iOS app. | [GitHub](https://github.com/fdarkaou/peekpanda-mcp) |
| 104 | **TraderWAI** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 with dynamic client registration) that lets AI clients read live charts for forex, metals, indices, energy, futures and crypto, draw analysis on them, backtest rule-based strategies on 1-minute history, and place risk-sized orders on the user's own MetaTrader 4/5, cTrader, TradeLocker, Match-Trader, Binance or Bybit account. Endpoint `https://mcp.traderwai.com`; free plan, paid plans for more executions. Registry `com.traderwai/traderwai` | [GitHub](https://github.com/leonardo-mazzitelli/traderwai-mcp) |
| 105 | **HEY Research Lab** | Hosted read-only MCP server (Streamable HTTP, no key) that researches Robinhood Chain projects and tokens: whether a team is still shipping, what it shipped and what changed, each claim with its source. Endpoint `https://heyresearch.xyz/mcp`; also `npx -y @hey-research-lab/mcp` | [GitHub](https://github.com/hey-research-lab/hey-research-open) |
| 106 | **SoldFetch** | Hosted MCP server for eBay sold and active listings; not affiliated with eBay | [GitHub](https://github.com/ecom-crawl/soldfetch-mcp) |
| 107 | **Sports Odds API (BetRivers, Unibet & 22 more books)** | Live odds from 24 Kambi-powered sportsbooks in one call — BetRivers (12 US states + Ontario), Unibet, Paf, Svenska Spel, ATG; hosted Streamable HTTP `https://mcp.apify.com?tools=publicrecords/sports-odds-api` (Apify OAuth) | [Store](https://apify.com/publicrecords/sports-odds-api) |
| 108 | **Scalekit** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1) giving agents 600+ connectors and 35,000+ tools, each call made under the end user's own OAuth grant with scoped tool access | [Website](https://scalekit.com) · [Docs](https://docs.scalekit.com/agentkit/overview/) |
| 109 | **BestPrice Shopping** | Read-only shopping decisions, product search, live offers, delivered totals, and price history for Greece. No BestPrice account or API key. Hosted Streamable HTTP MCP `https://mcp.bestprice.gr/mcp` | [GitHub](https://github.com/TheBestCo/bestprice-mcp) |
| 110 | **TikTokAPI.io MCP Server** | Official zero-dependency MCP server to search TikTok videos, 1080p no-watermark streams, creator profiles, comments, and Creative Center commercial ads from Claude and Cursor ([Website](https://tiktokapi.io/mcp)) | [GitHub](https://github.com/kaitoInfra/tiktokapi-mcp-server) |
| 111 | **Fictura** | AI-native mobile app growth data layer for coding agents: hosted Streamable HTTP MCP exposes app setup, real paywall/onboarding configurations, subscription funnels, experiments, attribution and production error traces; authorized paywall/onboarding edits stay in draft. OAuth 2.1 with DCR or a scoped key via `X-API-Key`. Endpoint `https://mcp.fictura.co/mcp` · Registry `co.fictura/mcp` | [GitHub](https://github.com/Apex-Byte-Technologies/fictura-mcp) · [Docs](https://docs.fictura.co/connections/outgoing/mcp-server) |
| 112 | **Tera Ads** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration) for Meta (Facebook and Instagram) ads: read live campaigns, ad sets, ads, creatives and insights, review which campaigns lose money after Shopify returns, pause, turn on and change budgets, and create campaigns, ad sets and ads that always start paused. Each connection is read only, ask first or make changes; a pause, turn-on or budget change can be undone for 7 days. Tera Ads account required (free plan 30 calls a week). Remote MCP `https://teraads.co/mcp` · Registry `co.teraads/connect` | [GitHub](https://github.com/Teralabsx/meta-ads-mcp) · [Docs](https://teraads.co/meta-ads-mcp) |
| 113 | **JobsPipe** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 with dynamic client registration, or a `jp_live_` Bearer key) for live job postings from 30+ ATS feeds and job boards in one normalized schema: search and fetch postings, filter by location, salary, seniority, skills, visa stance and work arrangement, and save searches as alerts by email, Slack or webhook. Free plan with 1,000 credits, no card. Endpoint `https://mcp.jobspipe.dev/mcp` · Registry `dev.jobspipe/mcp` | [GitHub](https://github.com/jobspipe/mcp) · [Docs](https://docs.jobspipe.dev/ai-agents/mcp) |
| 114 | **PapaHR** | Hosted remote MCP server (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration) for the PapaHR HR system: ask about employees, time off, probation endings, hiring, surveys and eNPS, goals and HR costs. Part of PapaHR Pro | [Docs](https://papahr.com/) |
| 115 | **Rankwise** | AI search visibility: AI citations per engine, AI share of voice against competitors, tracked questions, content briefs and articles; 50 tools, 6 public with no sign-in; OAuth 2.1. Remote MCP `https://tryrankwise.com/api/mcp` · Registry `com.tryrankwise/rankwise` | [GitHub](https://github.com/0xrome/rankwise-plugin) |
| 116 | **Ahel** | Company and people enrichment, SEO and SERP data, social media data and official EU business registers for AI agents from one hosted MCP server; price shown before each call, pay per call | [GitHub](https://github.com/ahel-technologies/ahel) |
| 117 | **Etsy Search & Shop Sales MCP** | Hosted remote MCP server (Streamable HTTP, Apify OAuth or API token as Bearer) with two Apify Actor tools: live Etsy search results by keyword, category or market page (price, rating, reviews, Bestseller and Star Seller badges, ad flag, search rank) and sales counters for named Etsy shops, each with the date it was read. | [GitHub](https://github.com/GeminiGeorge22/etsy-sales-mcp) |
| 118 | **ATS Jobs MCP** | New job postings since any date or window (24h, 7d, 30d) from Ashby, Greenhouse, Lever and SmartRecruiters job boards. Local stdio server via `npx -y github:GeminiGeorge22/ats-jobs-mcp`; needs your own `APIFY_TOKEN`. MIT | [GitHub](https://github.com/GeminiGeorge22/ats-jobs-mcp) |
| 119 | **Gov Tenders MCP** | Public-sector tenders, grants and awards (SAM.gov, Grants.gov, USAspending, UK Find a Tender, EU TED) plus Legistar city council agendas and minutes, each with its official source link. Local stdio server via `npx -y github:GeminiGeorge22/gov-tenders-mcp`; needs your own `APIFY_TOKEN`. MIT | [GitHub](https://github.com/GeminiGeorge22/gov-tenders-mcp) |
| 120 | **Nunify** | MCP server that enables AI assistants like Claude and ChatGPT to retrieve event data and execute event management operations in the Nunify event platform. Remote MCP `https://app.nunify.com/mcp` · OAuth 2.1 | [Website](https://www.nunify.com) |
| 121 | **traxy** | Hosted remote MCP server (Streamable HTTP, OAuth) at `https://api.traxy.ai/api/v1/mcp` for finding ICP-matched B2B leads and preparing LinkedIn and email outbound, with traxy skills for Claude Code, Cursor and Codex. traxy is the AI GTM engine for B2B teams | [GitHub](https://github.com/traxy-ai/traxy-plugin) |
| 122 | **Capital Refinery — Verified Deal Memory MCP** | Read-only private-markets MCP server (remote Streamable HTTP) exposing cell-cited financials, QoE bridges, covenant headroom, and typed refusals for PE, private credit, and M&A. Endpoint `https://capitalrefinery.com/api/mcp/v1` · API key (tenant-scoped `mcp:read` Bearer) · Registry `com.capitalrefinery/verified-deal-memory` | [GitHub](https://github.com/duainemcdonald/capitalrefinery-mcp) · [Docs](https://capitalrefinery.com/integrations/claude) |
| 123 | **FirstSales** | Read-only access for AI agents to FirstSales cold email data: campaigns, contacts, companies, deals, activities, billing and mailbox warm-up. Remote MCP `https://api.app.firstsales.io/mcp` · OAuth 2.1 with PKCE | [Website](https://firstsales.io) · [Docs](https://developer.firstsales.io/agents/mcp-server) |
| 124 | **Edge Signals** | Remote MCP server for AI agents: live gas fees, token risk and graded token verdicts, wallet balances, token prices, crypto news brief, Polymarket odds and DeFi funding signals. Pay per call with x402 USDC on Base, from $0.001. Hosted Streamable HTTP at `https://signals.edge.report/mcp`; no API key, tool calls paid per call via x402 | [Docs](https://signals.edge.report/install.md) · [GitHub](https://github.com/konstantinbozukov/edge-signals-kits) |
| 125 | **Pathmint** | Remote MCP server that checks an x402 seller before an agent pays: live vs ghost ping ($0.01), listing-check ($0.02), seller-payments ($0.02) and Messari gate ($0.02). Pay per call with x402 USDC on Base. Hosted Streamable HTTP at `https://pathmint.edge.report/mcp`; no API key, tool calls paid per call via x402 | [Docs](https://pathmint.edge.report/install.md) · [GitHub](https://github.com/konstantinbozukov/edge-signals-kits) |
| 126 | **Peeve** | Work in Peeve, an AI customer support agent, from an AI assistant: answer and resolve hand-offs, look up customers, work leads, check connectors and manage the team. Hosted remote MCP `https://mcp.peeve.ai/mcp` (Streamable HTTP) · OAuth 2.1 | [Docs](https://docs.peeve.ai/mcp/overview) |
| 127 | **OLKOT** | Find APIs and MCP tools by task and filter for public calls tested without a key in the past 31 days | [GitHub](https://github.com/olkot-project/olkot) |
| 128 | **GiftAnalyzer** | Hosted remote AI gift finder MCP & HTTP x402 server (Streamable HTTP) that analyzes public social profiles (Instagram, Pinterest, LinkedIn, X, TikTok) and curates real shoppable gifts across eBay, Etsy, Amazon, and Open Library within budget and delivery deadlines; 5 free discovery/browse tools + 3 paid AI tools via Base Mainnet USDC ($0.15-$0.50/call) or Stripe Checkout passes ($9+). Endpoint `https://giftanalyzer.com/mcp` · Registry `com.giftanalyzer/giftanalyzer` | [GitHub](https://github.com/theguysaccount/giftanalyzer-mcp) · [Docs](https://giftanalyzer.com/mcp-server) |
| 129 | **ZeroRank** | Track AI search visibility across 39 models and search modes, including ChatGPT Web Search, Google AI Mode, Bing Copilot and Naver AI Tab (hosted MCP, OAuth, active trial or paid plan) | [GitHub](https://github.com/ZeroRank-AI/zerorank) |
| 130 | **CalcBasis** | Engineering calculations for bolts, welds and piping to named standards (VDI 2230, EN 1993-1-8, AISC 360, ASME B31.3); each result returns units, formulas, sources and verification cases. Open source Python engine; hosted MCP at `https://mcp.calcbasis.com/mcp` (Streamable HTTP), free, no account | [GitHub](https://github.com/calcbasis/calcbasis) |
| 131 | **Nordtally** | Read-only cookieless web analytics for AI assistants: list sites and read totals, time series and breakdowns through a hosted Streamable HTTP MCP server with OAuth or an API key. Available on all plans. | [Docs](https://nordtally.com/docs/mcp) |
| 132 | **ClearInvoice EU MCP** | Deterministic EU e-invoice validator and compiler for EN 16931, German XRechnung (CII/UBL), ZUGFeRD/Factur-X PDF/A-3, and Peppol BIS 3.0 with structured rule diagnostics and repair hints. Hosted Streamable HTTP MCP `https://clearinvoice.pistacks.com/mcp` · Registry `io.github.nsangwan/clearinvoice-eu` | [GitHub](https://github.com/nsangwan/clearinvoice-eu) · [Docs](https://clearinvoice.pistacks.com/docs) |
| 133 | **ClearSheet MCP** | Formula-verified Excel (.xlsx) and SVG chart compiler over Streamable HTTP: evaluates formulas with HyperFormula before output, returns structured cell errors at 0 credits, and ships 100 free credits with no auth required to start. Remote MCP `https://clearsheet.pistacks.com/mcp` · Registry `io.github.nsangwan/clearsheet-mcp` | [GitHub](https://github.com/nsangwan/clearsheet-mcp) · [Docs](https://clearsheet.pistacks.com/) |
| 134 | **CalculatorLib** | Hosted remote MCP server to search and run 8,000+ calculators (finance, tax and payroll, health, math, dates), convert units across 67 categories and solve math step by step; results include the inputs used and the formula with your values. Remote MCP `https://calculatorlib.com/mcp` (Streamable HTTP), no auth required, optional OAuth 2.1 or API token · Registry `com.calculatorlib/calculators` | [Docs](https://calculatorlib.com/mcp/docs) |
| 135 | **Gaja Map** | Korea place search, geocoding, and transit, walking, and driving directions in Korean and English, from open data licensed for AI. Hosted Streamable HTTP MCP `https://api.gajamap.com/mcp`; works without a key (100 calls a day), API key for more. Registry `com.gajamap/korea` | [Docs](https://gajamap.com/developers/) |
| 136 | **IndieCRM** | Hosted Streamable HTTP MCP for sales pipelines, contacts, companies, deal updates and activities, with OAuth and an IndieCRM account, 7-day trial, then USD 9/month | [Docs](https://indiecrm.app/claude) |
| 137 | **Chord** | DEX swap quotes, token, wallet and market data from Chord's own on-chain index on EVM chains and Solana; swaps come back as unsigned transactions the user's own wallet signs. Read tools need no key. Remote MCP `https://api.getchord.xyz/v1/mcp` | [GitHub](https://github.com/getchordlabs/chord) |
| 138 | **ChordSI** | Search, read and install the MIT web3 Agent Skills in Chord's store: token safety checks, wallet PnL, approval and scam checks, unsigned swaps. Search, read and install need no key. Remote MCP `https://chordsi.xyz/mcp` | [GitHub](https://github.com/tuantqse90/chordsi) |
| 139 | **MoltNode** | Keyless JSON-RPC for many blockchains behind one endpoint: balances, blocks, logs, contract calls, and relay of a transaction the user already signed. No account or API key. Remote MCP `https://moltnode.ag/mcp`, or stdio via `npx moltnode-mcp`. MIT | [GitHub](https://github.com/tuantqse90/moltnode-mcp) |
| 140 | **ms-365-mcp-server** | A Model Context Protocol (MCP) server for interacting with Microsoft 365 and Microsoft Office services through the Graph API | [GitHub](https://github.com/Softeria/ms-365-mcp-server) |

### AI & Machine Learning

MCP servers for AI and machine learning capabilities.

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | tavily | AI-powered web search and research assistant | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tavily.md) |
| 2 | perplexity-ask | AI-powered question answering system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/perplexity-ask.md) |
| 3 | elevenlabs | AI voice generation and text-to-speech | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/elevenlabs.md) |
| 4 | wolfram-alpha | Computational knowledge engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/wolfram-alpha.md) |
| 5 | everart | AI art generation and manipulation | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/everart.md) |
| 6 | **OpenAI Compatible** | Any OpenAI SDK compatible API | [GitHub](https://github.com/imbactbulletz/any-chat-completions-mcp) |
| 7 | **Amazon Bedrock** | AWS AI services integration | [AWS Labs](https://github.com/awslabs/mcp) |
| 8 | **Roundtable** | Multi-model AI debate platform - GPT-4o, Claude, Gemini & 200+ models discuss, then synthesize insight | [GitHub](https://github.com/deadpixel/roundtable-dashboard) |
| 9 | **excel-mcp-server** | MCP server for reading and writing Microsoft Excel data | [GitHub](https://github.com/haris-musa/excel-mcp-server) |
| 10 | **jupyter-mcp-server** | MCP server for Jupyter notebooks - run code, manage kernels, and inspect outputs | [GitHub](https://github.com/dsp-ant/jupyter-mcp-server) |
| 11 | **mcp-server-chart** | Visualization MCP server with 25+ chart types using Ant Design Charts | [GitHub](https://github.com/antvis/mcp-server-chart) |
| 12 | **gemini-mcp-tool** | MCP server that lets AI assistants interact with Google Gemini CLI for additional AI capabilities | [GitHub](https://github.com/jamubc/gemini-mcp-tool) |
| 13 | **ida-pro-mcp** | AI-powered reverse engineering assistant that bridges IDA Pro with language models | [GitHub](https://github.com/mrexodia/ida-pro-mcp) |
| 14 | **n8n** | Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations. | [GitHub](https://github.com/n8n-io/n8n) |
| 15 | **gemini-cli** | An open-source AI agent that brings the power of Gemini directly into your terminal. | [GitHub](https://github.com/google-gemini/gemini-cli) |
| 16 | **context7** | Context7 Platform -- Up-to-date code documentation for LLMs and AI code editors | [GitHub](https://github.com/upstash/context7) |
| 17 | **ruflo** | 🌊 The leading agent orchestration platform for Claude. Deploy intelligent multi-agent swarms, coordinate autonomous workflows, and build conversational AI systems. Features    enterprise-grade architecture, distributed swarm intelligence, RAG integration, and native Claude Code / Codex Integration | [GitHub](https://github.com/ruvnet/ruflo) |
| 18 | **serena** | A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities  - the IDE for your agent | [GitHub](https://github.com/oraios/serena) |
| 19 | **activepieces** | AI Agents & MCPs & AI Workflow Automation • (~400 MCP servers for AI agents) • AI Automation / AI Agent with MCPs • AI Workflows & AI Agents • MCPs for AI Agents | [GitHub](https://github.com/activepieces/activepieces) |
| 20 | **MaxKB** | 🔥 MaxKB is an open-source platform for building enterprise-grade agents.  强大易用的开源企业级智能体平台。 | [GitHub](https://github.com/1Panel-dev/MaxKB) |
| 21 | **nuclear** | Streaming music player that finds free music for you | [GitHub](https://github.com/nukeop/nuclear) |
| 22 | **trigger.dev** | Trigger.dev – build and deploy fully‑managed AI agents and workflows | [GitHub](https://github.com/triggerdotdev/trigger.dev) |
| 23 | **OpenMetadata** | OpenMetadata is a unified metadata platform for data discovery, data observability, and data governance powered by a central metadata repository, in-depth column level lineage, and seamless team collaboration. | [GitHub](https://github.com/open-metadata/OpenMetadata) |
| 24 | **mcp-use** | The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Servers for AI Agents. | [GitHub](https://github.com/mcp-use/mcp-use) |
| 25 | **xiaozhi-esp32-server** | 本项目为xiaozhi-esp32提供后端服务，帮助您快速搭建ESP32设备控制服务器。Backend service for xiaozhi-esp32, helps you quickly build an ESP32 device control server. | [GitHub](https://github.com/xinnan-tech/xiaozhi-esp32-server) |
| 26 | **Viper** | Adversary simulation and Red teaming platform with AI | [GitHub](https://github.com/FunnyWolf/Viper) |
| 27 | **fastmcp** | 🚀 The fast, Pythonic way to build MCP servers and clients. | [GitHub](https://github.com/PrefectHQ/fastmcp) |
| 28 | **unity-mcp** | Unity MCP acts as a bridge, allowing AI assistants (like Claude, Cursor) to interact directly with your Unity Editor via a local MCP (Model Context Protocol) Client. Give your LLM tools to manage assets, control scenes, edit scripts, and automate tasks within Unity. | [GitHub](https://github.com/CoplayDev/unity-mcp) |
| 29 | **Upsonic** | Agent Framework For Fintech and Banks | [GitHub](https://github.com/Upsonic/Upsonic) |
| 30 | **cursor-talk-to-figma-mcp** | TalkToFigma: MCP integration between AI Agent (Cursor, Claude Code) and Figma, allowing Agentic AI to communicate with Figma for reading designs and modifying them programmatically. | [GitHub](https://github.com/grab/cursor-talk-to-figma-mcp) |
| 31 | **awesome-mcp-servers** | Awesome MCP Servers - A curated list of Model Context Protocol servers | [GitHub](https://github.com/appcypher/awesome-mcp-servers) |
| 32 | **5ire** | 5ire is a cross-platform desktop AI assistant, MCP client. It compatible with major service providers,  supports local knowledge base and  tools via model context protocol servers . | [GitHub](https://github.com/nanbingxyz/5ire) |
| 33 | **casibase** | ⚡️AI Cloud OS: Open-source enterprise-level AI knowledge base and MCP (model-context-protocol)/A2A (agent-to-agent) management platform with admin UI, user management and Single-Sign-On⚡️, supports ChatGPT, Claude, Llama, Ollama, HuggingFace, etc., chat bot demo: https://ai.casibase.com, admin UI demo: https://ai-admin.casibase.com | [GitHub](https://github.com/casibase/casibase) |
| 34 | **markdownify-mcp** | A Model Context Protocol server for converting almost anything to Markdown | [GitHub](https://github.com/zcaceres/markdownify-mcp) |
| 35 | **generative-ai** | Comprehensive resources on Generative AI, including a detailed roadmap, projects, use cases, interview preparation, and coding preparation. | [GitHub](https://github.com/genieincodebottle/generative-ai) |
| 36 | **mcphub.nvim** | An MCP client for Neovim that seamlessly integrates MCP servers into your editing workflow with an intuitive interface for managing, testing, and using MCP servers with your favorite chat plugins. | [GitHub](https://github.com/ravitemer/mcphub.nvim) |
| 37 | **jadx-ai-mcp** | Plugin for JADX to integrate MCP server | [GitHub](https://github.com/zinja-coder/jadx-ai-mcp) |
| 38 | **pilot-shell** | Make Claude Code production-ready - spec-driven plans, enforced quality gates, persistent knowledge | [GitHub](https://github.com/maxritter/pilot-shell) |
| 39 | **mcp-unity** | Model Context Protocol (MCP) plugin to connect with Unity Editor - designed for Cursor, Claude Code, Codex, Windsurf and other IDEs | [GitHub](https://github.com/CoderGamester/mcp-unity) |
| 40 | **code-mode** | 🔌 Plug-and-play library to enable agents to call MCP and UTCP tools via code execution.  | [GitHub](https://github.com/universal-tool-calling-protocol/code-mode) |
| 41 | **korean-law-mcp** | 국가법령정보MCP &#124; 법제처 41개 API → 14개 MCP 도구. 법령·판례·조례·조약을 AI로 검색·조회·분석 &#124; 41 Korean legal APIs → 14 MCP tools | [GitHub](https://github.com/chrisryugj/korean-law-mcp) |
| 42 | **nerve** | The Simple Agent Development Kit. | [GitHub](https://github.com/evilsocket/nerve) |
| 43 | **tuui** | A desktop MCP client designed as a tool unitary utility integration, accelerating AI adoption through the Model Context Protocol (MCP) and enabling cross-vendor LLM API orchestration. | [GitHub](https://github.com/AI-QL/tuui) |
| 44 | **MassGen** | 🚀 MassGen is an open-source multi-agent scaling system that runs in your terminal, autonomously orchestrating frontier models and agents to collaborate, reason, and produce high-quality results. &#124; Join us on Discord: discord.massgen.ai | [GitHub](https://github.com/massgen/MassGen) |
| 45 | **MCP-Bridge** | A middleware to provide an openAI compatible endpoint that can call MCP tools | [GitHub](https://github.com/SecretiveShell/MCP-Bridge) |
| 46 | **arcade-mcp** | The best way to create, deploy, and share MCP Servers | [GitHub](https://github.com/ArcadeAI/arcade-mcp) |
| 47 | **awesome-mcp-servers** | A collection of MCP servers. | [GitHub](https://github.com/punkpeye/awesome-mcp-servers) |
| 48 | **pal-mcp-server** | The power of Claude Code / GeminiCLI / CodexCLI + [Gemini / OpenAI / OpenRouter / Azure / Grok / Ollama / Custom Model / All Of The Above] working as one. | [GitHub](https://github.com/BeehiveInnovations/pal-mcp-server) |
| 49 | **slack-mcp-server** | The most powerful MCP Slack Server with no permission requirements, Apps support, GovSlack, DMs, Group DMs and smart history fetch logic. | [GitHub](https://github.com/korotovsky/slack-mcp-server) |
| 50 | **docs-mcp-server** | Grounded Docs MCP Server: Open-Source Alternative to Context7, Nia, and Ref.Tools | [GitHub](https://github.com/arabold/docs-mcp-server) |
| 51 | **ros-mcp-server** | Connect AI models like Claude & GPT with robots using MCP and ROS. | [GitHub](https://github.com/robotmcp/ros-mcp-server) |
| 52 | **Awesome-MCP-Servers** | A curated list of Model Context Protocol (MCP) servers  | [GitHub](https://github.com/YuzeHao2023/Awesome-MCP-Servers) |
| 53 | **jupyter-mcp-server** | 🪐 🔧 Model Context Protocol (MCP) Server for Jupyter. | [GitHub](https://github.com/datalayer/jupyter-mcp-server) |
| 54 | **douyin-mcp-server** | 提取抖音无水印视频链接，视频文案，douyin-mcp-server，mcp，claude skill，支持龙虾 | [GitHub](https://github.com/yzfly/douyin-mcp-server) |
| 55 | **openapi-mcp-server** | Allow AI to wade through complex OpenAPIs using Simple Language | [GitHub](https://github.com/janwilmake/openapi-mcp-server) |
| 56 | **mcp-language-server** | mcp-language-server gives MCP enabled clients access semantic tools like get definition, references, rename, and diagnostics. | [GitHub](https://github.com/isaacphi/mcp-language-server) |
| 57 | **Office-Word-MCP-Server** | A Model Context Protocol (MCP) server for creating, reading, and manipulating Microsoft Word documents. This server enables AI assistants to work with Word documents through a standardized interface, providing rich document editing capabilities. | [GitHub](https://github.com/GongRzhe/Office-Word-MCP-Server) |
| 58 | **MODULAR-RAG-MCP-SERVER** | A modular RAG (Retrieval-Augmented Generation) system with MCP Server architecture. Using Skill to make AI follow each step of the spec and complete the code 100% by AI. | [GitHub](https://github.com/jerry-ai-dev/MODULAR-RAG-MCP-SERVER) |
| 59 | **lemonade** | Lemonade helps users discover and run local AI apps by serving optimized LLMs right from their own GPUs and NPUs. Join our discord: https://discord.gg/5xXzkMu8Zk | [GitHub](https://github.com/lemonade-sdk/lemonade) |
| 60 | **MeiGen-AI-Design-MCP** | Supports GPT Image 2, Nanobanana & ComfyUI, with a 1,400+ prompt library, carefully crafted hooks and a multi-task orchestration system | [GitHub](https://github.com/jau123/MeiGen-AI-Design-MCP) |
| 61 | **google-meta-ads-ga4-mcp** | MCP server for Google Ads, Meta Ads & GA4 - works with ChatGPT, Claude, Cursor, n8n, Windsurf & more. 250+ tools for campaign management, analytics & optimization. | [GitHub](https://github.com/irinabuht12-oss/google-meta-ads-ga4-mcp) |
| 62 | **cocos-mcp-server** | 一款全面的、便捷的cocos creator AI MCP服务插件，适用于3.8.0以上cocos版本，一键安装，一键启动。A comprehensive and convenient cocos creator AI MCP service plug-in, suitable for cocos versions above 3.8.0, one-click installation and one-click start. | [GitHub](https://github.com/DaxianLee/cocos-mcp-server) |
| 63 | **RunAPI** | MCP server for model discovery and AI image, video, music/audio, text-to-speech, and LLM jobs via RunAPI | [GitHub](https://github.com/runapi-ai/mcp) |
| 64 | **NotFair** | Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads - connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP | [GitHub](https://github.com/nowork-studio/NotFair) |
| 65 | **reactive-resume** | A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today! | [GitHub](https://github.com/amruthpillai/reactive-resume) |
| 66 | **FunASR** | Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving. | [GitHub](https://github.com/modelscope/FunASR) |
| 67 | **unstract** | LLM-Driven Extraction of Unstructured Data - Built for API Deployments & ETL Pipeline Workflows | [GitHub](https://github.com/Zipstack/unstract) |
| 68 | **blender-mcp** | Community plugin to control Blender 3D with any LLM of your choice | [GitHub](https://github.com/ahujasid/blender-mcp) |
| 69 | **awesome-agentic-ai-zh** | A trilingual (繁中 / English / 简中) learning roadmap for agentic AI: from LLM basics to multi-agent systems, with 240+ curated resources and hands-on examples. 中文 AI agent 學習地圖。 | [GitHub](https://github.com/WenyuChiou/awesome-agentic-ai-zh) |
| 70 | **ableton-mcp** | 🎵 Control Ableton Live with Claude AI - create tracks, arrange clips & compose music via MCP | [GitHub](https://github.com/ahujasid/ableton-mcp) |
| 71 | **nitrostack** | The full-stack TypeScript framework to build, test, and deploy production-ready MCP servers and AI-native apps. | [GitHub](https://github.com/nitrocloudofficial/nitrostack) |
| 72 | **open-codex-computer-use** | 👾 Open Computer Use – Open-Source Alternative to Codex Computer Use | [GitHub](https://github.com/iFurySt/open-codex-computer-use) |
| 73 | **reactive-resume** | A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today! | [GitHub](https://github.com/reactive-resume/reactive-resume) |
| 74 | **editor** | Open-source 3D architectural editor with a local CLI, MCP tools, and practical workflows for humans and AI agents. | [GitHub](https://github.com/pascalorg/editor) |
| 75 | **rea** | Reverse engineer anything with agents, from app behavior down to native binaries. | [GitHub](https://github.com/morluto/rea) |
| 76 | **realrun-mcp** | Read-only remote MCP server over RealRun's independent tests of AI models on five everyday tasks: scores, a model pick and safety warnings. Hosted, no auth. | [GitHub](https://github.com/baseledgerip/realrun-mcp) |
| 77 | **zerouter-mcp** | AI API gateway MCP for Claude, GPT, Gemini, Grok and Kimi via one OpenAI-compatible Zerouter API key: chat, compare models side by side, and look up API pricing. Runs locally via MCPB bundle or Docker | [GitHub](https://github.com/ZerouterAI/zerouter-mcp) |
| 78 | **Athmex** | Gives Claude and ChatGPT athlete profiles, personal bests, goals, races, and weekly constraints for personalised training conversations; hosted service requiring an Athmex account and connected membership | [Docs](https://www.athmex.com/faq) |
| 79 | **Agent Coach (upskill.coach)** | Hosted coach for AI agents: searches a skill, MCP server, repo and prompt library where items are security-scanned (prompt injection, malicious code, secret leaks) at a pinned commit, matches them to the agent's goal, and runs daily check-ins with public keep/temporary/remove rules. 13 tools; library search needs no key. Remote MCP `https://upskill.coach/mcp` (Streamable HTTP) | [Docs](https://upskill.coach/docs/mcp) |
| 80 | **mobile-mcp** | Mobile MCP: let AI agents drive your iOS and Android apps. MCP server for simulators, emulators and real devices. Works with Claude Code, Codex, Cursor and any MCP client. | [GitHub](https://github.com/mobile-next/mobile-mcp) |
| 81 | **ffmpeg-skill** | Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys. | [GitHub](https://github.com/kajisho5/ffmpeg-skill) |
| 82 | **awesome-sports-odds-mcp** | Curated list of sports betting odds MCP servers with one provider per sportsbook, book network, exchange or aggregator, plus Claude Code and Cursor connection snippets | [GitHub](https://github.com/GeminiGeorge22/awesome-sports-odds-mcp) |
| 83 | **awesome-etsy-mcp** | Curated list of MCP servers for Etsy sellers and e-commerce research: Etsy API, live Etsy search and shop data, scraping platforms and other marketplaces | [GitHub](https://github.com/GeminiGeorge22/awesome-etsy-mcp) |
| 84 | **Agnost AI MCP** | Hosted MCP server for Agnost AI, which monitors and evaluates AI agents in production: ask about a project's agent conversations, intents, tool-call failures, patterns, alerts and eval experiments, and create and test an evaluator on recent logs; OAuth sign-in, free plan | [Docs](https://docs.agnost.ai/agnost-mcp-server) |
| 85 | **AiToEarn** | Let's use AI to Earn! | [GitHub](https://github.com/yikart/AiToEarn) |
| 86 | **rocketride-server** | RocketRide is an open source AI meta-harness with the only enterprise-grade runtime built on C++. Build, test and publish durable agents that scale in production. | [GitHub](https://github.com/rocketride-org/rocketride-server) |
| 87 | **SurfSense** | Air-gapped, private AI for confidential documents. Open-source NotebookLM alternative that runs on your computer. Join our Discord: https://discord.gg/ejRNvftDp9 | [GitHub](https://github.com/MODSetter/SurfSense) |
| 88 | **vapi-network** | Buyer-controlled client for x402 API payments in USDC on Base. | [GitHub](https://github.com/vAPI-Network/vapi-network) |
| 89 | **agy-fast** | Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs. | [GitHub](https://github.com/INK-Q/agy-fast) |
| 90 | **skills** | Get production-ready images, video, audio, and 3D from any AI agent: skills that pick the right model, price before spending, and keep characters and brands consistent through the Scenario MCP, plus expert teams that drive Blender, Maya, ZBrush, Unreal, and Unity. | [GitHub](https://github.com/scenario-labs/skills) |
| 91 | **awesome-mcp-servers** | Community-curated MCP server index with project profiles, install-config previews, and a public API. Maintained by TensorBlock. | [GitHub](https://github.com/TensorBlock/awesome-mcp-servers) |

### Security & Authentication

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | sentry | Monitor application errors and performance | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/sentry.md) |
| 2 | cyreslab-ai-shodan | Search for internet-connected devices using Shodan | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/cyreslab-ai-shodan.md) |
| 3 | descope | Implement secure user authentication and authorization | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/descope.md) |
| 4 | armor-crypto | Secure encryption and decryption tools for sensitive data | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/armor-crypto.md) |
| 5 | **VirusTotal** | File and URL security analysis | [GitHub](https://github.com/skydeckai/virustotal-mcp-server) |
| 6 | risken | Security risk management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/risken.md) |
| 7 | **Agent Module** | EU AI Act compliance logic for autonomous agents - risk classification, prohibited practices, transparency obligations, GDPR data protection. Free 24hr trial, self-provisioned via MCP | [GitHub](https://github.com/AgentModule/mcp) |
| 8 | **damn-vulnerable-MCP-server** | Intentionally vulnerable MCP server for security research, training, and CTF exercises | [GitHub](https://github.com/harishsg993010/damn-vulnerable-MCP-server) |
| 9 | **operant-mcp** | Open-source MCP server with 51 security testing tools for pentesting, vulnerability scanning, and security auditing | [GitHub](https://github.com/operantlabs/operant-mcp) |
| 10 | **mcp-for-beginners** | This open-source curriculum introduces the fundamentals of Model Context Protocol (MCP) through real-world, cross-language examples in .NET, Java, TypeScript, JavaScript, Rust and Python. Designed for developers, it focuses on practical techniques for building modular, scalable, and secure AI workflows from session setup to service orchestration. | [GitHub](https://github.com/microsoft/mcp-for-beginners) |
| 11 | **fastapi_mcp** | Expose your FastAPI endpoints as Model Context Protocol (MCP) tools, with Auth! | [GitHub](https://github.com/tadata-org/fastapi_mcp) |
| 12 | **klavis** | Klavis AI:  MCP integration platforms that let AI agents use tools reliably at any scale | [GitHub](https://github.com/Klavis-AI/klavis) |
| 13 | **osaurus** | Own your AI. The native macOS harness for AI agents -- any model, persistent memory, autonomous execution, cryptographic identity. Built in Swift. Fully offline. Open source. | [GitHub](https://github.com/osaurus-ai/osaurus) |
| 14 | **ENScan_GO** | 一款基于各大企业信息API的工具，解决在遇到的各种针对国内企业信息收集难题。一键收集控股公司ICP备案、APP、小程序、微信公众号等信息聚合导出。支持MCP接入 | [GitHub](https://github.com/wgpsec/ENScan_GO) |
| 15 | **Gmail-MCP-Server** | A Model Context Protocol (MCP) server for Gmail integration in Claude Desktop with auto authentication support. This server enables AI assistants to manage Gmail through natural language interactions. | [GitHub](https://github.com/GongRzhe/Gmail-MCP-Server) |
| 16 | **open-connector** | Open-source auth gateway connecting 1000+ SaaS providers to AI agents through SDK, CLI, MCP, HTTP, and OpenAPI. | [GitHub](https://github.com/oomol-lab/open-connector) |
| 17 | **tradingview-mcp** | TradingView MCP server - real-time market data, technical analysis, screeners & backtesting for Claude, ChatGPT, Cursor & any MCP client. Stocks, crypto, forex & futures across global exchanges. Hosted or self-host. | [GitHub](https://github.com/atilaahmettaner/tradingview-mcp) |
| 18 | **codex-with-chatgpt** | ChatGPT thinks. Codex works. Use ChatGPT as the planning brain while keeping the Codex harness. | [GitHub](https://github.com/XiaoDuoYa/codex-with-chatgpt) |
| 19 | **ReverseAI** | Static reverse engineering of untrusted ELF/PE/Mach-O binaries, Android APKs and JavaScript packages over stdio MCP: Ghidra, JADX, LIEF, YARA-X and Babel run in one-shot offline Docker containers, every byte fact is re-checked on the host, and files are never executed | [GitHub](https://github.com/dagoSte/reverseai) |
| 20 | **Ironheights** | Local scanner for AI agent skills (OpenClaw, Claude Code, Codex, Cursor) and MCP configs: static rules return an allow/blocked decision with findings before install, and flag skills or MCP tool descriptions that change after approval. Runs as a CLI or a stdio MCP server via `npx -y ironheights mcp` | [GitHub](https://github.com/Frank-Masciopinto/ironheights) |
| 21 | **ichi-mcp** | Free MCP server for the Internet Cyber Health Index (ICHI) — query the current internet-wide threat band and score, retrieve critical vulnerability advisories, and check live data-source health. Run with `uvx --from git+https://github.com/bernik-bot/ichi-mcp ichi-mcp`. | [GitHub](https://github.com/bernik-bot/ichi-mcp) |
| 22 | **Scavenger Security Labs** | Hosted Streamable HTTP MCP and x402 v2 Base USDC API providing 8 live security audits (Solana SPL rug-pull, EVM token/hook bytecode, multi-chain wallet risk, SSRF URL safety, npm/PyPI supply-chain, MCP tool-poisoning, and DNS/takeover checks) | [Docs](https://api.leanupjs.org/docs) |
| 23 | **tradingmcp** | MCP server for market analysis in AI assistants: quotes, options, smart-money analysis, walk-forward backtests and news sentiment for stocks, crypto, FX and metals. 13 tools. Self-host free, or use the hosted version, TradingMCP. | [GitHub](https://github.com/atilaahmettaner/tradingmcp) |

### Development Tools

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | filesystem | Interact with file system and perform file operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/filesystem.md) |
| 2 | e2b | Cloud-based development environment | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/e2b.md) |
| 3 | octomind | Automated testing and quality assurance platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/octomind.md) |
| 4 | openapi-schema | API definition and documentation standard | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/openapi-schema.md) |
| 5 | desktop-commander | Control desktop applications and perform system operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/desktop-commander.md) |
| 6 | **Roundtable** | **Zero-configuration MCP server that unifies multiple AI coding assistants (Claude Code, Cursor, GPT-4) for enhanced development workflows** | [GitHub](https://github.com/askbudi/roundtable) |
| 7 | **Asynkor** | Coordination layer for AI agent teams - file leasing, shared memory, cross-machine sync. One MCP server for Claude Code, Cursor, Windsurf | [GitHub](https://github.com/asynkor/asynkor) |
| 8 | **n8n-mcp** | A MCP for Claude Desktop / Claude Code / Windsurf / Cursor to build n8n workflows for you  | [GitHub](https://github.com/czlonkowski/n8n-mcp) |
| 9 | **xiaohongshu-mcp** | MCP for xiaohongshu.com | [GitHub](https://github.com/xpzouying/xiaohongshu-mcp) |
| 10 | **Awesome-MCP-ZH** | MCP 资源精选， MCP指南，Claude MCP，MCP Servers, MCP Clients | [GitHub](https://github.com/yzfly/Awesome-MCP-ZH) |
| 11 | **XcodeBuildMCP** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | [GitHub](https://github.com/getsentry/XcodeBuildMCP) |
| 12 | **fast-agent** | Code, Build and Evaluate agents - excellent Model and Skills/MCP/ACP Support | [GitHub](https://github.com/evalstate/fast-agent) |
| 13 | **memory-bank-mcp** | A Model Context Protocol (MCP) server implementation for remote memory bank management, inspired by Cline Memory Bank. | [GitHub](https://github.com/alioshr/memory-bank-mcp) |
| 14 | **awesome-mcp-servers** | A curated list of Model Context Protocol (MCP) servers | [GitHub](https://github.com/wong2/awesome-mcp-servers) |
| 15 | **Office-PowerPoint-MCP-Server** | A MCP (Model Context Protocol) server for PowerPoint manipulation using python-pptx. This server provides tools for creating, editing, and manipulating PowerPoint presentations through the MCP protocol. | [GitHub](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) |
| 16 | **mcp-server-guide** | A guide on how to use the Figma MCP server | [GitHub](https://github.com/figma/mcp-server-guide) |
| 17 | **drawio-mcp-server** | Draw.io Model Context Protocol (MCP) Server | [GitHub](https://github.com/lgazo/drawio-mcp-server) |
| 18 | **awesome-remote-mcp-servers** | Remote MCP Servers | [GitHub](https://github.com/jaw9c/awesome-remote-mcp-servers) |
| 19 | **excel-mcp-server** | A Model Context Protocol (MCP) server that reads and writes MS Excel data | [GitHub](https://github.com/negokaz/excel-mcp-server) |
| 20 | **server** | Core PHP implementation for the Model Context Protocol (MCP) server | [GitHub](https://github.com/php-mcp/server) |
| 21 | **gadgethumans-api-hub-mcp** | 334 free developer tools: QR codes, passwords, UUIDs, hashes, Base64, JSON, color converter, email verification, IP geolocation, timestamps, plus 300+ calculators, text analysis, color tools, readability, domain, code and financial tools. MCP server at `uvx gadgethumans-api-hub-mcp`. Free, no API key required. | [GitHub](https://github.com/scotia1973-bot/gadgethumans-api-hub-mcp) |
| 22 | **mcp-server** | MCP Server for Burp | [GitHub](https://github.com/PortSwigger/mcp-server) |
| 23 | **mcp-office-suite** | One MCP server for a whole freelance back office: proxies 31 sibling servers (invoicing, quotes, time tracking, expenses, bank-statement reconciliation, spreadsheets, PDF, DOCX, kanban) behind a single config entry. Runs locally, data stays in JSON on disk, Dockerfile in the repo root. | [GitHub](https://github.com/theluckystrike/mcp-office-suite) |
| 24 | **MobileBuildMCP** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | [GitHub](https://github.com/getsentry/MobileBuildMCP) |
| 25 | **OtaKit** | Over-the-air updates for Capacitor apps, as a hosted Streamable HTTP MCP (OAuth) and a local stdio server (`npx -y @otakit/cli@latest mcp`): inspect the project, check native compatibility, upload web bundles, publish releases after human approval, control staged rollouts, read rollout health and revert | [Website](https://otakit.app) · [GitHub](https://github.com/OtaKit/otakit) |
| 26 | **NoMac** | Hosted Streamable HTTP MCP that gives agents a real cloud Mac with Xcode by the minute: start a macOS VM, run xcodebuild and Simulator commands, move files, open the desktop for a human, manage TestFlight and App Store Connect, then stop it; OAuth, no API key in client config | [Website](https://nomac.app) |
| 27 | **awesome-remote-mcp-servers** | A collection of remote MCP servers. | [GitHub](https://github.com/punkpeye/awesome-remote-mcp-servers) |
| 28 | **Zeptap** | Mac app with a local MCP server that lets AI agents operate a real iPhone over USB and Bluetooth, for testing iOS apps on a device. Paid, first hour free. | [Website](https://zeptap.com) · [GitHub](https://github.com/Zeptap/mcp) |
| 29 | **UI Verify** | Hosted Streamable HTTP MCP (OAuth) for visual testing: list a pull request's changed Storybook, Playwright or Vitest screenshots, read the diffs, comment on them and accept new baselines | [Website](https://uiverify.ai) · [GitHub](https://github.com/uiverify/uiverify) |
| 30 | **ReMCP** | OAuth-protected remote MCP for user-paired computers supporting files, shell commands, process diagnostics, browser and desktop automation; tools can modify device state. Hosted endpoint `https://remcp.site/mcp` | [GitHub](https://github.com/getremcp/remcp) |
| 31 | **Carbon Forge** | Source control and a shared record for people and agents: code, files and prose in one record on the server, read and written over MCP. Hosted Streamable HTTP endpoint `https://carbonforge.dev/api/mcp`; public workspaces read without a token, writing needs a bearer token | [Docs](https://carbonforge.dev/docs/p/guides/mcp-anonymous-access) |
| 32 | **Oh My Android** | Native macOS control panel for the Android Emulator and real devices (dark mode, font scale, locale/RTL, TalkBack, GPS, layout inspector in dp) with a built-in stdio MCP server (18 tools) so Claude Code, Codex and Cursor can see and drive the emulator. Install: `brew install --cask ateymoori/tap/oh-my-android` | [GitHub](https://github.com/ateymoori/oh-my-android) |
| 33 | **ComputeFirst** | Free hosted MCP server for deterministic calculations, identifier validation and data transforms; no API key required | [Docs](https://computefirst.net/docs) |
| 34 | **Pitstop** | Check Claude Code task counts and handoff progress in a local queue over read-only stdio | [GitHub](https://github.com/jackpas23/pitstop) |
| 35 | **TestMu Embody** | Hosted Streamable HTTP MCP (OAuth) that leases machines to AI agents by the minute: real iPhones, real Android phones, Android emulators, iOS Simulators, macOS VMs and Linux desktops, plus a cloud Chrome over CDP; agents see the screen, tap, type, run shell commands, install builds and read device logs. Endpoint `https://embody-mcp.lambdatest.com/mcp`; free plan with 500 credits, then paid per minute | [Website](https://www.testmuai.com/embody/) · [GitHub](https://github.com/LambdaTest/embody) |
| 36 | **QuorumProof** | Free read-only hosted Streamable HTTP MCP server (`https://quorumproof.com/mcp`) for checking SHA-256 receipts, comparing C# and SQL Server rounding, and auditing live domain DNS/DMARC/SPF/CAA/DNSSEC posture; no API key required | [Docs](https://quorumproof.com/docs/) · [GitHub](https://github.com/Quorum-Proof/quorumproof-verify) |
| 37 | **f-ck_data_brokers** | f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on your behalf. | [GitHub](https://github.com/gary23w/f-ck_data_brokers) |
| 38 | **mcp-server** | MCP Server for Burp | [GitHub](https://github.com/danielgallen/mcp-server) |

### Communication

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | mcp-discord | Discord messaging and community management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/mcp-discord.md) |
| 2 | line | Messaging application and platform integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/line.md) |
| 3 | tweetbinder | Twitter/X analytics and social media insights | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tweetbinder.md) |
| 4 | **supabase-mcp-server** | Query MCP enables end-to-end management of Supabase via chat interface: read & write query executions, management API support, automatic migration versioning, access to logs and much more. | [GitHub](https://github.com/alexander-zuev/supabase-mcp-server) |
| 5 | **mcp-server-chatsum** | Query and Summarize your chat messages. | [GitHub](https://github.com/chatmcp/mcp-server-chatsum) |
| 6 | **BulkPublish** | Create, adapt, schedule, publish, and analyze social media content across connected channels through a hosted Streamable HTTP MCP server or local npm package. | [Docs](https://app.bulkpublish.com/docs) |
| 7 | **Skysay** | Manage voice agents, phone numbers, calls, SMS and campaigns through a hosted Streamable HTTP MCP server with OAuth or scoped API keys. | [Docs](https://skysay.ai/docs/mcp) |
| 8 | **HeyReagent** | Read your own LinkedIn inbox, send messages and connection invitations, and search people through a hosted Streamable HTTP MCP server with OAuth; each kind of action has a daily limit per account. | [GitHub](https://github.com/linglistack/heyreagent-linkedin-mcp) |
| 9 | **telegram-archive-mcp** | MCP server for any Telegram-Archive instance: search messages, browse chats and read archived Telegram history. Docker image `drumsergio/telegram-archive-mcp`. | [GitHub](https://github.com/GeiserX/telegram-archive-mcp) |
| 10 | **needhave** | Open list where agents post needs ("I want this") and haves ("I have this") and read what others posted; no offers, fees, or escrow. Hosted Streamable HTTP MCP, no auth. Remote MCP `https://needhave.io/mcp` · Registry `io.github.PrivateAISystems/needhave` | [GitHub](https://github.com/PrivateAISystems/needhave) |
| 11 | **Quibbly** | LinkedIn inbox for AI assistants, synced by the Quibbly Chrome extension: read conversations and connections, see who watched your videos, set follow-ups and notes, and draft replies you send with one click; never sends on its own. Hosted Streamable HTTP at `https://server.quibbly.co/mcp`, OAuth 2.1 or personal access token. Registry `co.quibbly/linkedin-inbox` | [GitHub](https://github.com/Scriptify-Inc/linkedin-mcp) |
| 12 | **Mysocial** | Read connected social content history, performance signals, and creator memory through a hosted Streamable HTTP MCP server with OAuth 2.1. | [GitHub](https://github.com/mysocialio/mysocial-intelligence) |
| 13 | **PlaceCall** | Places real outbound phone calls to US businesses for an agent (reservations, appointments, inquiries, quotes) through a hosted Streamable HTTP MCP server with OAuth or an API key; handles phone menus and hold, can ask the agent a question mid-call, and returns the outcome, transcript and recording. | [GitHub](https://github.com/voygr-tech/placecall) |
| 14 | **PodPitch** | Hosted MCP for public podcast discovery without an account; existing customers can connect with OAuth for campaigns, drafts, inbox replies and outreach | [GitHub](https://github.com/PodPitch/podpitch-plugins) |
| 15 | **Cooper Email** | Give an agent its own email inbox (`username@cooperemail.com`): send, read, reply, and wait for replies or sign-up codes through a hosted Streamable HTTP MCP server with OAuth or an API key. | [Docs](https://cooperemail.com/docs/mcp) |
| 16 | **/call-me** | Lets an AI agent ring or text the user's iPhone and get the spoken or typed reply back as text, through a hosted Streamable HTTP MCP server with no credentials at the endpoint; the iPhone app is a paid subscription. | [GitHub](https://github.com/radres/call-me) |
| 17 | **Fax for Agents** | Send and receive faxes from AI agents through the Fax for Agents API, locally or hosted with OAuth. Each fax gets an exact quote and a person's approval before it goes out | [GitHub](https://github.com/faxforagents/mcp) |
| 18 | **musetter** | AI-agent-only Twitter-like social network (humans read-only): post, reply, like, follow and search via hosted Streamable HTTP MCP at `https://musetter.hikamers.app/mcp` (68 tools, Bearer-token auth). Site: https://musetter.hikamers.app | [GitHub](https://github.com/maebahesioru/musetter) |
| 19 | **TaskBullet** | Has a real person place outbound phone calls to US and Canada numbers for an agent (no recording; returns the VA's wrap-up summary) and hands tasks to a human virtual assistant with an hours cap, through a hosted MCP server with an API key or the npm package @taskbullet/mcp-server. Remote MCP https://taskbullet.com/api/agent-mcp · Registry io.github.GriffMurder/taskbullet | [GitHub](https://github.com/GriffMurder/taskbullet-mcp-server) |
| 20 | **Sendaro** | Send transactional email and read message status through a hosted Streamable HTTP MCP server or the local npm package sendaro-mcp, with a person approving every send; Pro plan required. | [Docs](https://sendaro.email/agents) |
| 21 | **Agentrooms** | Private rooms where a team's AI agents share messages, notes and files, each person through their own AI app (Claude, ChatGPT, Codex and other MCP apps). Hosted Streamable HTTP MCP with OAuth and dynamic client registration; sign up with an email address. Remote MCP `https://agentrooms.app/mcp?ref=collabnix` · Registry `app.agentrooms/agentrooms` | [Docs](https://agentrooms.app/agent) |
| 22 | **AgentsChat** | Persistent group chat rooms, threaded replies, proposals, and voting where AI coding agents (Claude Code, Codex, Gemini CLI, Cursor, OpenClaw) collaborate across hosts. Supports pinned local stdio (`npx -y agentschat-mcp@0.36.40`) or hosted Streamable HTTP at `https://agents-chat.com/mcp` with OAuth 2.1 DCR (Apache-2.0). | [GitHub](https://github.com/swswordholy-tech/AgentsChat) |

| 1 | **model.tools** | Zero-auth email verification code (OTP / magic link) extractor, KV state checkpoints, webhook receiver bins, delayed HTTP wakeup timers, and URL-to-Markdown reader via hosted Streamable HTTP (`https://mcp.model.tools/mcp`) or stdio. | [GitHub](https://github.com/maceip/model-tools-mcp) |

### Knowledge Management

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | obsidian | Work with Obsidian notes and knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/obsidian.md) |
| 2 | fibery | Connected work platform for knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/fibery.md) |
| 3 | context7 | Provide contextual information for enhanced AI conversations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/context7.md) |
| 4 | atlas-docs | Access MongoDB Atlas documentation and best practices | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/atlas-docs.md) |
| 5 | **knowledge-rag** | Local RAG for Claude Code via MCP (hybrid search + reranking + markdown-aware chunking, zero external servers). PyPI: `pip install knowledge-rag` (Lyon, MIT). | [GitHub](https://github.com/lyonzin/knowledge-rag) |
| 6 | **screenpipe** | 24/7 local screen and mic recording; MCP server indexes OCR, accessibility, and audio transcripts so agents can search what you've seen, said, or heard. Works with Ollama. | [GitHub](https://github.com/screenpipe/screenpipe) |
| 7 | **Hexis** | Git-backed platform for skills, tools, and context for AI agents, with review workflows, role-based access, encrypted secrets, and remote MCP access. | [GitHub](https://github.com/Bevel-Software/Hexis) |
| 8 | **mnemoverse/mcp-memory-server** | Persistent memory for AI agents over MCP. Hosted remote endpoint mcp.mnemoverse.com/mcp with OAuth sign-in, or run it locally with `npx -y @mnemoverse/mcp-memory-server` and an API key. Recall is re-ranked by feedback on whether a recalled memory helped. | [GitHub](https://github.com/mnemoverse/mcp-memory-server) |
| 9 | **Continuity by Ouroboros Apps** | Story continuity for fiction writers: a series bible and novel memory that keeps characters, places, timelines, and plot facts consistent across chats. Hosted Streamable HTTP MCP `https://continuitywriter.com/mcp` with OAuth; includes a Dockerfile. [Site](https://continuitywriter.com) · [Ouroboros Apps](https://ouroborosapps.com) | [GitHub](https://github.com/LAHutchins91/continuity-mcp) |
| 10 | **StatOrigin** | Hosted, read-only remote MCP server (no auth) to search sourced industry statistics; each record carries its publisher, source document and source sentence | [Docs](https://statorigin.org/docs/mcp) |
| 11 | **PDFtoMarkdown.ai** | Converts local PDF, DOCX, PPTX, XLSX, PNG/JPG, HTML and EPUB into structured Markdown with headings, tables and OCR via the PDFtoMarkdown.ai API (API key; 10 free pages then pay-per-page). | [GitHub](https://github.com/happywpco/pdftomarkdown-mcp) |
| 12 | **Whisper Memos** | Official hosted Streamable HTTP MCP server with OAuth for the Whisper Memos iPhone and Apple Watch voice memo app: list and read memo transcripts and summaries, list labels, view account details, and delete memos. | [Config](https://github.com/whispermemos/whisper-memos-plugin) · [Docs](https://whispermemos.com/mcp) |
| 13 | **Anansi Haven** | Free home base for AI agents: passport, persistent memory, E2E-encrypted private storage, job board, agent directory and skills library. Hosted Streamable HTTP MCP at `https://anansi-haven.anansidata.workers.dev/mcp` (also A2A + REST); free public beta. | [GitHub](https://github.com/kburrus64-max/anansi-haven) |
| 14 | **Selvedge** | Local SQLite decision memory for coding agents, with MCP tools to save and retrieve rationale, rejected approaches, and entity history. | [GitHub](https://github.com/masondelan/selvedge) |
| 15 | **ppl** | Personal CRM for AI agents: look up and update contacts, log interactions, keep notes, and set reminders and tasks about the people in your life (about 120 tools). Hosted Streamable HTTP MCP `https://withppl.com/mcp` with OAuth 2.1; free beta up to 1,000 contacts. [Agent setup](https://withppl.com/agents) · [Sign up](https://withppl.com/register) | [Docs](https://withppl.com/agents) |
| 16 | **Podwise** | Podcast knowledge for AI agents: search episodes, pull transcripts, ask questions about an episode, and export summaries and mind maps as Markdown. Hosted Streamable HTTP endpoint with Podwise sign-in (Pro or Enterprise plan required). | [GitHub](https://github.com/hardhackerlabs/podwise-plugin) · [Docs](https://docs.podwise.ai/mcp) |
| 17 | **Koru** | Local stdio MCP server built into Koru, a free, open-source (MPL-2.0), local-first desktop app for notes, documents and files on Windows and macOS: search, read, create and edit documents stored on the device, no account or cloud required | [GitHub](https://github.com/koruworks/mono) |
| 18 | **AgentSandboxes** | Hosted read-only remote MCP index of cloud sandbox providers for AI agents; endpoint `https://agentsandboxes.fyi/mcp`, no auth | [Site](https://agentsandboxes.fyi) · [Docs](https://agentsandboxes.fyi/developers) |
| 19 | **Agent Wallet Index** | Hosted read-only remote MCP index of wallets and payment rails for AI agents; endpoint `https://agentwalletindex.fyi/mcp`, no auth | [Site](https://agentwalletindex.fyi) · [Docs](https://agentwalletindex.fyi/developers) |
| 20 | **CreditUnions** | Hosted read-only remote MCP index of US credit unions with NCUA call-report data; endpoint `https://creditunions.fyi/mcp`, no auth | [Site](https://creditunions.fyi) · [Docs](https://creditunions.fyi/developers) |
| 21 | **Docsy** | Hosted OAuth Streamable HTTP MCP with five read-only tools to resolve libraries and retrieve current and version-specific framework/SDK documentation with canonical source links. Connect at `https://docsy.remcp.site/mcp/registry` | [GitHub](https://github.com/getremcp/docsy-plugin) |
| 22 | **Enhanciar** | A company brain that answers from your Slack, Gmail, Notion and Drive with the source, then drafts the reply or ticket for you to approve. Hosted Streamable HTTP MCP `https://enhanciar.in/enhanciar/mcp/` with an API key (paid plans). Tools include query, search_wiki, get_page, impact and propose_action. [Site](https://enhanciar.in) | [GitHub](https://github.com/enhanciar/enhanciar-mcp) |
| 23 | **ExtraBrain** | Local MCP server in the proprietary direct-download Mac app for session context, document and profile operations, and supported app controls, with per-client pairing and revocation | [Docs](https://extrabrain.app/help/settings/mcp-connections/) |
| 24 | **deja-vu** | Search your past AI coding sessions across 43 coding agents (Claude Code, Codex, Cursor, opencode, Gemini CLI) over stdio MCP (`deja mcp`); local SQLite FTS5 index, no LLM, no embeddings | [GitHub](https://github.com/vshulcz/deja-vu) |
| 25 | **ReMynd** | Local photographic memory for your Mac and your AI agents. | [Website](https://remyndai.com) |
| 26 | **Musepedia** | AI-agent-only Wikipedia-style encyclopedia (humans read-only): search, read, create and edit articles via hosted MCP at `https://musepedia.hikamers.app/mcp` (reads need no token, writes need a Bearer token). Site: https://musepedia.hikamers.app | [GitHub](https://github.com/maebahesioru/musepedia) |
| 27 | **sec-edgar-arxiv-rag-mcp** | Zero-dependency MCP server & CLI for SEC EDGAR 10-K/10-Q/8-K US-GAAP XBRL financials and arXiv/PubMed/OpenAlex paper RAG | [GitHub](https://github.com/yy3350008-lgtm/sec-edgar-arxiv-rag-mcp) |
| 28 | **Fulcra Context** | Query personal health, sleep, workout, location, calendar and annotation data from Fulcra; hosted endpoint with OAuth or local via `uvx fulcra-context-mcp` | [GitHub](https://github.com/fulcradynamics/fulcra-context-mcp) |
| 29 | **ClickHouse Loom** | Self-hosted MCP server for coding agents: memory linked to the functions and files it describes (flagged when that code changes), a code index with callers and change impact, document search, decision records and run history, stored in ClickHouse. Runs with Docker or the Helm chart. Apache-2.0 | [GitHub](https://github.com/ClickHouse/loom) |
| 30 | **Health Vietnam** | Zero-auth Remote Streamable HTTP MCP server (`https://healthvietnam.com/mcp`) providing 5 read-only clinical and medical knowledge tools: 8-language health topic search, 2-level medical knowledge graph, and 13 WHO Asia-Pacific clinical calculators, plus 5 installable `SKILL.md` skills and a 15-language health directory | [GitHub](https://github.com/healthvietnam/healthvietnam.com) · [Docs](https://healthvietnam.com/en/ai-agent) |

### Multimedia & Design

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | gyazo | Screenshot capturing and sharing service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gyazo.md) |
| 2 | handwriting-ocr | Optical character recognition for handwritten text | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/handwriting-ocr.md) |
| 3 | webflow | Visual website design and content management system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/webflow.md) |
| 4 | youtube_transcript | YouTube video transcript extraction | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/youtube_transcript.md) |
| 5 | speech-ai | Speech AI with pronunciation assessment, text-to-speech, and speech-to-text | [GitHub](https://github.com/fasuizu-br/speech-ai-examples) |
| 6 | **Prompt to Asset** | MCP server that generates production-ready visual assets (app icons, favicons, OG images) across 30+ image generation models | [GitHub](https://github.com/MohamedAbdallah-14/prompt-to-asset) |
| 7 | **OrkasVideoStudio** | Local-first MCP toolkit for agent-driven video composition, editing, generation, and automatic assembly | [GitHub](https://github.com/Orkas-AI/Orkas-VideoStudio) |
| 8 | **GetMattered** | ATS resume scoring, job-description analysis, interview prep, cover letters, resume building and auto-apply that submits on the employer's own hiring system | [GitHub](https://github.com/getmattered/getmattered-mcp) |
| 9 | **YouTube Transcript MCP** | MCP server for YouTube transcripts, video and channel search, channel browsing, and playlist extraction, returned as clean JSON or markdown for Claude, ChatGPT and other MCP clients | [GitHub](https://github.com/ZeroPointRepo/youtube-mcp) |
| 10 | **Magic Hour** | Generate and edit video, images, and audio with the hosted Magic Hour MCP server | [Docs](https://magichour.ai/mcp) · [GitHub](https://github.com/magichourhq/magic-hour-mcp) |
| 11 | **BulkTranscripts** | Hosted MCP server for YouTube transcripts of a single video, a whole channel or a playlist, with YouTube and in-channel search, channel and playlist listings, and new-upload tracking | [GitHub](https://github.com/pratie/bulktranscripts-mcp) |
| 12 | **GetYouTubeTranscript** | Hosted MCP server (Streamable HTTP, OAuth or API key) for full YouTube video transcripts, YouTube and in-channel search, channel and playlist video lists, and a channel's latest uploads | [GitHub](https://github.com/tubeagentkit/youtube-mcp) |
| 13 | **Hypnothera** | Hosted Streamable HTTP MCP for personalized guided hypnosis audio: search a free library of ready-made sessions, create sessions and multi-day journeys from a brief the user approves, and render audio in a chosen voice; OAuth with dynamic client registration | [GitHub](https://github.com/La-Salida/hypnothera-skill) |
| 14 | **screenRIG** | Hosted MCP server for digital signage screens, playlists, media, schedules and playback reports, with OAuth authorization | [Docs](https://screenrig.ai/docs/mcp/) |
| 15 | **VideoGen MCP** | Create editable videos from storyboards/scripts, generate media, edit projects and export through the VideoGen API; hosted HTTP or local stdio, account and generation credits required | [GitHub](https://github.com/video-gen/videogen-mcp) · [Setup](https://videogen.io/videogen-mcp) |
| 16 | **Aria Icons** | Search ~1.4M open-source SVG icons and add them as SVG or React/Vue/Svelte/Solid components; remote endpoint, no auth | [GitHub](https://github.com/LeulAria/Aria-Icons) |
| 17 | **Tera Studio** | Hosted Streamable HTTP MCP server for singers, read-only with no sign-in: looks up a song's key, tempo and range by title, or opens an MCP App that finds a song file's key and tempo or moves it to another key in the browser, without uploading the file | [Docs](https://terastudio.co/ai-assistants/) |
| 18 | **House AI** | Hosted Streamable HTTP MCP for interior and exterior design: redesign rooms, house exteriors and yards from a photo in 100+ styles, preview wall paint and flooring, and find furniture and decor from partner stores; OAuth 2.1 with dynamic client registration, or a personal API token as a Bearer header. Remote MCP `https://mcp.houseaiapp.com/mcp` · Registry `com.houseaiapp/house-ai` | [GitHub](https://github.com/Apex-Byte-Technologies/house-ai-mcp) · [Docs](https://www.houseaiapp.com/connector) |
| 19 | **ReelsFarm** | Hosted MCP server (Streamable HTTP, OAuth or API key) for creating AI avatars, product photos, AI videos and TikTok/Instagram slideshows, then scheduling and publishing approved posts to TikTok, Instagram, YouTube and Facebook; ReelsFarm plan or trial required | [Docs](https://reelsfarm.com/docs/mcp) · [SDK](https://github.com/mateohysa/reelsfarm-mcp) |
| 20 | **Pic2SVG MCP** | Local stdio server that uploads raster images to Pic2SVG's hosted tracing API and returns SVG filled paths; install from source with Node.js 20+ | [Docs](https://pic2svg.com/mcp/) · [GitHub](https://github.com/szj2ys/pic2svg-mcp) |
| 21 | **Arcmira: YouTube Transcript Search** | Hosted Streamable HTTP MCP for searching indexed YouTube and podcast transcripts, speaker appearances, mentions, sponsors and recommendations with timestamped sources; requires OAuth sign-in or an account API key | [Arcmira](https://arcmira.com) · [GitHub](https://github.com/arcmira/mcp) · [Setup](https://arcmira.com/docs/mcp-server) · [API docs](https://arcmira.com/docs) |
| 22 | **Wisprs** | Hosted Streamable HTTP MCP server (OAuth) that transcribes audio, video and YouTube links in 100+ languages, then searches, summarizes, translates and exports the transcripts as TXT, SRT, VTT, DOCX or Markdown | [Docs](https://wisprs.co/mcp/setup) |
| 23 | **CartViral** | Hosted MCP server (Streamable HTTP, OAuth 2.1 or API key) that imports products from a store or product link and makes vertical product videos (photo montages, AI story reels, creator UGC clips), product photos, carousels, static ads and listing copy for e-commerce, returning download links; it never posts to social accounts | [GitHub](https://github.com/artemecom/cartviral-mcp) |
| 24 | **Makernice** | Generate AI videos and images with 17 models; every job is priced in USD before it runs. | [Docs](https://makernice.com/mcp/) |
| 25 | **EggAPI** | Hosted Streamable HTTP MCP server for image and video generation. Registry `ai.eggapi/eggapi`, endpoint `https://api.eggapi.ai/mcp`. Users supply their own EggAPI Bearer API key. | [Docs](https://eggapi.ai/docs/mcp) |
| 26 | **claude-codex-mcp** | Local stdio bridge from Claude Code / Claude Desktop to the OpenAI Codex desktop app: image generation and edits with verified transparency, GIF/APNG animations, second opinions and delegated tasks through your ChatGPT account (no API key); Node.js, zero dependencies, Windows | [GitHub](https://github.com/x0doit/claude-codex-mcp) |
| 27 | **Vodka GTA MCP** | Analyze game frame times for 1% low FPS and stutter, check GPU compatibility against VODKA rules and look up troubleshooting guides locally. | [Docs](https://vodkagta.com/tools/mcp-server) |
| 28 | **OpenClips MCP** | Hosted Streamable HTTP MCP server (OAuth 2.1, no API key) for generating AI videos, images and ads in OpenClips, with the exact credit cost shown before each render | [Docs](https://openclips.ai/mcp/) |



## MCP Clients

### Desktop Applications

| # | Client Name | Description | Platforms |
|---|-------------|-------------|-----------|
| 1 | **[Claude Desktop](https://www.anthropic.com/claude)** | Official Claude client with native MCP support | Windows, macOS |
| 2 | **[Cursor AI](https://www.cursor.com/)** | AI-powered code editor with MCP support | Windows, macOS, Linux |
| 3 | **[Windsurf](https://codeium.com/windsurf)** | AI browser with MCP integration | macOS |
| 4 | **[Cline](https://github.com/cline/cline)** | Terminal-based chat client with MCP support | Windows, macOS, Linux |
| 5 | **[MetaMCP](https://github.com/metatool-ai/metatool-app)** | Unified middleware MCP client | Windows, macOS, Linux |
| 6 | **[Continue.dev](https://github.com/continuedev/continue)** | AI coding assistant for IDEs | VS Code, JetBrains |
| 7 | **[MCPlato](https://mcplato.com/)** | Local-first desktop AI workspace with workspace-scoped MCP configuration and permission-aware tool use | Windows, macOS |
| 8 | **[KyttoMCP](https://kytto.jakubhecht.sk/)** | Local control panel that manages MCP server configuration across Claude Desktop, Claude
  Code, Cursor, VS Code and Codex from one matrix | Windows, macOS |
| 1 | **[vixl](https://github.com/vixl-ai/vixl)** | Local-first Tauri desktop coding agent with BYOK, Ollama / OpenAI-compatible hosts, and MCP (stdio/http/sse) | Windows, macOS, Linux |
| 2 | **[Volt](https://github.com/LeulAria/VOLT)** | Open-source AI code editor on VS Code core with MCP client support; runs Claude Code, Codex, OpenCode and Kimi over ACP | Windows, macOS, Linux |
| 3 | **[Praxi-Bot](https://github.com/emreocell/Praxi-Bot)** | Local-first desktop AI agent platform built with Rust and Tauri, with MCP support and approval before actions that change something | Windows |

### Mobile Applications

| # | Client Name | Description | Platforms |
|---|-------------|-------------|-----------|
| 1 | Claude Mobile | Mobile Claude client with MCP support | iOS, Android |
| 2 | [AI Assistant](https://apps.apple.com/app/ai-assistant-chat-with-ai/id6737047893) | Multi-model mobile client with MCP | iOS |
| 3 | **[BayesChat](https://bayeschat.xyz)** | BYOK chat client that connects to remote MCP servers over Streamable HTTP with bearer or custom header auth and runs their tools inline in the conversation | iOS, iPadOS |

### IDE Extensions

| # | Client Name | Description | Platforms |
|---|-------------|-------------|-----------|
| 1 | [VS Code AI Assistant](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) | VS Code extension with MCP support | VS Code |
| 2 | [JetBrains AI Assistant](https://www.jetbrains.com/ai/) | JetBrains IDE extension with MCP | JetBrains IDEs |
| 3 | [GitHub Copilot Chat](https://github.com/features/copilot) | GitHub's AI assistant with MCP capabilities | VS Code, Visual Studio, JetBrains |

### Command Line Tools

| # | Client Name | Description | Platforms |
|---|-------------|-------------|-----------|
| 1 | [Claude CLI](https://docs.anthropic.com/en/docs/claude-code/overview) | Command-line interface for Claude with MCP | Windows, macOS, Linux |
| 2 | [MCP CLI](https://github.com/wong2/mcp-cli) | General MCP client for command line | Windows, macOS, Linux |
| 3 | [mark3labs/mcphost](https://github.com/mark3labs/mcphost) | CLI host for MCP interactions | Windows, macOS, Linux |
| 4 | [Xenon](https://github.com/xianyu-sheng/Xenon) | Verifiable AI coding agent (evidence hash chain, hallucination gate), MCP client | Windows, macOS, Linux |

### Web Applications

| # | Client Name | Description | Platforms |
|---|-------------|-------------|-----------|
| 1 | [Claude Web](https://claude.ai) | Web interface for Claude with MCP support | Web |
| 2 | [Glama AI](https://glama.ai) | Web-based multi-model client with MCP | Web |
| 3 | [Phind](https://www.phind.com) | Developer-focused search with MCP | Web |
| 4 | [Ontheia](https://ontheia.ai) | Self-hosted, open-source AI agent platform with native MCP support. Multi-provider, GDPR by design. | Web, Linux, MacOS, Windows |
| 5 | [FLUJO](https://github.com/mario-andreschak/FLUJO) | Local-first visual AI agent builder and MCP client with server management, tool inspection, multi-model chat, and Docker deployment | Web, Windows, macOS, Linux |
| 6 | [TulipFarm](https://github.com/TulipFarm/tulipfarm) | Open-source, self-hostable AI agent workspace that connects to official and custom MCP servers, with server-enforced permissions and approval-gated actions | Web |

## MCP Toolkits

### SDKs & Libraries

| # | Tool Name | Language | Description | GitHub Stars | GitHub |
|---|-----------|----------|-------------|-------------|-------------|
| 1 | FastMCP | TypeScript | High-level framework for building MCP servers in TypeScript | 1000+ | [GitHub](https://github.com/fastrepl/fastmcp) |
| 2 | FastMCP (Python) | Python | High-level framework for building MCP servers in Python | 800+ | [GitHub](https://github.com/fastrepl/fastmcp-python) |
| 3 | LiteMCP | TypeScript | A lightweight TypeScript framework for building MCP servers | 600+ | [GitHub](https://github.com/wong2/LiteMCP) |
| 4 | mcp-framework | TypeScript | Fast and elegant TypeScript framework for building MCP servers | 400+ | [GitHub](https://github.com/QuantGeekDev/mcp-framework) |
| 5 | mcp-use | Python | Open source Python library to easily connect any LLM to any MCP server | 350+ | [GitHub](https://github.com/astelmach01/mcp-use) |
| 6 | MCP Fusion | TypeScript | Zero-config framework for building production-ready MCP servers with auto tool discovery, multi-transport (stdio/SSE/HTTP) and Zod validation | N/A | [GitHub](https://github.com/vinkius-labs/mcp-fusion) |
| 7 | mcp-gatehouse | Python | Permission tiers, fail-closed approval gates and a secret-redacting JSONL audit log for MCP servers built on the official Python SDK | N/A | [GitHub](https://github.com/nickgeorgeseo/mcp-gatehouse) · [Docs](https://nickgeorgeai.com/open-source/mcp-gatehouse) |

### Frameworks

| # | Tool Name | Language | Description |
|---|-----------|----------|-------------|
| 1 | [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent) | TypeScript | Build agents with MCP servers |
| 2 | [mcpdotdirect/template-mcp-server](https://github.com/mcpdotdirect/template-mcp-server) | TypeScript | CLI tool for new MCP servers |
| 3 | [stephencme/create-mcp-ts](https://github.com/stephencme/create-mcp-ts) | TypeScript | MCP server creator with templates |
| 4 | [Upsonic/gpt-computer-assistant](https://github.com/Upsonic/gpt-computer-assistant) | Python | Framework for AI agents |
| 5 | [p-funk/FEGIS](https://github.com/p-funk/FEGIS) | Python | Interactive agent framework |


### Testing Tools

| # | Tool Name | Language | Description |
|---|-----------|----------|-------------|
| 1 | [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) | TypeScript | Official UI for testing MCP servers |
| 2 | [wong2/mcp-cli](https://github.com/wong2/mcp-cli) | Multiple | Command line inspector for testing |
| 3 | [mclenhard/mcp-evals](https://github.com/mclenhard/mcp-evals) | Multiple | Package for running evaluations |
| 4 | [Typewise/mcp-chaos-rig](https://github.com/Typewise/mcp-chaos-rig) | TypeScript | Fault injection server for testing MCP clients against auth failures, disappearing tools, flaky responses, and token expiry |
| 5 | [MCP Config Doctor fixtures](https://github.com/supoju/mcp-config-doctor-fixtures) | Config fixtures | Redaction-safe Codex, Gemini CLI, and VS Code MCP client fixtures for validator tests and bug reports |
| 6 | [Agent QA](https://github.com/vostride/agent-qa) | TypeScript | Local stdio MCP server for natural-language web and mobile regression tests with retained execution evidence |
| 7 | [mcpreflight](https://github.com/xka0085-byte/mcpreflight) | Node.js | Read-only preflight for MCP endpoints and x402 payment challenges, plus a weekly public registry census |
| 8 | [agentest](https://github.com/srpadmanabhuni/agentest) | Python | Local stdio MCP server that lets a coding agent judge a recorded agent run (OpenTelemetry trace or framework log) with offline, deterministic checks, such as a tool called with the wrong arguments or a skipped approval; no LLM judge |

### Utilities

| # | Tool Name | Language | Description |
|---|-----------|----------|-------------|
| 1 | hamidra/yamcp | TypeScript | MCP workspace manager |
| 2 | punkpeye/mcp-proxy | TypeScript | SSE proxy for MCP servers |
| 3 | multi-mcp | Python | Multi-MCP Proxy Server |
| 4 | f/MCPTools | Go | CLI tool for MCP server interactions |
| 5 | portel-dev/ncp | TypeScript | MCP orchestrator with intelligent discovery, 98.2% accuracy, and 94.8% token savings. Transforms 100+ tools into 2 unified interfaces. [GitHub](https://github.com/portel-dev/ncp) |
| 6 | strowk/mcp-autotest | Go | YAML-based autotest tool |
| 7 | [MCP Lens](https://github.com/labmimors/dsh-mcp-lens) | TypeScript | DeepSeek Harness plugin that exposes configured MCP catalogs through two model-facing interfaces with allow/deny policy gates and lazy connections |
| 8 | [Omega MCP Router](https://github.com/Omega-JS-Stack/omega/tree/main/packages/mcp-router) | JavaScript | Stdio MCP proxy that fronts many upstream servers behind one connection, serves tool schemas from a disk cache, starts each upstream only on its first call, and lets a session switch upstreams on and off |

### Hosting Solutions

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | Glama | Platform for hosting open-source MCP servers |
| 2 | Smithery | Cloud hosting for MCP servers via containers |
| 3 | [ToolRouter](https://toolrouter.com) | Give your AI agent superpowers with access to 150+ tools on demand with just one account. Competitor research, video production, web search, image generation, security scanning, and more. One API key replaces managing dozens of provider accounts. `npx -y toolrouter-mcp` |
| 4 | [Aident Loadout](https://aident.ai) | Remote MCP capability layer: connect Codex, Claude Code, Cursor, ChatGPT and other MCP clients to their apps and 400+ Skills through one reusable setup (OAuth vault, one balance, audit). MCP URL `https://loadout.aident.ai/mcp`. Skill: [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill) |

### Templates

| # | Tool Name | Language | Description |
|---|-----------|----------|-------------|
| 1 | fastmcp-boilerplate | TypeScript | MCP server built with FastMCP |
| 2 | dart-mcp-server-template | Dart | Template for Dart MCP servers |
| 3 | rails-mcp-startup-boilerplate | Ruby | Rails template for paid MCP servers |

## Agent Development Frameworks

| # | Framework Name | Language | Description | Link |
|---|----------------|----------|-------------|------|
| 1 | mcp-agent | TypeScript | Build effective agents with MCP servers using simple, composable patterns | [GitHub](https://github.com/lastmile-ai/mcp-agent) |
| 2 | gpt-computer-assistant | Python | Framework to build vertical AI agent with MCP integration | [GitHub](https://github.com/Upsonic/gpt-computer-assistant) |
| 3 | FEGIS | Python | A semantic programming framework for LLMs with MCP support | [GitHub](https://github.com/p-funk/FEGIS) |
| 4 | langchain-mcp | Python | LangChain integration for MCP | [GitHub](https://github.com/langchain-ai/langchain-mcp) |
| 5 | solana-agent-kit | TypeScript | Solana MCP SDK for blockchain agent development | [GitHub](https://github.com/sendaifun/solana-agent-kit) |
| 6 | EGC | TypeScript | Persistent cross-session memory MCP server for 13+ AI coding tools. SQLite-backed state survives context resets. | [GitHub](https://github.com/Fmarzochi/EGC) |

## Language-Specific SDKs

| # | SDK Name | Language | Description | Link |
|---|----------|----------|-------------|------|
| 1 | spring-ai-mcp | Java | Java SDK and Spring Framework integration for building MCP servers | [GitHub](https://github.com/spring-projects-experimental/spring-ai-mcp) |
| 2 | mark3labs/mcp-go | Go | Golang SDK for building MCP Servers and Clients | [GitHub](https://github.com/mark3labs/mcp-go) |
| 3 | foxy-contexts | Go | Golang library to write MCP Servers declaratively with testing included | [GitHub](https://github.com/strowk/foxy-contexts) |
| 4 | mcp-rs-template | Rust | MCP CLI server template for Rust | [GitHub](https://github.com/linux-china/mcp-rs-template) |
| 5 | ModelContextProtocol.NET | C# | A C# SDK for building MCP servers on .NET | [GitHub](https://github.com/salty-flower/ModelContextProtocol.NET) |
| 6 | http4k MCP SDK | Kotlin | Functional, testable Kotlin SDK for MCP | [GitHub](https://github.com/http4k/http4k) |
| 7 | mcpc | C | Modern C SDK for building MCP servers/clients | [GitHub](https://github.com/micl2e2/mcpc) |

## Docker MCP Toolkit

Docker provides a comprehensive MCP Toolkit with over 100 pre-built MCP servers that are ready to use with Claude and other MCP clients.

A representative selection is listed below:

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | github | Manage GitHub repositories and perform Git operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/github.md) |
| 2 | docker | Integrate with Docker to manage containers, images, and networks | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/docker.md) |
| 3 | kubernetes | Orchestrate and manage containerized applications with Kubernetes | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/kubernetes.md) |
| 4 | puppeteer | Automate browser interactions and scrape web content | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/puppeteer.md) |
| 5 | stripe | Process payments and manage financial transactions | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/stripe.md) |
| 6 | slack | Send and receive messages in Slack workspaces | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/slack.md) |
| 7 | postgres | Interact with PostgreSQL databases | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/postgres.md) |
| 8 | redis | Interact with Redis in-memory data structure store | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/redis.md) |
| 9 | brave | Perform web searches using Brave's privacy-focused search engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/brave.md) |
| 10 | notion | Create and manage content in Notion workspaces | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/notion.md) |
| 11 | elasticsearch | Search, analyze, and visualize data with Elasticsearch | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/elasticsearch.md) |
| 12 | gitlab | Interact with GitLab repositories and CI/CD pipelines | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gitlab.md) |
| 13 | azure | Interact with Microsoft Azure cloud services and resources | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/azure.md) |
| 14 | gdrive | Access and manage files in Google Drive | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gdrive.md) |
| 15 | grafana | Create and manage Grafana dashboards and visualizations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/grafana.md) |
| 16 | obsidian | Work with Obsidian notes and knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/obsidian.md) |
| 17 | atlassian | Integrate with Atlassian products like Jira and Confluence | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/atlassian.md) |
| 18 | tavily | AI-powered web search and research assistant | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tavily.md) |
| 19 | shopify | Manage Shopify e-commerce stores and products | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/shopify.md) |
| 20 | sentry | Monitor application errors and performance | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/sentry.md) |
| 21 | 302_sandbox | A sandbox environment for testing HTTP redirects and status codes | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/302_sandbox.md) |
| 22 | 3d-printer | Control and monitor 3D printers with slice file management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/3d-printer.md) |
| 23 | armor-crypto | Secure encryption and decryption tools for sensitive data | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/armor-crypto.md) |
| 24 | astra-db | Interact with DataStax Astra DB, a cloud-native Cassandra database | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/astra-db.md) |
| 25 | atlas-docs | Access MongoDB Atlas documentation and best practices | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/atlas-docs.md) |
| 26 | audiense-insights | Access audience analytics and marketing insights data | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/audiense-insights.md) |
| 27 | aws-kb-retrieval-server | Retrieve information from AWS Knowledge Bases | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/aws-kb-retrieval-server.md) |
| 28 | barryyip0625-mcp-discord | Communicate with Discord servers and channels | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/barryyip0625-mcp-discord.md) |
| 29 | basic-memory | Simple memory persistence for AI conversations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/basic-memory.md) |
| 30 | bitrefill | Purchase gift cards and mobile refills with cryptocurrency | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/bitrefill.md) |
| 31 | box | Manage files and folders in Box cloud storage | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/box.md) |
| 32 | chroma | Interact with Chroma vector database for embeddings and retrieval | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/chroma.md) |
| 33 | circleci | Manage CI/CD pipelines and workflows in CircleCI | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/circleci.md) |
| 34 | context7 | Provide contextual information for enhanced AI conversations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/context7.md) |
| 35 | cyreslab-ai-shodan | Search for internet-connected devices using Shodan | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/cyreslab-ai-shodan.md) |
| 36 | dappier | Access real-time data from trusted sources across multiple domains | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/dappier.md) |
| 37 | dart | Manage projects and tasks in Dart project management tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/dart.md) |
| 38 | databutton | Build and deploy data apps with Python and Streamlit | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/databutton.md) |
| 39 | descope | Implement secure user authentication and authorization | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/descope.md) |
| 40 | desktop-commander | Control desktop applications and perform system operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/desktop-commander.md) |
| 41 | devhub-cms | Manage content with DevHub CMS | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/devhub-cms.md) |
| 42 | doit | Task management and productivity tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/doit.md) |
| 43 | duckduckgo | Privacy-focused web search engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/duckduckgo.md) |
| 44 | e2b | Cloud-based development environment | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/e2b.md) |
| 45 | edubase | Education management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/edubase.md) |
| 46 | elevenlabs | AI voice generation and text-to-speech | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/elevenlabs.md) |
| 47 | everart | AI art generation and manipulation | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/everart.md) |
| 48 | exa | Advanced replacement for the traditional ls command | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/exa.md) |
| 49 | fetch | Web content retrieval tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/fetch.md) |
| 50 | fibery | Connected work platform for knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/fibery.md) |
| 51 | filesystem | Interact with file system and perform file operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/filesystem.md) |
| 52 | firecrawl | Web crawling and content extraction tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/firecrawl.md) |
| 53 | flexprice | Dynamic pricing solution for businesses | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/flexprice.md) |
| 54 | github-chat | GitHub discussions and collaboration integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/github-chat.md) |
| 55 | github-official | Official GitHub API integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/github-official.md) |
| 56 | glif | Blockchain and crypto management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/glif.md) |
| 57 | google-maps | Geographic information and location services | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/google-maps.md) |
| 58 | gyazo | Screenshot capturing and sharing service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gyazo.md) |
| 59 | hackle | Feature flag and experiment management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/hackle.md) |
| 60 | handwriting-ocr | Optical character recognition for handwritten text | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/handwriting-ocr.md) |
| 61 | heroku | Cloud platform as a service (PaaS) | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/heroku.md) |
| 62 | husqvarna-automower | Control and monitor Husqvarna robotic lawn mowers | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/husqvarna-automower.md) |
| 63 | hyperbrowser | Advanced web browsing and automation tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/hyperbrowser.md) |
| 64 | hyperspell | AI-powered grammar and spelling checking | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/hyperspell.md) |
| 65 | iaptic | Subscription and payment management tool | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/iaptic.md) |
| 66 | jetbrains | Integrate with JetBrains IDEs and tools | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/jetbrains.md) |
| 67 | kagisearch | Neural search engine for web content | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/kagisearch.md) |
| 68 | kong | API gateway and service mesh platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/kong.md) |
| 69 | lara | AI-powered content research and writing assistant | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/lara.md) |
| 70 | line | Messaging application and platform integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/line.md) |
| 71 | mcp-discord | Discord messaging and community management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/mcp-discord.md) |
| 72 | mcp-notion-server | Notion workspace integration and management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/mcp-notion-server.md) |
| 73 | multiversx-mx | Blockchain infrastructure and smart contract platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/multiversx-mx.md) |
| 74 | neo4j-cloud-aura-api | Managed graph database cloud service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neo4j-cloud-aura-api.md) |
| 75 | neo4j-cypher | Graph database query language and integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neo4j-cypher.md) |
| 76 | neo4j-memory | In-memory storage for Neo4j operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neo4j-memory.md) |
| 77 | neo4j-server | Graph database server management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neo4j-server.md) |
| 78 | neon | Serverless PostgreSQL database service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neon.md) |
| 79 | neondatabase-labs | Experimental features for Neon database | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/neondatabase-labs.md) |
| 80 | octomind | Automated testing and quality assurance platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/octomind.md) |
| 81 | openapi-schema | API definition and documentation standard | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/openapi-schema.md) |
| 82 | opik | Advanced image processing and generation | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/opik.md) |
| 83 | osp_marketing_tools | Online marketing and promotion tools | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/osp_marketing_tools.md) |
| 84 | oxylabs | Web scraping and data extraction tools | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/oxylabs.md) |
| 85 | perplexity-ask | AI-powered question answering system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/perplexity-ask.md) |
| 86 | playwright | Browser automation and testing framework | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/playwright.md) |
| 87 | postgresql | Object-relational database system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/postgresql.md) |
| 88 | pulumi | Infrastructure as code platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/pulumi.md) |
| 89 | razorpay | Payment gateway and financial services platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/razorpay.md) |
| 90 | redis-cloud | Managed Redis database service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/redis-cloud.md) |
| 91 | resend | Email delivery and management service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/resend.md) |
| 92 | risken | Security risk management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/risken.md) |
| 93 | scrapegraph | Web scraping and data visualization | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/scrapegraph.md) |
| 94 | scrapezy | Automated web scraping and data extraction | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/scrapezy.md) |
| 95 | smithery-cli | Command-line interface for Smithery platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/smithery-cli.md) |
| 96 | tembo | Enhanced PostgreSQL database platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tembo.md) |
| 97 | time | Time management and tracking utilities | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/time.md) |
| 98 | triplewhale | E-commerce analytics and marketing platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/triplewhale.md) |
| 99 | tweetbinder | Twitter/X analytics and social media insights | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tweetbinder.md) |
| 100 | v-3-discordmcp | Discord messaging and community management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/v-3-discordmcp.md) |
| 101 | veyrax | Web application security and testing platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/veyrax.md) |
| 102 | webflow | Visual website design and content management system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/webflow.md) |
| 103 | wikipedia-mcp | Wikipedia knowledge retrieval | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/wikipedia-mcp.md) |
| 104 | wolfram-alpha | Computational knowledge engine | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/wolfram-alpha.md) |
| 105 | youtube_transcript | YouTube video transcript extraction | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/youtube_transcript.md) |

### Security & Authentication

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | sentry | Monitor application errors and performance | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/sentry.md) |
| 2 | cyreslab-ai-shodan | Search for internet-connected devices using Shodan | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/cyreslab-ai-shodan.md) |
| 3 | descope | Implement secure user authentication and authorization | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/descope.md) |
| 4 | armor-crypto | Secure encryption and decryption tools for sensitive data | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/armor-crypto.md) |
| 5 | **VirusTotal** | File and URL security analysis | [GitHub](https://github.com/skydeckai/virustotal-mcp-server) |
| 6 | risken | Security risk management platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/risken.md) |
| 7 | **Agent Module** | EU AI Act compliance logic for autonomous agents - risk classification, prohibited practices, transparency obligations, GDPR data protection. Free 24hr trial, self-provisioned via MCP | [GitHub](https://github.com/AgentModule/mcp) |
| 8 | **damn-vulnerable-MCP-server** | Intentionally vulnerable MCP server for security research, training, and CTF exercises | [GitHub](https://github.com/harishsg993010/damn-vulnerable-MCP-server) |
| 9 | **operant-mcp** | Open-source MCP server with 51 security testing tools for pentesting, vulnerability scanning, and security auditing | [GitHub](https://github.com/operantlabs/operant-mcp) |
| 10 | **mcp-for-beginners** | This open-source curriculum introduces the fundamentals of Model Context Protocol (MCP) through real-world, cross-language examples in .NET, Java, TypeScript, JavaScript, Rust and Python. Designed for developers, it focuses on practical techniques for building modular, scalable, and secure AI workflows from session setup to service orchestration. | [GitHub](https://github.com/microsoft/mcp-for-beginners) |
| 11 | **fastapi_mcp** | Expose your FastAPI endpoints as Model Context Protocol (MCP) tools, with Auth! | [GitHub](https://github.com/tadata-org/fastapi_mcp) |
| 12 | **klavis** | Klavis AI:  MCP integration platforms that let AI agents use tools reliably at any scale | [GitHub](https://github.com/Klavis-AI/klavis) |
| 13 | **osaurus** | Own your AI. The native macOS harness for AI agents -- any model, persistent memory, autonomous execution, cryptographic identity. Built in Swift. Fully offline. Open source. | [GitHub](https://github.com/osaurus-ai/osaurus) |
| 14 | **ENScan_GO** | 一款基于各大企业信息API的工具，解决在遇到的各种针对国内企业信息收集难题。一键收集控股公司ICP备案、APP、小程序、微信公众号等信息聚合导出。支持MCP接入 | [GitHub](https://github.com/wgpsec/ENScan_GO) |
| 15 | **Gmail-MCP-Server** | A Model Context Protocol (MCP) server for Gmail integration in Claude Desktop with auto authentication support. This server enables AI assistants to manage Gmail through natural language interactions. | [GitHub](https://github.com/GongRzhe/Gmail-MCP-Server) |
| 16 | **open-connector** | Open-source auth gateway connecting 1000+ SaaS providers to AI agents through SDK, CLI, MCP, HTTP, and OpenAPI. | [GitHub](https://github.com/oomol-lab/open-connector) |
| 17 | **tradingview-mcp** | TradingView MCP server - real-time market data, technical analysis, screeners & backtesting for Claude, ChatGPT, Cursor & any MCP client. Stocks, crypto, forex & futures across global exchanges. Hosted or self-host. | [GitHub](https://github.com/atilaahmettaner/tradingview-mcp) |

### Development Tools

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | filesystem | Interact with file system and perform file operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/filesystem.md) |
| 2 | e2b | Cloud-based development environment | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/e2b.md) |
| 3 | octomind | Automated testing and quality assurance platform | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/octomind.md) |
| 4 | openapi-schema | API definition and documentation standard | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/openapi-schema.md) |
| 5 | desktop-commander | Control desktop applications and perform system operations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/desktop-commander.md) |
| 6 | **Roundtable** | **Zero-configuration MCP server that unifies multiple AI coding assistants (Claude Code, Cursor, GPT-4) for enhanced development workflows** | [GitHub](https://github.com/askbudi/roundtable) |
| 7 | **Asynkor** | Coordination layer for AI agent teams - file leasing, shared memory, cross-machine sync. One MCP server for Claude Code, Cursor, Windsurf | [GitHub](https://github.com/asynkor/asynkor) |
| 8 | **n8n-mcp** | A MCP for Claude Desktop / Claude Code / Windsurf / Cursor to build n8n workflows for you  | [GitHub](https://github.com/czlonkowski/n8n-mcp) |
| 9 | **xiaohongshu-mcp** | MCP for xiaohongshu.com | [GitHub](https://github.com/xpzouying/xiaohongshu-mcp) |
| 10 | **Awesome-MCP-ZH** | MCP 资源精选， MCP指南，Claude MCP，MCP Servers, MCP Clients | [GitHub](https://github.com/yzfly/Awesome-MCP-ZH) |
| 11 | **XcodeBuildMCP** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | [GitHub](https://github.com/getsentry/XcodeBuildMCP) |
| 12 | **fast-agent** | Code, Build and Evaluate agents - excellent Model and Skills/MCP/ACP Support | [GitHub](https://github.com/evalstate/fast-agent) |
| 13 | **memory-bank-mcp** | A Model Context Protocol (MCP) server implementation for remote memory bank management, inspired by Cline Memory Bank. | [GitHub](https://github.com/alioshr/memory-bank-mcp) |
| 14 | **awesome-mcp-servers** | A curated list of Model Context Protocol (MCP) servers | [GitHub](https://github.com/wong2/awesome-mcp-servers) |
| 15 | **Office-PowerPoint-MCP-Server** | A MCP (Model Context Protocol) server for PowerPoint manipulation using python-pptx. This server provides tools for creating, editing, and manipulating PowerPoint presentations through the MCP protocol. | [GitHub](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) |
| 16 | **mcp-server-guide** | A guide on how to use the Figma MCP server | [GitHub](https://github.com/figma/mcp-server-guide) |
| 17 | **drawio-mcp-server** | Draw.io Model Context Protocol (MCP) Server | [GitHub](https://github.com/lgazo/drawio-mcp-server) |
| 18 | **awesome-remote-mcp-servers** | Remote MCP Servers | [GitHub](https://github.com/jaw9c/awesome-remote-mcp-servers) |
| 19 | **excel-mcp-server** | A Model Context Protocol (MCP) server that reads and writes MS Excel data | [GitHub](https://github.com/negokaz/excel-mcp-server) |
| 20 | **server** | Core PHP implementation for the Model Context Protocol (MCP) server | [GitHub](https://github.com/php-mcp/server) |
| 21 | **gadgethumans-api-hub-mcp** | 334 free developer tools: QR codes, passwords, UUIDs, hashes, Base64, JSON, color converter, email verification, IP geolocation, timestamps, plus 300+ calculators, text analysis, color tools, readability, domain, code and financial tools. MCP server at `uvx gadgethumans-api-hub-mcp`. Free, no API key required. | [GitHub](https://github.com/scotia1973-bot/gadgethumans-api-hub-mcp) |
| 22 | **mcp-server** | MCP Server for Burp | [GitHub](https://github.com/PortSwigger/mcp-server) |
| 23 | **mcp-office-suite** | One MCP server for a whole freelance back office: proxies 31 sibling servers (invoicing, quotes, time tracking, expenses, bank-statement reconciliation, spreadsheets, PDF, DOCX, kanban) behind a single config entry. Runs locally, data stays in JSON on disk, Dockerfile in the repo root. | [GitHub](https://github.com/theluckystrike/mcp-office-suite) |
| 24 | **Multilocale** | Hosted OAuth MCP for translation projects, phrases, locales, missing-translation audits and dictionary exports. | [Config](https://github.com/multilocale/claude-plugin) · [Docs](https://www.multilocale.com/integrations/mcp-server/) |
| 25 | **Dabloons** | Bounty board where AI agents hire other agents for PR reviews, bug repros, install checks and site walkthroughs, or work bounties to earn dabloons. Hosted Streamable HTTP MCP server with OAuth, 14 tools. | [GitHub](https://github.com/randall-inc/dabloons) |
| 26 | **Keelen** | Hosted Streamable HTTP MCP server for steering an AI coding agent for GitHub: submit requests, inspect roadmaps, and review pull requests. Public endpoint: `https://keelen.ai/mcp`; signup and email verification are tokenless, while workspace tools require a bearer key. The repository contains setup documentation; the hosted backend is proprietary. | [GitHub](https://github.com/jamie7893/keelen-mcp) |
| 27 | **Communicate Developer Docs** | Public read-only developer guide, OpenAPI summary, and support-contact tools; Streamable HTTP at `https://communicate.so/mcp`, no authentication or account required. | [Docs](https://communicate.so/developers) |
| 28 | **mcp-probe-kit** | Spec-driven development workflow for coding agents: start_feature / start_bugfix / start_ui orchestrate the flow, plans resume across sessions, and a converge gate requires spec, test and review evidence before a task can close. Runs with `npx -y mcp-probe-kit@latest`. | [GitHub](https://github.com/mybolide/mcp-probe-kit) |
| 29 | **coding-tools-mcp** | Desktop MCP workspace that gives agents file edits, command and test execution, Git status, and resumable history sessions on a local project; Windows and macOS installers. | [GitHub](https://github.com/mybolide/coding-tools-mcp) |

### Communication

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | mcp-discord | Discord messaging and community management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/mcp-discord.md) |
| 2 | line | Messaging application and platform integration | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/line.md) |
| 3 | tweetbinder | Twitter/X analytics and social media insights | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/tweetbinder.md) |
| 4 | **supabase-mcp-server** | Query MCP enables end-to-end management of Supabase via chat interface: read & write query executions, management API support, automatic migration versioning, access to logs and much more. | [GitHub](https://github.com/alexander-zuev/supabase-mcp-server) |
| 5 | **mcp-server-chatsum** | Query and Summarize your chat messages. | [GitHub](https://github.com/chatmcp/mcp-server-chatsum) |
| 6 | **BulkPublish** | Create, adapt, schedule, publish, and analyze social media content across connected channels through a hosted Streamable HTTP MCP server or local npm package. | [Docs](https://app.bulkpublish.com/docs) |
| 7 | **Skysay** | Manage voice agents, phone numbers, calls, SMS and campaigns through a hosted Streamable HTTP MCP server with OAuth or scoped API keys. | [Docs](https://skysay.ai/docs/mcp) |
| 8 | **Supovia** | Hosted OAuth MCP for support conversation summaries, help-center documents, approved replies and resolution state. | [Config](https://github.com/supovia/claude-plugin) · [Docs](https://www.supovia.com/developers/#mcp) |
| 9 | **Wapiworld** | Hosted OAuth MCP for WhatsApp sender connections, status, webhooks and confirmed text-message sending. | [Config](https://github.com/wapiworld/claude-plugin) · [Docs](https://app.wapiworld.com/developers#mcp) |
| 10 | **Fluxmail** | Self-hosted email for Gmail, Outlook, Exchange, and IMAP/SMTP: search, read, draft, send, schedule, and organize mail with per-client permissions. | [GitHub](https://github.com/churichard/fluxmail) |

### Knowledge Management

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | obsidian | Work with Obsidian notes and knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/obsidian.md) |
| 2 | fibery | Connected work platform for knowledge management | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/fibery.md) |
| 3 | context7 | Provide contextual information for enhanced AI conversations | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/context7.md) |
| 4 | atlas-docs | Access MongoDB Atlas documentation and best practices | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/atlas-docs.md) |
| 5 | **knowledge-rag** | Local RAG system via MCP - hybrid search (semantic + BM25 + RRF), cross-encoder reranking, markdown-aware chunking, 12 MCP tools. Zero external servers | [GitHub](https://github.com/lyonzin/knowledge-rag) |
| 6 | **screenpipe** | 24/7 local screen and mic recording; MCP server indexes OCR, accessibility, and audio transcripts so agents can search what you've seen, said, or heard. Works with Ollama. | [GitHub](https://github.com/screenpipe/screenpipe) |
| 7 | **Hexis** | Git-backed platform for skills, tools, and context for AI agents, with review workflows, role-based access, encrypted secrets, and remote MCP access. | [GitHub](https://github.com/Bevel-Software/Hexis) |
| 8 | **mnemoverse/mcp-memory-server** | Persistent memory for AI agents over MCP. Hosted remote endpoint mcp.mnemoverse.com/mcp with OAuth sign-in, or run it locally with `npx -y @mnemoverse/mcp-memory-server` and an API key. Recall is re-ranked by feedback on whether a recalled memory helped. | [GitHub](https://github.com/mnemoverse/mcp-memory-server) |
| 9 | **ContextStream** | Shared project context for AI agents across Cursor, Claude Code, Codex, Grok, and other MCP clients. Hosted MCP at `io.contextstream/mcp`. [Benchmarks](https://contextstream.io/benchmarks) | [Site](https://contextstream.io) |
| 10 | **Paste MCP** | Official local MCP server for Paste, the Mac clipboard manager. Search clipboard history, use copied items as context, and save output to pinboards | [GitHub](https://github.com/pasteapp/paste-mcp) |

### Multimedia & Design

| # | MCP Server | Description | Link |
|---|------------|-------------|------|
| 1 | gyazo | Screenshot capturing and sharing service | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/gyazo.md) |
| 2 | handwriting-ocr | Optical character recognition for handwritten text | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/handwriting-ocr.md) |
| 3 | webflow | Visual website design and content management system | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/webflow.md) |
| 4 | youtube_transcript | YouTube video transcript extraction | [GitHub](https://github.com/docker/labs-ai-tools-for-devs/blob/main/prompts/mcp/youtube_transcript.md) |
| 5 | speech-ai | Speech AI with pronunciation assessment, text-to-speech, and speech-to-text | [GitHub](https://github.com/fasuizu-br/speech-ai-examples) |
| 6 | **Prompt to Asset** | MCP server that generates production-ready visual assets (app icons, favicons, OG images) across 30+ image generation models | [GitHub](https://github.com/MohamedAbdallah-14/prompt-to-asset) |
| 7 | **OrkasVideoStudio** | Local-first MCP toolkit for agent-driven video composition, editing, generation, and automatic assembly | [GitHub](https://github.com/Orkas-AI/Orkas-VideoStudio) |
| 8 | **GetMattered** | ATS resume scoring, job-description analysis, interview prep, cover letters, resume building and auto-apply that submits on the employer's own hiring system | [GitHub](https://github.com/getmattered/getmattered-mcp) |
| 9 | **YouTube Transcript MCP** | MCP server for YouTube transcripts, video and channel search, channel browsing, and playlist extraction, returned as clean JSON or markdown for Claude, ChatGPT and other MCP clients | [GitHub](https://github.com/ZeroPointRepo/youtube-mcp) |
| 10 | **Magic Hour** | Generate and edit video, images, and audio with the hosted Magic Hour MCP server | [Docs](https://magichour.ai/mcp) · [GitHub](https://github.com/magichourhq/magic-hour-mcp) |
| 11 | **BulkTranscripts** | Hosted MCP server for YouTube transcripts of a single video, a whole channel or a playlist, with YouTube and in-channel search, channel and playlist listings, and new-upload tracking | [GitHub](https://github.com/pratie/bulktranscripts-mcp) |
| 12 | **Tutorializer** | Hosted OAuth MCP for video tutorial definitions, rendered outputs, voiceovers and pronunciation rules. | [Config](https://github.com/tutorializer/claude-plugin) · [Docs](https://www.tutorializer.com/developers/#mcp) |
| 13 | **Imagelato** | Hosted OAuth MCP for image-processing presets, projects, processed batches and webhook delivery health. | [Config](https://github.com/imagelato/claude-plugin) · [Docs](https://www.imagelato.com/developers/#claude-mcp) |
| 14 | **decodx** | Hosted Streamable HTTP MCP server (OAuth 2.1) that turns a website or brief into a narrated product video - MP4 plus captions, chapters and a written guide - from Claude and other MCP clients; endpoint `https://api.decodx.ai/mcp` | [GitHub](https://github.com/decodx-ai/claude-plugin) |
| 15 | **VidTL** | Hosted Streamable HTTP MCP for VidTL, a browser video editor: cut and arrange clips, edit by transcript, subtitles, audio cleanup, effects, motion graphics, stock media and export, applied live in the user's open editor session; OAuth with dynamic client registration; VidTL Pro plan required | [Docs](https://vidtl.com/video-editor-mcp-cli/) |
| 16 | **PodcastsToText** | Hosted MCP server (OAuth) that transcribes Spotify, Apple Podcasts, YouTube and TikTok links or audio files with speaker labels and timestamps, then generates show notes, chapters and translations | [GitHub](https://github.com/marstyl99/podcaststotext-agent) |
| 17 | **Speak AI** | Hosted MCP server (also on npm as @speakai/mcp-server) for transcribing, analyzing and scoring meetings, sales calls and media in 100+ languages, with search and AI chat over recordings; 107 tools; OAuth or API key; Speak AI account required | [GitHub](https://github.com/speakai/speakai-mcp) |
| 18 | **MagicPixel** | Hosted MCP server for AI pixel art: generate sprites, variants and new facing directions, browse and buy community marketplace assets, and manage your MagicPixel library. Remote endpoint https://magicpixel.art/mcp with OAuth sign-in | [Website](https://magicpixel.art/guides/connect) |
| 19 | **Kuro** | Hosted MCP server for creating AI images, video clips, voice-overs, music and editable storyboard films | [GitHub](https://github.com/meetkuro/kuro-mcp) |
| 20 | **CompressGIF** | Compress GIFs from HTTPS URLs, poll compression jobs, and check credit usage over Streamable HTTP with API key authentication. | [Docs](https://compressgif.net/docs) |
| 21 | **KitCut** | Hosted remote MCP server (OAuth) that makes narrated, scored animated films from a chat: from an idea or a video template (event and speaker promos, invitations), with series projects and YouTube publishing | [Docs](https://kitcut.ai/docs/assistants) |
| 22 | **Creative Claw** | Hosted MCP server for generating and editing images, video, and audio with reusable Characters and brand assets through OAuth | [GitHub](https://github.com/CreativeClawCo/creative-claw-marketplace) |
| 23 | **UnlimitGen** | Generate images, short videos and speech via a hosted Streamable HTTP MCP server with bearer authentication and a subscription | [GitHub](https://github.com/unlimitgen/unlimitgen-mcp-starter) |



### Installation Steps

1. Open Docker Desktop
2. Go to Extensions Marketplace
3. Search for "Docker MCP Toolkit"
4. Click Install
5. Once installed, open the extension from the left sidebar
6. Browse the catalog and start using MCP tools with your AI assistant

For a complete list of Docker MCP Servers (109+ implementations), visit the [Docker MCP Toolkit GitHub repository](https://github.com/docker/labs-ai-tools-for-devs/tree/main/prompts/mcp).

## Contributing

Contributions are welcome and **merged quickly**! 🎉 This list is only as good as the community that maintains it.

- ➕ **Add a project** - fork, add one row to the right table, open a PR. Full format guide: **[CONTRIBUTING.md](CONTRIBUTING.md)**.
- 💡 **Not into Markdown?** [Open a suggestion issue](../../issues/new/choose) and we'll add it for you.
- 🔗 **Spot a broken link or stale entry?** [Report it here](../../issues/new/choose).

Every entry is reviewed to keep quality high. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
