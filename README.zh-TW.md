<div align="center">

# 🤖 Awesome AI Agent 與基礎設施

**寫程式的 agent、harness、skill，以及底下的電腦操作、瀏覽器、記憶、沙盒與評測**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-116-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🎬 [影片與動畫](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI 動態與設計 Skill](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [音樂生成](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [聲音／TTS／語音控制](https://github.com/romanticamaj/awesome-voice-toolkit) · 🎛️ [音訊開發與 DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## 目錄

- [我想要…](#want)
- [依任務分類](#by-task)
  - [Agent 本體](#task-agent)
  - [Agent 基礎設施](#task-infra)
  - [其他清單](#task-meta)
- [依製作階段](#by-stage)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **Agent 本體** — [寫程式的 agent](#task-agent-coding) (10) · [個人／常駐助理](#task-agent-personal) (9) · [Harness 與 agent 框架](#task-agent-framework) (12) · [多 agent 協作與控制台](#task-agent-orchestration) (19) · [迴圈與工作流程](#task-agent-workflow) (6) · [Skill 包與規則檔](#task-agent-skills) (20) · [深度研究 agent](#task-agent-research) (4)
- **Agent 基礎設施** — [操作電腦／桌面／手機](#task-infra-computer-use) (7) · [操作瀏覽器](#task-infra-browser) (4) · [記憶](#task-infra-memory) (9) · [程式碼與脈絡搜尋](#task-infra-context) (4) · [沙盒與隔離](#task-infra-sandbox) (3) · [評測、可觀測性與訓練](#task-infra-eval) (5) · [通訊協定（AG-UI、ACP）](#task-infra-protocol) (2)
- **其他清單** — [其他精選清單](#task-meta-collection) (2)

<a id="by-task"></a>
## 依任務分類

<a id="task-agent"></a>
### Agent 本體

<a id="task-agent-coding"></a>
#### 寫程式的 agent

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [opencode](https://github.com/anomalyco/opencode) | CLI | 230.0k | 🟢 | ⌨️ | 開源的寫程式 agent |
| [Codex CLI](https://github.com/openai/codex) | CLI | 136.8k | 🟢 | ⌨️ | 在終端機執行的輕量寫程式 agent（OpenAI） |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 應用程式 | 94.6k | 🟢 | — | OpenHands：AI 驅動的軟體開發平台 |
| [openinterpreter](https://github.com/openinterpreter/openinterpreter) | CLI | 69.0k | 🟢 | ⌨️ | 給開放模型（如 Kimi、GLM）用的寫程式 agent |
| [open-code-review](https://github.com/alibaba/open-code-review) | CLI | 59.6k | 🟢 | ⌨️ | 阿里內部實戰兩年的 AI code review CLI 開源版：讀 git diff 並由具工具呼叫能力的 agent 產出逐行審查意見 |
| [Continue](https://github.com/continuedev/continue) | 應用程式 | 36.6k | 🟢 | — | 開源的寫程式 agent |
| [prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) | CLI | 23.0k | ⚪ | ⌨️ | 會自我改進的寫程式 agent，適合長時間自主任務 |
| [jcode](https://github.com/1jehuang/jcode) | CLI | 22.7k | 🟢 | ⌨️ | 用 Rust 寫的高效能 coding agent harness，主打極低記憶體同時跑幾十個並行 agent 並內建 Swarm 協調 |
| [dyad](https://github.com/dyad-sh/dyad) | 應用程式 | 22.5k | ⚪ | — | 本機、開源的 AI app 產生器，v0／Lovable／Bolt 的替代品 |
| [opencomputer](https://github.com/diggerhq/opencomputer) | 應用程式 | 1.9k | 🟢 | — | 開源、更快的 Devin 替代品 |

<a id="task-agent-personal"></a>
#### 個人／常駐助理

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [openclaw](https://github.com/openclaw/openclaw) | 應用程式 | 395.4k | 🟢 | — | 真的會動手做事的 AI 助理，跨作業系統與平台 |
| [hermes-agent](https://github.com/NousResearch/hermes-agent) | 應用程式 | 267.0k | 🟢 | — | 會跟著你成長的 agent（Nous Research） |
| [odysseus](https://github.com/odysseus-dev/odysseus) | 應用程式 | 96.1k | 🟡 | — | 自架的 AI 工作空間 |
| [airi](https://github.com/moeru-ai/airi) | 應用程式 | 51.9k | 🟢 | — | 自架、屬於你的 AI 虛擬伴侶（可語音、玩遊戲） |
| [nanobot](https://github.com/HKUDS/nanobot) | 應用程式 | 50.4k | 🟢 | 🔌 | 輕量、開源的個人 agent |
| [openwork](https://github.com/different-ai/openwork) | 應用程式 | 24.6k | ⚪ | — | 開源的 Claude Cowork 替代品（基於 opencode） |
| [nullclaw](https://github.com/nullclaw/nullclaw) | 應用程式 | 8.2k | 🟢 | — | 用 Zig 寫的極小、極快、全自主 AI 助理基礎設施 |
| [OpenExecutive](https://github.com/ForeactLabs/OpenExecutive) | 應用程式 | 5.8k | 🟢 | — | AI 虛擬高階主管團隊：一個主管人格背後有 8 個專業 agent |
| [agentes-chat](https://github.com/agentes-chat/agentes-chat) | 應用程式 | 2.1k | 🟡 | 🔌 | 開源、自架的 Slack 替代品，團隊和 AI agent 在頻道與私訊裡一起工作 |

<a id="task-agent-framework"></a>
#### Harness 與 agent 框架

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ECC](https://github.com/affaan-m/ECC) | skill | 313.0k | 🟢 | 🤖🔌 | Agent harness 效能最佳化系統：skill、記憶、安全與研究優先的開發流程 |
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 應用程式 | 288.8k | 🟢 | — | DeepSeek Harness：一切皆外掛的 agent harness |
| [pi](https://github.com/earendil-works/pi) | 框架 | 124.7k | 🟢 | 📚 | AI agent 工具包：統一 LLM API、agent 迴圈、TUI 與寫程式 agent CLI |
| [ruflo](https://github.com/ruvnet/ruflo) | 框架 | 82.7k | 🟢 | 🔌📚 | Agent harness：部署多 agent 群組、協調自主工作流程 |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 框架 | 71.5k | 🟢 | 📚 | 多 agent 框架：用自然語言驅動的「AI 軟體公司」 |
| [openfang](https://github.com/RightNow-AI/openfang) | 應用程式 | 18.3k | 🟢 | 🔌 | 開源的 agent 作業系統 |
| [OpenHarness](https://github.com/HKUDS/OpenHarness) | 框架 | 16.3k | 🟢 | 📚 | 開源 agent harness，內建個人 agent Ohmo |
| [omnigent](https://github.com/omnigent-ai/omnigent) | 框架 | 11.6k | 🟢 | 📚 | 開源 agent 框架與 meta-harness：統一調度 Claude Code、Codex、Cursor、Pi 與自訂 agent |
| [ouroboros](https://github.com/Q00/ouroboros) | 框架 | 6.4k | 🟢 | 🔌📚 | 會自己變聰明的 agent OS：訪談把關、分階段評測、有預算的演化 |
| [docker-agent](https://github.com/docker/docker-agent) | 框架 | 4.7k | 🟢 | 📚 | Docker 官方的 agent 建構與執行環境 |
| [AgentVerse-OS](https://github.com/agentverse-os/AgentVerse-OS) | 應用程式 | 1.1k | 🟢 | — | 給開發者和 AI agent 的個人雲端 OS，一行指令裝在 Ubuntu 伺服器 |
| [single-agent-loop-kit](https://github.com/anthropics/single-agent-loop-kit) | 範本 | 613 | 🟢 | — | Anthropic 的範本：把「路由＋多個子 agent」改成單一 agent 迴圈、按需載入 skill 與工具 |

<a id="task-agent-orchestration"></a>
#### 多 agent 協作與控制台

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [cc-switch](https://github.com/farion1231/cc-switch) | 應用程式 | 158.0k | 🟢 | 🔌 | 跨平台桌面助手，統一管理 Claude Code、Codex、OpenCode、DeepSeek Harness 等的設定與切換 |
| [orca](https://github.com/stablyai/orca) | 應用程式 | 145.1k | 🟢 | — | 用你自己的訂閱（Claude Code、Codex 等）跑一整隊 bot，桌面與手機都能用 |
| [paperclip](https://github.com/paperclipai/paperclip) | 應用程式 | 118.2k | 🟢 | 🔌 | 在工作中管理多個 agent 的開源 app |
| [t3code](https://github.com/pingdotgg/t3code) | 應用程式 | 83.9k | 🟢 | — | 從任何電腦或手機控制 Claude Code、Codex 等 |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 外掛 | 71.2k | ⚪ | — | OmO：OpenCode 的多 agent 協作外掛 |
| [multica](https://github.com/multica-ai/multica) | 應用程式 | 58.4k | ⚪ | — | 人和寫程式 agent 一起當隊友的共用任務板（原始碼公開、可自架） |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 外掛 | 41.1k | 🟢 | — | 以團隊為核心的 Claude Code 多 agent 協作 |
| [AionUi](https://github.com/iOfficeAI/AionUi) | 應用程式 | 34.6k | 🟢 | — | 開源 24/7 協作 app，支援 OpenClaw、Hermes、Claude Code、Codex、OpenCode 等 20 多種 CLI agent |
| [Paseo](https://github.com/getpaseo/paseo) | 應用程式 | 28.3k | 🟢 | ⌨️ | 從桌面、手機、網頁與 CLI 統一調度多個 coding agents（Claude Code、Codex、OpenCode 等）的控制介面 |
| [happy](https://github.com/slopus/happy) | 應用程式 | 24.9k | 🟢 | — | 在一個 app 裡調度 Claude、Codex 與 Grok，沿用你已付費的訂閱 |
| [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | 應用程式 | 15.3k | 🟢 | — | 規劃、執行並監督一整隊 agent，從任務到合併 PR；桌面與手機版 |
| [Worktrunk](https://github.com/max-sixty/worktrunk) | CLI | 13.1k | 🟢 | ⌨️ | 專為並行 AI coding agent 設計的 git worktree 管理 CLI，支援 hooks 與 copy-on-write 建置快取 |
| [firstmate](https://github.com/kunchenguid/firstmate) | 應用程式 | 9.2k | 🟢 | — | 只跟一個 agent 對話，它帶一整組人完成工作 |
| [openrig](https://github.com/mvschwarz/openrig) | 應用程式 | 9.0k | 🟢 | — | 用 Claude Code、Codex 與 Pi 組自己的 agent 網路：有角色、共享脈絡與各自負責的工作 |
| [claude-squad](https://github.com/smtg-ai/claude-squad) | CLI | 8.9k | 🟡 | ⌨️ | 同時管理多個終端機 AI agent（Claude Code、Codex、OpenCode、Amp） |
| [codeg](https://github.com/spacering-net/codeg) | 應用程式 | 4.8k | 🟢 | — | 多 agent 協作寫程式工作區，彙整 Claude Code、Codex、OpenCode、Pi 等的 session |
| [openclaw-control-center](https://github.com/TianyiDataScience/openclaw-control-center) | 應用程式 | 4.0k | 🟢 | — | 把 OpenClaw 從黑盒子變成看得見、可控制的本機控制台 |
| [tmux-claude-hatch](https://github.com/craftzdog/tmux-claude-hatch) | 外掛 | 412 | 🟢 | — | tmux 外掛：每個專案目錄開一個 Claude Code 彈出視窗，用 fzf 挑 session |
| [claude-sessions](https://github.com/romanticamaj/claude-sessions) 🏠 | CLI | 0 | 🟢 | ⌨️ | 在 Windows 上列出、搜尋並恢復 Claude Code session（Gary 製作） |

<a id="task-agent-workflow"></a>
#### 迴圈與工作流程

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [gsd-core](https://github.com/open-gsd/gsd-core) | 框架 | 11.9k | 🟢 | 📚 | GSD 核心：讓 agent 規劃、執行、出貨的工作流程框架 |
| [loopx](https://github.com/loopx-project/loopx) | 框架 | 6.8k | 🟢 | 📚 | 常駐 agent 的控制平面：把長期目標拆成可驗證的成果，跨 Codex、Claude Code 等 |
| [loopy](https://github.com/Forward-Future/loopy) | skill | 3.3k | 🟢 | 🤖 | 實用 AI agent 迴圈庫，附可安裝 skill 用來找、改、設計重複性工作流程 |
| [claude-code-transcripts](https://github.com/simonw/claude-code-transcripts) | CLI | 1.7k | 🟢 | ⌨️ | 把 Claude Code session 發布成逐字稿的工具 |
| [looper](https://github.com/ksimback/looper) | 應用程式 | 721 | 🟢 | — | 在執行前用視覺化方式設計有審核關卡的 Claude Code agent 迴圈 |
| [flywheel](https://github.com/romanticamaj/flywheel) 🏠 | 外掛 | 20 | ⚪ | — | 長時間寫程式 agent 的零成本 session 交接（Claude Code 外掛，Gary 製作） |

<a id="task-agent-skills"></a>
#### Skill 包與規則檔

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [superpowers](https://github.com/obra/superpowers) | skill | 329.9k | 🟢 | 🤖 | 一套 agent skill 框架與軟體開發方法論 |
| [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 風格包 | 237.2k | ⚪ | — | 一份改善 Claude Code 行為的 CLAUDE.md，整理自 Andrej Karpathy 對 LLM 寫程式的觀察 |
| [ponytail](https://github.com/DietrichGebert/ponytail) | skill | 201.5k | 🟢 | 🤖 | 讓 AI agent 像最懶的資深工程師一樣思考：最好的程式碼是不用寫的 |
| [gstack](https://github.com/garrytan/gstack) | skill | 143.0k | 🟢 | 🤖 | Garry Tan 的 Claude Code 設定：23 個扮演 CEO、設計師、工程經理等角色的工具 |
| [caveman](https://github.com/JuliusBrussee/caveman) | skill | 123.7k | 🟢 | 🤖 | 讓寫程式 agent 回答更短、工具輸出更小、省 token 的 skill 與本機代理 |
| [agent-skills](https://github.com/addyosmani/agent-skills) | skill | 121.4k | 🟢 | 🤖 | 給寫程式 agent 的正式工程 skill 集 |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | skill | 88.6k | 🟢 | 🤖 | Cloudflare 開源的多階段資安稽核 skill：每個程式單元配唯讀 reviewer，再由獨立 checker 交叉驗證 |
| [Craft Anything](https://github.com/storytold/craft-anything) | skill | 53.6k | 🟢 | 🤖⌨️ | 幫助 coding agent 理解既有軟體運作原理並重構打造自家版本的工具組 |
| [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 清單 | 41.2k | ⚪ | — | 提升 Cursor 體驗的自訂規則檔精選 |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | CLI | 30.0k | 🟢 | ⌨️ | NVIDIA 開源的 AI agent skill 安全掃描器，用來偵測漏洞、惡意模式與供應鏈風險 |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | skill | 28.6k | 🟢 | 🤖 | Manus 風格的 Markdown 規劃 skill：強制 agent 把計畫、發現與進度寫進檔案，每輪自動重新注入上下文 |
| [pm-skills](https://github.com/phuryn/pm-skills) | skill | 28.4k | 🟢 | 🤖 | 產品經理 skill 市集：100 多個 skill、指令與外掛，從探索到上市 |
| [agents.md](https://github.com/agentsmd/agents.md) | 風格包 | 25.8k | 🟢 | — | AGENTS.md：指導寫程式 agent 的簡單開放格式 |
| [Google Agent Skills](https://github.com/google/skills) | skill | 25.3k | 🟢 | 🤖 | Google 產品與技術的官方 agent skill |
| [Jane Street agent_skills](https://github.com/janestreet/agent_skills) | skill | 20.2k | 🟢 | 🤖 | Jane Street 官方公開的 agent skills 合集 |
| [Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | skill | 18.4k | 🟢 | 🤖 | 脈絡工程、多 agent 架構相關的 agent skill 合集 |
| [Minimalist Entrepreneur skills](https://github.com/slavingia/skills) | skill | 11.3k | ⚪ | 🤖 | 依據《The Minimalist Entrepreneur》整理的創業 skill |
| [skillshare](https://github.com/runkids/skillshare) | CLI | 3.8k | 🟢 | ⌨️ | 一行指令把 skills、agents、MCP 與 plugins 同步到所有 AI CLI 工具的管理 CLI |
| [agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) | 清單 | 2.2k | 🟢 | — | 2700 多個 agent skill 精選：AI、寫程式、行銷、設計、財務等 |
| [AutoSkill](https://github.com/ECNU-ICALK/AutoSkill) | 框架 | 622 | ⚪ | 📚 | AutoSkill：從經驗中自我演化 skill 的終身學習（研究） |

<a id="task-agent-research"></a>
#### 深度研究 agent

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | skill | 85.4k | 🟢 | 🤖 | /last30days 研究 skill：彙整過去 30 天 Reddit、X、YouTube、HN 與 GitHub 上的社群討論與趨勢 |
| [DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | 框架 | 20.2k | 🟢 | 📚 | 通義 Deep Research：開源的深度研究 agent |
| [AutoResearchClaw](https://github.com/aiming-lab/AutoResearchClaw) | 應用程式 | 15.0k | 🟢 | — | 從點子到論文的全自主研究 agent |
| [omni-research](https://github.com/romanticamaj/omni-research) 🏠 | skill | 8 | 🟢 | 🤖 | Claude Code 的自主研究 skill：給主題就搜尋網路、查證來源並產出報告（Gary 製作） |

<a id="task-infra"></a>
### Agent 基礎設施

<a id="task-infra-computer-use"></a>
#### 操作電腦／桌面／手機

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 框架 | 68.2k | 🟢 | 📚 | 把任何軟體變成 agent 可用的 CLI |
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | CLI | 27.4k | 🟢 | 🔌⌨️ | 給 AI agent 的電腦操作 CLI（Vercel Labs） |
| [omniget](https://github.com/tonhowtf/omniget) | MCP | 14.8k | 🟡 | 🔌 | 本機 MCP 伺服器，讓 Claude Code、Codex、Cursor、Gemini CLI 使用你的電腦與已登入帳號 |
| [Cloudflare Computer](https://github.com/cloudflare/computer) | 函式庫 | 10.0k | 🟢 | 📚 | 給你的 agent 一台電腦（Cloudflare） |
| [phone-harness](https://github.com/phone-harness/phone-harness) | 函式庫 | 6.4k | 🟢 | 📚 | 讓 agent 操作你的手機 |
| [sim-use](https://github.com/lycorp-jp/sim-use) | CLI | 1.6k | 🟢 | ⌨️ | 讓 AI agent 看得到、操作得了 iOS 模擬器與 Android 模擬器／實機 |
| [macos-harness](https://github.com/browser-use/macos-harness) | 函式庫 | 1.0k | 🟢 | 📚 | 最精簡的 harness，讓 LLM 完全操控一台 Mac |

<a id="task-infra-browser"></a>
#### 操作瀏覽器

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [agent-browser](https://github.com/vercel-labs/agent-browser) | CLI | 56.5k | 🟢 | ⌨️ | Vercel Labs 專為 AI agent 打造的瀏覽器自動化 CLI |
| [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | 函式庫 | 24.8k | 🟢 | 📚 | 最快、最便宜的網頁 agent（browser-use） |
| [dev-browser](https://github.com/SawyerHood/dev-browser) | skill | 6.8k | 🟢 | 🤖 | 讓 agent 能操作瀏覽器的 Claude skill |
| [browser-agent](https://github.com/magnitudedev/browser-agent) | 框架 | 4.2k | 🟢 | 📚 | 開源、以視覺為主的瀏覽器 agent |

<a id="task-infra-memory"></a>
#### 記憶

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [claude-mem](https://github.com/thedotmack/claude-mem) | 外掛 | 120.7k | 🟢 | — | 跨 session 保存脈絡：記錄 agent 做過的事、壓縮後在下次載入 |
| [Hindsight](https://github.com/hindsightai/hindsight) | 框架 | 74.5k | 🟢 | 🔌📚 | 會持續從互動中學習的 agent 記憶層，支援 MCP 與 API 整合 |
| [mem0](https://github.com/mem0ai/mem0) | 函式庫 | 69.6k | 🟢 | 📚 | AI agent 的記憶層：可直接接上的記憶基礎設施 |
| [OpenViking](https://github.com/volcengine/OpenViking) | 框架 | 43.0k | 🟡 | 📚 | 給 AI agent 的自我演化脈絡資料庫，整合記憶、知識 RAG 與 skill |
| [agentmemory](https://github.com/rohitg00/agentmemory) | 函式庫 | 30.7k | 🟢 | 📚 | 給寫程式 agent 的持久記憶，以實際基準測試為依據 |
| [Memori](https://github.com/MemoriLabs/Memori) | 函式庫 | 17.7k | ⚪ | 📚 | Agent 原生的記憶基礎設施，與 LLM 無關，把執行與對話整理成結構化記憶 |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | CLI | 16.6k | 🟢 | ⌨️ | 寫程式 CLI agent 的長期記憶，方便在不同 agent 之間交接 |
| [honcho](https://github.com/plastic-labs/honcho) | 函式庫 | 8.3k | 🟡 | 📚 | 打造有狀態 agent 的記憶函式庫 |
| [MIRIX](https://github.com/Mirix-AI/MIRIX) | 框架 | 3.5k | 🟢 | 📚 | 多 agent 個人助理：追蹤螢幕活動並回答你的問題 |

<a id="task-infra-context"></a>
#### 程式碼與脈絡搜尋

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [codegraph](https://github.com/colbymchenry/codegraph) | MCP | 79.2k | 🟢 | 🔌 | 預先索引的程式碼知識圖，隨程式碼自動同步，供 Claude Code、Codex 等使用 |
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 函式庫 | 9.4k | 🟢 | 📚 | Microsoft 開源的 coding agent 成本控制工具：讓 Claude Code／Codex 記住 repo 經驗，降低重複探索的 token 消耗 |
| [mgrep](https://github.com/mixedbread-ai/mgrep) | CLI | 4.4k | 🟢 | ⌨️ | 在命令列語意搜尋一切：程式碼、圖片、PDF 等 |
| [octocode](https://github.com/Muvon/octocode) | MCP | 530 | 🟢 | 🔌 | 給 AI agent 的結構化程式碼理解：語意搜尋、知識圖與內建 MCP 伺服器（Rust） |

<a id="task-infra-sandbox"></a>
#### 沙盒與隔離

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [NemoClaw](https://github.com/NVIDIA/NemoClaw) | 框架 | 23.1k | 🟢 | 📚 | 在 NVIDIA OpenShell 裡更安全地執行 Hermes、LangChain Deep Agents、OpenClaw 等 agent |
| [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 框架 | 18.5k | 🟢 | 🔌⌨️📚 | 可自架、快速且可擴充的 AI agent 隔離執行沙盒（支援 Kubernetes 與 MCP） |
| [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | 函式庫 | 7.3k | 🟢 | 📚 | 在作業系統層限制任意程序檔案與網路存取的輕量沙盒（Anthropic） |

<a id="task-infra-eval"></a>
#### 評測、可觀測性與訓練

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [langfuse](https://github.com/langfuse/langfuse) | 應用程式 | 38.0k | ⚪ | — | 開源 AI 工程平台：AI Gateway、agent 可觀測性、評測與提示／skill 管理 |
| [promptfoo](https://github.com/promptfoo/promptfoo) | CLI | 27.8k | 🟢 | ⌨️ | 測試提示、agent 與 RAG；AI 紅隊與弱點掃描，比較不同模型表現 |
| [agent-lightning](https://github.com/microsoft/agent-lightning) | 框架 | 19.0k | 🟢 | 📚 | 訓練 AI agent 的框架（Microsoft） |
| [CommerceAgentBench](https://github.com/Accio-org/CommerceAgentBench) | 框架 | 1.3k | 🟢 | 📚 | 電商情境的長任務 agent 評測基準，在高擬真、可重現的環境中測試 |
| [awesome-evals](https://github.com/benchflow-ai/awesome-evals) | 清單 | 1.1k | ⚪ | — | 打造與評測 AI agent 的資源精選：論文、文章、演講與工具 |

<a id="task-infra-protocol"></a>
#### 通訊協定（AG-UI、ACP）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ag-ui](https://github.com/ag-ui-protocol/ag-ui) | 函式庫 | 22.2k | 🟢 | 📚 | AG-UI：agent 與使用者互動的協定，把 agent 接進前端應用 |
| [acpx](https://github.com/openclaw/acpx) | CLI | 3.5k | 🟢 | ⌨️ | Agent Client Protocol（ACP）session 的無介面 CLI 用戶端 |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 清單 | 146.2k | 🟢 | — | 100 多個開源的 AI agent、agent skill 與 RAG 應用 |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) | 清單 | 31.1k | ⚪ | — | 自主 AI agent 清單 |

<a id="by-stage"></a>
## 依製作階段

| 階段 | 工具 |
|---|---|

<a id="watch"></a>
## 觀察中與已淘汰

_目前還沒有。_

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-agent-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "agent.coding") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `agents`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
