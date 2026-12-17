<div align="center">

# 🤖 Awesome AI Agents & Agent Infra

**Coding agents, harnesses, skills and the infra under them: computer use, browsers, memory, sandboxes, evals.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-116-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [Agents](#task-agent)
  - [Agent infrastructure](#task-infra)
  - [Meta](#task-meta)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Agents** — [Coding agents](#task-agent-coding) (10) · [Personal / always-on assistants](#task-agent-personal) (9) · [Harnesses & agent frameworks](#task-agent-framework) (12) · [Multi-agent orchestration & control apps](#task-agent-orchestration) (19) · [Loops & workflows](#task-agent-workflow) (6) · [Skill packs & rules files](#task-agent-skills) (20) · [Deep-research agents](#task-agent-research) (4)
- **Agent infrastructure** — [Computer](#task-infra-computer-use) (7) · [Browser use](#task-infra-browser) (4) · [Memory](#task-infra-memory) (9) · [Code & context search](#task-infra-context) (4) · [Sandboxes & isolation](#task-infra-sandbox) (3) · [Evals](#task-infra-eval) (5) · [Protocols (AG-UI](#task-infra-protocol) (2)
- **Meta** — [Other curated lists](#task-meta-collection) (2)

<a id="by-task"></a>
## Tools by task

<a id="task-agent"></a>
### Agents

<a id="task-agent-coding"></a>
#### Coding agents

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [opencode](https://github.com/anomalyco/opencode) | CLI | 230.0k | 🟢 | ⌨️ | The open source coding agent. |
| [Codex CLI](https://github.com/openai/codex) | CLI | 136.8k | 🟢 | ⌨️ | Lightweight coding agent that runs in your terminal |
| [OpenHands](https://github.com/OpenHands/OpenHands) | app | 94.6k | 🟢 | — | 🙌 OpenHands: AI-Driven Development |
| [openinterpreter](https://github.com/openinterpreter/openinterpreter) | CLI | 69.0k | 🟢 | ⌨️ | A coding agent for open models like Kimi K3.1 and GLM 5.3 |
| [open-code-review](https://github.com/alibaba/open-code-review) | CLI | 59.6k | 🟢 | ⌨️ | Alibaba’s open-source AI code review CLI: reads git diffs and uses tool-using agents to produce line-by-line reviews. |
| [Continue](https://github.com/continuedev/continue) | app | 36.6k | 🟢 | — | open-source coding agent |
| [prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) | CLI | 23.0k | ⚪ | ⌨️ | A self-improving RLM agent for coding workflows and long-running autonomous tasks. |
| [jcode](https://github.com/1jehuang/jcode) | CLI | 22.7k | 🟢 | ⌨️ | High-performance Rust coding-agent harness designed to run dozens of headless agent sessions concurrently with minimal RAM and built-in Swarm coordination. |
| [dyad](https://github.com/dyad-sh/dyad) | app | 22.5k | ⚪ | — | Local, open-source AI app builder — a v0 / Lovable / Replit / Bolt alternative. |
| [opencomputer](https://github.com/diggerhq/opencomputer) | app | 1.9k | 🟢 | — | An open-source, faster Devin alternative |

<a id="task-agent-personal"></a>
#### Personal / always-on assistants

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [openclaw](https://github.com/openclaw/openclaw) | app | 395.4k | 🟢 | — | The AI that really does things. Any OS. Any Platform. The lobster way. 🦞  |
| [hermes-agent](https://github.com/NousResearch/hermes-agent) | app | 267.0k | 🟢 | — | The agent that grows with you |
| [odysseus](https://github.com/odysseus-dev/odysseus) | app | 96.1k | 🟡 | — | Self-hosted AI workspace.  |
| [airi](https://github.com/moeru-ai/airi) | app | 51.9k | 🟢 | — | 💖🧸 Self hosted, you-owned Grok Companion, a container of souls of waifu, cyber livings to bring them into our worlds, wishing to achieve Neuro-sama's altitude. Capable of realtime voice chat, Minecraf |
| [nanobot](https://github.com/HKUDS/nanobot) | app | 50.4k | 🟢 | 🔌 | Your lightweight open-source personal agent. |
| [openwork](https://github.com/different-ai/openwork) | app | 24.6k | ⚪ | — | The open-source alternative to Claude Cowork (powered by opencode) |
| [nullclaw](https://github.com/nullclaw/nullclaw) | app | 8.2k | 🟢 | — | Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig |
| [OpenExecutive](https://github.com/ForeactLabs/OpenExecutive) | app | 5.8k | 🟢 | — | AI-powered virtual executive team — a single coherent executive persona backed by 8 specialist agents (FastAPI + Next.js). |
| [agentes-chat](https://github.com/agentes-chat/agentes-chat) | app | 2.1k | 🟡 | 🔌 | Open-source, self-hosted Slack alternative where your team and AI agents work together in channels and DMs. Agents run on Claude, ChatGPT/Codex, Gemini or Grok, with MCP tools, their own computer and  |

<a id="task-agent-framework"></a>
#### Harnesses & agent frameworks

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ECC](https://github.com/affaan-m/ECC) | skill | 313.0k | 🟢 | 🤖🔌 | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. |
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | app | 288.8k | 🟢 | — | DeepSeek Harness: Everything is a Plugin. |
| [pi](https://github.com/earendil-works/pi) | framework | 124.7k | 🟢 | 📚 | AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI |
| [ruflo](https://github.com/ruvnet/ruflo) | framework | 82.7k | 🟢 | 🔌📚 | 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federa |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | framework | 71.5k | 🟢 | 📚 | 🌟 The Multi-Agent Framework: First AI Software Company, Towards Natural Language Programming |
| [openfang](https://github.com/RightNow-AI/openfang) | app | 18.3k | 🟢 | 🔌 | Open-source Agent Operating System |
| [OpenHarness](https://github.com/HKUDS/OpenHarness) | framework | 16.3k | 🟢 | 📚 | "OpenHarness: Open Agent Harness with a Built-in Personal Agent--Ohmo!" |
| [omnigent](https://github.com/omnigent-ai/omnigent) | framework | 11.6k | 🟢 | 📚 | Omnigent is an open-source AI agent framework and meta-harness: orchestrate Claude Code, Codex, Cursor, Pi, and custom agents — swap harnesses without rewriting, enforce policies and sandboxing, and c |
| [ouroboros](https://github.com/Q00/ouroboros) | framework | 6.4k | 🟢 | 🔌📚 | Agent OS: the agent gets smarter on its own. We just hold the line: Interview-gated, staged evaluation, budgeted evolution loop. MCP server, 14 runtimes: Claude Code, Codex CLI, Gemini CLI, OpenCode,  |
| [docker-agent](https://github.com/docker/docker-agent) | framework | 4.7k | 🟢 | 📚 | AI Agent Builder and Runtime by Docker Engineering |
| [AgentVerse-OS](https://github.com/agentverse-os/AgentVerse-OS) | app | 1.1k | 🟢 | — | Personal cloud OS for a developer and their AI agents on a single server. One-command install on Ubuntu, then everything in the browser: a windowed desktop, isolated workspaces with VS Code, Claude Co |
| [single-agent-loop-kit](https://github.com/anthropics/single-agent-loop-kit) | template | 613 | 🟢 | — | Anthropic starter kit for folding a router + subagents system into one agent loop that loads skills and tools on demand. |

<a id="task-agent-orchestration"></a>
#### Multi-agent orchestration & control apps

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [cc-switch](https://github.com/farion1231/cc-switch) | app | 158.0k | 🟢 | 🔌 | A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io |
| [orca](https://github.com/stablyai/orca) | app | 145.1k | 🟢 | — | Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime. |
| [paperclip](https://github.com/paperclipai/paperclip) | app | 118.2k | 🟢 | 🔌 | The open-source app everyone uses to manage agents at work |
| [t3code](https://github.com/pingdotgg/t3code) | app | 83.9k | 🟢 | — | The best way to control Claude Code, Codex and more from any computer or phone |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | plugin | 71.2k | ⚪ | — | OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering. |
| [multica](https://github.com/multica-ai/multica) | app | 58.4k | ⚪ | — | Shared task board where people and AI coding agents work as teammates. Source-available, self-hostable. |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | plugin | 41.1k | 🟢 | — | Teams-first Multi-agent orchestration for Claude Code |
| [AionUi](https://github.com/iOfficeAI/AionUi) | app | 34.6k | 🟢 | — | Open-source 24/7 Cowork app for OpenClaw, Hermes, Claude Code, Codex, OpenCode and 20+ more CLI Agent | Customize your assistants | Team them up｜Star if you like it! |
| [Paseo](https://github.com/getpaseo/paseo) | app | 28.3k | 🟢 | ⌨️ | Unified interface for orchestrating multiple coding agents (Claude Code, Codex, Copilot, OpenCode) from desktop, mobile, web, and CLI. |
| [happy](https://github.com/slopus/happy) | app | 24.9k | 🟢 | — | Orchestrate Claude, Codex and Grok in one app. Open-source (MIT), reuses the subscriptions you already pay for. |
| [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | app | 15.3k | 🟢 | — | Plan, run and supervise fleets of agents from task to merged PR. Desktop (macOS, Windows, Linux) + iPhone & Android apps.  Supports Claude Code, Codex & 35+ coding agents. |
| [Worktrunk](https://github.com/max-sixty/worktrunk) | CLI | 13.1k | 🟢 | ⌨️ | Git worktree management CLI built for parallel AI coding agent workflows, with hooks and copy-on-write build caching. |
| [firstmate](https://github.com/kunchenguid/firstmate) | app | 9.2k | 🟢 | — | Talk to one agent. Ship with a crew. |
| [openrig](https://github.com/mvschwarz/openrig) | app | 9.0k | 🟢 | — | Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work. |
| [claude-squad](https://github.com/smtg-ai/claude-squad) | CLI | 8.9k | 🟡 | ⌨️ | Manage multiple AI terminal agents like Claude Code, Codex, OpenCode, and Amp. |
| [codeg](https://github.com/spacering-net/codeg) | app | 4.8k | 🟢 | — | Collaborative multi-agent AI coding workspace: aggregate sessions from Claude Code, Codex, OpenCode, Pi, Grok Build, etc. Desktop app, self-hosted server, or Docker. |
| [openclaw-control-center](https://github.com/TianyiDataScience/openclaw-control-center) | app | 4.0k | 🟢 | — | Turn OpenClaw from a black box into a local control center you can see, trust, and control. |
| [tmux-claude-hatch](https://github.com/craftzdog/tmux-claude-hatch) | plugin | 412 | 🟢 | — | tmux plugin that runs Claude Code sessions in popups per project directory, with an fzf picker showing each session's status and a bell that highlights the window that needs you. |
| [claude-sessions](https://github.com/romanticamaj/claude-sessions) 🏠 | CLI | 0 | 🟢 | ⌨️ | List, search, and resume Claude Code sessions on Windows |

<a id="task-agent-workflow"></a>
#### Loops & workflows

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [gsd-core](https://github.com/open-gsd/gsd-core) | framework | 11.9k | 🟢 | 📚 | Git. Ship. Done - Core |
| [loopx](https://github.com/loopx-project/loopx) | framework | 6.8k | 🟢 | 📚 | The control plane for 24/7 always-on agents. Turn long-horizon goals into verifiable results across Codex, Claude Code, and custom runtimes—from local SQLite to team scale. |
| [loopy](https://github.com/Forward-Future/loopy) | skill | 3.3k | 🟢 | 🤖 | A library of practical AI-agent loops and an installable skill for finding, adapting, and designing repeatable agent workflows. |
| [claude-code-transcripts](https://github.com/simonw/claude-code-transcripts) | CLI | 1.7k | 🟢 | ⌨️ | Tools for publishing transcripts for Claude Code sessions |
| [looper](https://github.com/ksimback/looper) | app | 721 | 🟢 | — | Design visual, review-gated agent loops for Claude Code before you run them. |
| [flywheel](https://github.com/romanticamaj/flywheel) 🏠 | plugin | 20 | ⚪ | — | Zero-cost session handoffs for long-running AI coding agents. Claude Code plugin. |

<a id="task-agent-skills"></a>
#### Skill packs & rules files

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [superpowers](https://github.com/obra/superpowers) | skill | 329.9k | 🟢 | 🤖 | An agentic skills framework & software development methodology that works. |
| [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | style pack | 237.2k | ⚪ | — | A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls. |
| [ponytail](https://github.com/DietrichGebert/ponytail) | skill | 201.5k | 🟢 | 🤖 | Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. |
| [gstack](https://github.com/garrytan/gstack) | skill | 143.0k | 🟢 | 🤖 | Use Garry Tan's exact Claude Code setup: 23 opinionated tools that serve as CEO, Designer, Eng Manager, Release Manager, Doc Engineer, and QA |
| [caveman](https://github.com/JuliusBrussee/caveman) | skill | 123.7k | 🟢 | 🤖 | why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable. |
| [agent-skills](https://github.com/addyosmani/agent-skills) | skill | 121.4k | 🟢 | 🤖 | Production-grade engineering skills for AI coding agents. |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | skill | 88.6k | 🟢 | 🤖 | Cloudflare coding-agent skill for multi-phase security audits with independent read-only reviewers and cross-checked findings. |
| [Craft Anything](https://github.com/storytold/craft-anything) | skill | 53.6k | 🟢 | 🤖⌨️ | Agent toolkit and workflow for understanding how any software works and crafting your own clean implementation. |
| [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | list | 41.2k | ⚪ | — | 📄  Configuration files that enhance Cursor AI editor experience with custom rules and behaviors |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | CLI | 30.0k | 🟢 | ⌨️ | Security scanner by NVIDIA for AI agent skills that detects vulnerabilities, prompt injections, and malicious patterns. |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | skill | 28.6k | 🟢 | 🤖 | Manus-style Markdown planning skill for AI coding agents: persists plans, findings, and progress in files and re-injects state across turns. |
| [pm-skills](https://github.com/phuryn/pm-skills) | skill | 28.4k | 🟢 | 🤖 | PM Skills Marketplace: 100+ agentic skills, commands, and plugins — from discovery to strategy, execution, launch, and growth. |
| [agents.md](https://github.com/agentsmd/agents.md) | style pack | 25.8k | 🟢 | — | AGENTS.md — a simple, open format for guiding coding agents |
| [Google Agent Skills](https://github.com/google/skills) | skill | 25.3k | 🟢 | 🤖 | Agent Skills for Google products and technologies |
| [Jane Street agent_skills](https://github.com/janestreet/agent_skills) | skill | 20.2k | 🟢 | 🤖 | Official repository of agent skills published by Jane Street. |
| [Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | skill | 18.4k | 🟢 | 🤖 | A comprehensive collection of Agent Skills for context engineering, multi-agent architectures, and production agent systems. Use when building, optimizing, or debugging agent systems that require effe |
| [Minimalist Entrepreneur skills](https://github.com/slavingia/skills) | skill | 11.3k | ⚪ | 🤖 | Based on The Minimalist Entrepreneur by Sahil Lavingia |
| [skillshare](https://github.com/runkids/skillshare) | CLI | 3.8k | 🟢 | ⌨️ | CLI to sync skills, agents, MCP configs, and plugins across all AI CLI tools (Claude Code, Codex, etc.) with one command. |
| [agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) | list | 2.2k | 🟢 | — | 🧠 Curated collection of 2700+ best agent skills — AI, coding, marketing, design, finance and more. Harness-agnostic: works with Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes and any Agent S |
| [AutoSkill](https://github.com/ECNU-ICALK/AutoSkill) | framework | 622 | ⚪ | 📚 | AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution |

<a id="task-agent-research"></a>
#### Deep-research agents

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | skill | 85.4k | 🟢 | 🤖 | Agentic social research skill (/last30days) that gathers and synthesizes the last 30 days of discussions across Reddit, X, YouTube, HN, and GitHub. |
| [DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | framework | 20.2k | 🟢 | 📚 | Tongyi Deep Research, the Leading Open-source Deep Research Agent |
| [AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw) | app | 15.0k | 🟢 | — | Fully autonomous & self-evolving research from idea to paper. Chat an Idea. Get a Paper. 🦞 |
| [omni-research](https://github.com/romanticamaj/omni-research) 🏠 | skill | 8 | 🟢 | 🤖 | Autonomous research agent skill for Claude Code. Give it a topic, it searches the web, verifies sources, and produces structured research reports in background. |

<a id="task-infra"></a>
### Agent infrastructure

<a id="task-infra-computer-use"></a>
#### Computer

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | framework | 68.2k | 🟢 | 📚 | "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/ |
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | CLI | 27.4k | 🟢 | 🔌⌨️ | Computer use CLI for AI agents |
| [omniget](https://github.com/tonhowtf/omniget) | MCP | 14.8k | 🟡 | 🔌 | Local MCP server that lets Claude Code, Codex, Cursor and Gemini CLI use your own computer and your own logged-in accounts: chats, feeds, browser, files and downloads. Also a downloader for video, mus |
| [Cloudflare Computer](https://github.com/cloudflare/computer) | library | 10.0k | 🟢 | 📚 | Give your agent a computer 👾 |
| [phone-harness](https://github.com/phone-harness/phone-harness) | library | 6.4k | 🟢 | 📚 | let your agent control your phone |
| [sim-use](https://github.com/lycorp-jp/sim-use) | CLI | 1.6k | 🟢 | ⌨️ | Give your AI agent eyes and hands on iOS Simulator and Android emulator/devices. |
| [macos-harness](https://github.com/browser-use/macos-harness) | library | 1.0k | 🟢 | 📚 | The simplest, thinnest harness that gives an LLM complete freedom to control a Mac. |

<a id="task-infra-browser"></a>
#### Browser use

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [agent-browser](https://github.com/vercel-labs/agent-browser) | CLI | 56.5k | 🟢 | ⌨️ | Browser automation CLI built by Vercel Labs specifically for AI agents. |
| [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | library | 24.8k | 🟢 | 📚 | Fastest and cheapest web agent |
| [dev-browser](https://github.com/SawyerHood/dev-browser) | skill | 6.8k | 🟢 | 🤖 | A Claude Skill to give your agent the ability to use a web browser |
| [browser-agent](https://github.com/magnitudedev/browser-agent) | framework | 4.2k | 🟢 | 📚 | Open-source, vision-first browser agent |

<a id="task-infra-memory"></a>
#### Memory

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [claude-mem](https://github.com/thedotmack/claude-mem) | plugin | 120.7k | 🟢 | — | Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Cla |
| [Hindsight](https://github.com/hindsightai/hindsight) | framework | 74.5k | 🟢 | 🔌📚 | Self-improving agent memory layer that learns from interactions and integrates via MCP and API. |
| [mem0](https://github.com/mem0ai/mem0) | library | 69.6k | 🟢 | 📚 | The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production. |
| [OpenViking](https://github.com/volcengine/OpenViking) | framework | 43.0k | 🟡 | 📚 | Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills. |
| [agentmemory](https://github.com/rohitg00/agentmemory) | library | 30.7k | 🟢 | 📚 | #1 Persistent memory for AI coding agents based on real-world benchmarks |
| [Memori](https://github.com/MemoriLabs/Memori) | library | 17.7k | ⚪ | 📚 | Memori is agent-native memory infrastructure. A LLM-agnostic layer that turns agent execution and conversation into structured, persistent state for production systems. Built for enterprise, Memori wo |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | CLI | 16.6k | 🟢 | ⌨️ | Solution for long term memory for agent coding CLIs and to facilitate handoff between different agent vendors |
| [honcho](https://github.com/plastic-labs/honcho) | library | 8.3k | 🟡 | 📚 |  Memory library for building stateful agents |
| [MIRIX](https://github.com/Mirix-AI/MIRIX) | framework | 3.5k | 🟢 | 📚 | Mirix is a multi-agent personal assistant designed to track on-screen activities and answer user questions intelligently. By capturing real-time visual data and consolidating it into structured memori |

<a id="task-infra-context"></a>
#### Code & context search

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [codegraph](https://github.com/colbymchenry/codegraph) | MCP | 79.2k | 🟢 | 🔌 | Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% loca |
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | library | 9.4k | 🟢 | 📚 | Microsoft experience-driven black-box cost control for coding agents (Claude Code, Codex) that reuses repo experience to cut SWE-Bench token costs by 18–31%. |
| [mgrep](https://github.com/mixedbread-ai/mgrep) | CLI | 4.4k | 🟢 | ⌨️ | A calm, CLI-native way to semantically grep everything, like code, images, pdfs and more. |
| [octocode](https://github.com/Muvon/octocode) | MCP | 530 | 🟢 | 🔌 | Structural code intelligence for AI agents — semantic search, knowledge graphs, and a built-in MCP server in one Rust binary. Give Claude, Cursor, and any MCP client a deep understanding of your codeb |

<a id="task-infra-sandbox"></a>
#### Sandboxes & isolation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [NemoClaw](https://github.com/NVIDIA/NemoClaw) | framework | 23.1k | 🟢 | 📚 | Run agents like Hermes, LangChain Deep Agents, and OpenClaw more securely inside NVIDIA OpenShell with managed inference |
| [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | framework | 18.5k | 🟢 | 🔌⌨️📚 | Self-hosted, fast, and extensible sandbox runtime for isolating AI agent execution (Kubernetes & MCP support). |
| [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | library | 7.3k | 🟢 | 📚 | A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container. |

<a id="task-infra-eval"></a>
#### Evals

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [langfuse](https://github.com/langfuse/langfuse) | app | 38.0k | ⚪ | — | 🪢 Open source AI engineering platform: AI Gateway, agent observability, evals, and prompt/skill management, built on OpenTelemetry. One open platform for every AI call and every agent. Self-host or us |
| [promptfoo](https://github.com/promptfoo/promptfoo) | CLI | 27.8k | 🟢 | ⌨️ | Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT, Claude, Gemini, DeepSeek, and more. Simple declarative configs with command line  |
| [agent-lightning](https://github.com/microsoft/agent-lightning) | framework | 19.0k | 🟢 | 📚 | The absolute trainer to light up AI agents. |
| [CommerceAgentBench](https://github.com/Accio-org/CommerceAgentBench) | framework | 1.3k | 🟢 | 📚 | CommerceAgentBench: Benchmarking Long-Horizon Agents in High-Fidelity, Stateful, and Reproducible Replicas of Real Online Services |
| [awesome-evals](https://github.com/benchflow-ai/awesome-evals) | list | 1.1k | ⚪ | — | A curated, non-BS library of the best resources for building and evaluating AI agents — papers, blogs, talks, tools, benchmarks. Maintained by BenchFlow. |

<a id="task-infra-protocol"></a>
#### Protocols (AG-UI

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ag-ui](https://github.com/ag-ui-protocol/ag-ui) | library | 22.2k | 🟢 | 📚 | AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications. |
| [acpx](https://github.com/openclaw/acpx) | CLI | 3.5k | 🟢 | ⌨️ | Headless CLI client for stateful Agent Client Protocol (ACP) sessions |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | list | 146.2k | 🟢 | — | 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source. |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | list | 31.1k | ⚪ | — | A list of AI autonomous agents |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|

<a id="watch"></a>
## Watch & deprecated

_Nothing here yet._

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-agent-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "agent.coding") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `agents`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
