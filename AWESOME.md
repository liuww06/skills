# 开源精选:Agent Skills 与 Agent 上下文规范

> 面向 Claude Code / Codex / ZCode 等编程 Agent,收录官方与社区高质量的开源技能(skill),以及 **Agent 上下文规范**资源——即写进 AGENTS.md / CLAUDE.md 等规则文件的工程规范、护栏与指令架构。
>
> 收录标准:官方出品或社区口碑明确、维护活跃、可直接取用,每条附中文点评。
> 最后核对:2026-12(2026-09-28 扩充,2026-11-02 增补 ui-skills、jakubkrehel/skills 与 elvarofficial/teardown,2026-11-08 增补 cloudflare/security-audit-skill,2026-12-08 增补 janestreet/agent_skills;2026-12-09 全量复核:逐条重查 star、许可证与维护状态,移除已弃用与长期停更条目,并增补高 star 技能;star 为各条核对当日 GitHub API 快照,以仓库实况为准)。

## 一、官方资源与开放标准

- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 官方技能仓库(约 206k star;README 声明全部技能均为 Apache 2.0,含 docx / pptx / xlsx / pdf 文档四件套——已不再是 source-available)。`skills/` 下 19 个技能:创意设计(canvas-design、theme-factory、algorithmic-art、web-artifacts-builder)、开发与文档(skill-creator、mcp-builder、webapp-testing、frontend-design、claude-api,及驱动 Claude 文档能力的 docx / pptx / xlsx / pdf),另有 internal-comms、brand-guidelines、doc-coauthoring、academy-guide、slack-gif-creator、discernment-nudge 等;附官方技能模板 `template/` 与规范文件 `spec/agent-skills-spec.md`。Claude Code 安装:`/plugin marketplace add anthropics/skills`。
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — Anthropic 官方维护的 Claude Code 插件目录(约 49.5k star,Apache 2.0),`/plugin` Discover 页背后的官方市场。定位已调整:仓库只托管 Anthropic 自家插件,第三方插件统一改在 [claude.ai/directory/manage](https://claude.ai/directory/manage) 提交并跨 Claude 产品分发,`marketplace.json` 的第三方部分将逐步收缩(2026-12-09 核对时仍列 316 个插件)。`/plugins` 下 40 余个自家插件:工程流程(code-review、pr-review-toolkit、feature-dev、code-modernization)、元开发(skill-creator、plugin-dev、mcp-server-dev、agent-sdk-dev)、安全(claude-security、security-guidance)、hookify,及 pyright / typescript / gopls / rust-analyzer 等 13 门语言的 LSP 插件;`/external_plugins` 保留迁移前的 github、gitlab、linear、firebase、terraform、playwright、context7、serena 等第三方合作插件([2.3](#23-后端与语言生态) 的 laravel-boost 亦经此分发)与 Discord、Telegram 等渠道插件。插件可捆绑 skills / commands / agents / MCP 服务器,只含 SKILL.md 而无清单的仓库也能以 skill-bundle 形式登记;官方 README 提醒安装前自行核验信任;`/plugin install {name}@claude-plugins-official` 安装。
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) — Anthropic 官方知识工作者插件库(约 37.8k star,Apache 2.0):面向 Claude Cowork / Claude Code 的非编程工作插件集,把 agent 能力延伸到办公与知识处理场景;官方列出的 11 个插件按职能划分(productivity、sales、customer-support、product-management、marketing、legal、finance、data、enterprise-search、bio-research、cowork-plugin-management),每个捆绑该岗位的技能、连接器、斜杠命令与子代理。
- [Agent Skills 开放标准](https://agentskills.io/) — SKILL.md 格式规范站(标准仓库 [agentskills/agentskills](https://github.com/agentskills/agentskills),约 28k star,Apache 2.0)。核心是渐进披露三阶段:发现(只读元数据)→ 激活(按需载入全文)→ 执行(可选跑捆绑脚本);已被 Claude Code、Codex、Cursor、Gemini CLI、Copilot、OpenCode、Kiro 等客户端采纳,官方 [Client Showcase](https://agentskills.io/clients) 页面实列 46 个。附[快速上手](https://agentskills.io/skill-creation/quickstart)与[完整规范](https://agentskills.io/specification)。
- [Agent Skills 官方文档](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — 概念、用法与[编写最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)。
- [Claude Code 技能文档](https://code.claude.com/docs/en/skills) — 技能在 Claude Code 中的启用与管理。

## 二、Skill 分类精选

### 2.0 综合合集与发现入口

英文:

- [affaan-m/ECC](https://github.com/affaan-m/ECC) — "Everything Claude Code"(约 320k star,MIT):agent harness 性能优化系统,内置 72 个 agents、328 个 skills 与 99 个 command 入口,另含 hooks、规则、记忆、持续学习与 AgentShield 安全扫描;构建于 Anthropic × Cerebral Valley 的 Claude Code Hackathon(2026-02),README 报告 1282 个测试、98% 覆盖率。
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — 约 59.7k star,Claude Code 生态最全的 awesome 大清单(skills / agents / 插件 / statusline / 工具);注意许可证为 CC BY-NC-ND 4.0(署名—非商业性使用—禁止演绎,改动后二次分发需联系作者)。
- [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) — 约 54.2k star(MIT):从 OpenClaw 官方注册表过滤分类的 5,300+ 技能(OpenClaw 同样采用 Agent Skills 标准)。
- [wshobson/agents](https://github.com/wshobson/agents) — 约 43.4k star(MIT):93 个插件(91 个本地 + 2 个外部),内含 199 个角色 subagent、185 个 skills 与 103 个 commands,兼容 Claude Code / Codex / Cursor / OpenCode / Antigravity CLI / Copilot 等多 harness,带安装 CLI 与插件评分工具。
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) — 约 37.9k star、1300+ 技能,按出品方组织:Microsoft(133 个 Azure/SDK 技能)、OpenAI、Google、Cloudflare、Vercel、Netlify、Stripe、Supabase、Sentry、Hugging Face、HashiCorp 等,另收 Trail of Bits 安全套件与 LambdaTest 测试套件;MIT。强调人工精选、非 AI 批量生成;兼容 Claude Code / Codex / Gemini CLI / Cursor 等。
- [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) — 约 10.5k star,按文档 / 开发 / 数据 / 科研 / 写作 / 安全等 13 类组织的目录式清单,框架技能(React、NestJS、Go、Unity 等)归在开发类之下。
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — Composio 维护(约 81.3k star;README 声明 Apache 2.0,仓库无根级 LICENSE 文件):README 自述收录 1000+ 可直接用的技能与插件,仓库内实际打包 860 余个 SKILL.md(主体在 `composio-skills/`,另镜像了 Anthropic 的文档技能等),适配 Codex / Cursor / Gemini CLI / Antigravity;偏工具型与集成型,含经 Composio 连接 1000+ 应用的 connect-apps 插件。最近一次提交为 2026-07。
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) — 约 51.2k star(MIT):3,355+ 个可安装 SKILL.md 的技能库,覆盖 Claude Code / Codex / Cursor / Gemini CLI;配套 AAS Core——在本地目录里检索完整技能文件、记录 agent 选中了哪些技能并预览计划(只做发现与记录,不做排序推荐),另有 CLI、MCP 与插件三种接入方式。
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — 约 31.1k star(MIT):README 自述 435 个生产级技能,覆盖工程、产品、营销、合规、金融与高管决策,另带 120 余个 agents,适配 13 个 coding agent;把"用大白话提问能否触发对应技能"的测试结果公开在 VERIFIED.md。
- [github/awesome-copilot](https://github.com/github/awesome-copilot) — GitHub 组织下的社区合集(约 42k star,MIT):收 custom agents、instructions、skills、hooks、workflows 与 plugins,仓库内 490 余个 SKILL.md;官网 awesome-copilot.github.com 提供全文检索与筛选;`copilot plugin marketplace add github/awesome-copilot` 安装。
- [skills-hub.ai](https://skills-hub.ai/) — 技能注册与发现站点:16,400+ 技能、320+ 来源,与 Anthropic / Microsoft / Google 等官方仓库同步;`npx @skills-hub-ai/cli` 一键安装,全部免费。

中文:

- [yzfly/awesome-skills-zh](https://github.com/yzfly/awesome-skills-zh) — 中文精选 Claude Skills 合集(约 75 star,Apache 2.0),附 Skills 技术原理与适用场景解析。
- [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) — 《Agent Skills 终极指南》(约 5.3k star;README 标注 Apache 2.0,仓库无 LICENSE 文件):快速入门、资源推荐、精选技能与实用工具。
- [xstongxue/best-skills](https://github.com/xstongxue/best-skills) — 通用中文技能合集(约 3.3k star,Apache 2.0),可装入 Cursor / Claude Code / Codex 等的 skills 目录。
- [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) — 中文 Agent 开发教程《从零开始构建智能体》(约 89.4k star),含 Skills 与 MCP 两种范式的对比与实战案例。
- [jnMetaCode/superpowers-zh](https://github.com/jnMetaCode/superpowers-zh) — superpowers 完整汉化 + 4 个中文原创技能(约 8.7k star,MIT),适配 26 款 AI 编程工具,附 npm 包与官网。
- [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) — 数字生命卡兹克开源的 AI Skills 合集(约 22.9k star,MIT):6 个技能——leader(帮你定义目标)、neat-freak(洁癖)、aihot、hv-analysis、khazix-writer、storage-analyzer;遵循 Agent Skills 开放标准,兼容 40+ agent,`/plugin marketplace add KKKKhazix/khazix-skills` 安装。README 提醒须保留整个技能目录(references / scripts / assets),只粘贴 SKILL.md 无法替代配套脚本。
- [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) — code秘密花园 的开源 Skills 合集(约 16.4k star,MIT):6 个技能——web-design-engineer(网页设计)、gpt-image-2(图像生成)、kb-retriever(知识库检索)、beautiful-article、motion-showreel 与 web-video-presentation;`npx skills add ConardLi/garden-skills` 安装。

聚合入口:[GitHub topic: claude-code-skills](https://github.com/topics/claude-code-skills) · [GitHub topic: anthropic-skills](https://github.com/topics/anthropic-skills) · 官方插件市场 [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) 见[第一章](#一官方资源与开放标准)

### 2.1 软件工程与方法论

- [obra/superpowers](https://github.com/obra/superpowers) — 约 335k star 的软件开发方法论框架(MIT)。以可组合技能 + 引导指令让 agent 自动遵循工作流:头脑风暴出规格 → git worktree 隔离 → 细粒度计划 → 子代理逐任务执行与双阶段评审;强制 TDD(先写测试否则删码)、系统化调试、完成前验证。Claude Code 官方插件市场可装,Codex / Cursor / Gemini CLI / Copilot CLI 等亦有对应安装方式。
- [mattpocock/skills](https://github.com/mattpocock/skills) — TypeScript 教育者 Matt Pocock 的日常工程技能集(约 343k star,MIT),定位"做真工程而非氛围编程":小而可组合、可改,涵盖需求拷问(grill-me / grill-with-docs)、规格与工单拆解(to-spec / to-tickets)、实现(implement / implement-spec,后者把工单当任务图并行跑子代理)、TDD、系统化调试(diagnosing-bugs)、领域建模与"深模块"架构(domain-modeling / codebase-design / improve-codebase-architecture)、代码评审与 PR(code-review / pr),并以 GLOSSARY.md + ADR 沉淀共享领域语言;另有 ask-matt 路由、wayfinder、retro 等。相较 superpowers 的体系化流程更轻量;`claude plugin install mattpocock-skills@claude-plugins-official` 或 `npx skills@latest add mattpocock/skills` 安装(支持 Codex 等)。
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Google Chrome 工程负责人 Addy Osmani 出品(约 124k star,MIT):覆盖 spec → plan → build → test → review → simplify 全生命周期的生产级工程技能。
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — 单项精品(约 207k star,MIT):让 agent 像"最懒的资深工程师"一样只写必要代码,附可复现基准测试(Ponytail 5:39 个任务、Opus 5.5、每题 5 次,实测代码量 -53%、耗时 -41%、成本 -26%、token -45%,且 98% 的高风险逻辑带测试)。
- [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) — 文件式持久规划(约 28.4k star,MIT):task_plan / findings / progress 三文件 + 生命周期 hook,计划可熬过 /clear 与进程崩溃,支持 60+ agent。
- 散落在产品仓库里的单项工程技能可直接取用:multi-pr-review(三个独立子代理以不同的随机文件顺序评审同一份 PR diff 再聚合,见 [dyad-sh/dyad](https://github.com/dyad-sh/dyad) 的 `.claude/skills/`)、resolve-conflicts(结构化合并冲突解决,见 [tailcallhq/forgecode](https://github.com/tailcallhq/forgecode) 的 `.forge/skills/`)。
- [github/spec-kit](https://github.com/github/spec-kit) — GitHub 官方的规格驱动开发(SDD)工具包(约 155k star,MIT):给 coding agent 提供结构化流程、可复用模板与成文产出;现提供四种入口——构建功能的 Spec-Driven Development(随核心内置)、诊断修复的 Bug fixing、判断想法是否值得投入的 Idea assessment,以及用扩展 / 预设 / 工作流 / bundle 采用或自组流程;`specify` CLI 初始化,支持多种 agent 集成,官方 README 同时提醒社区目录里的组件不是审计或背书。
- [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) — 轻量级规格驱动开发(约 76.7k star,MIT):用纯 Markdown 写带具体场景的需求,无专有语法;单人在单个仓库里对齐"要做什么",团队则用来在动手前跨 API 服务、前端与共享库对齐需求归属;支持 30+ 工具,`npm install -g @fission-ai/openspec@latest` 或 `brew install openspec`。
- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — "Breakthrough Method for Agile AI-Driven Development"(约 56.4k star,MIT):把想法或变更请求推进到可运行软件的敏捷 AI 驱动开发方法——先让未言明的假设变成显式决策,并作为上下文传递下去;流程按工作量伸缩,小改动直接构建,复杂工作才走完整深度;以 skills 形式分发(`npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'`)。
- [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) — GSD Core(约 12.1k star,MIT):Git. Ship. Done.——轻量的元提示 / 上下文工程 / 规格驱动开发框架,把调研、规划、执行等重活放进全新上下文的子代理里跑,以对抗 context rot;原仓库 gsd-build/get-shit-done(约 64k star)已归档并迁移至此。
- [garrytan/gstack](https://github.com/garrytan/gstack) — "交付信得过的 agent 代码"(约 143k star,MIT):像一支小工程队——`/office-hours` 在动笔前质疑你的想法,`/review` 读 diff 找生产级 bug,QA 在真实浏览器里验证,`/gstack-ship` 串起评审、测试与开 PR;自带破坏性命令守卫(官方回放 25.4 万条 agent 命令,拦截 98.1% 的破坏性命令);所有技能公开对照"不装 gstack 的同一模型"做评测,输了的技能直接删除。
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) — Google 开源的"大象与金鱼"模型插件(约 26.2k star,Apache-2.0):Elephant 持有项目上下文并起草规格,Goldfish 评审者不带先前对话、以全新上下文审视草稿以暴露隐含假设与盲点,人负责架构取舍并在实现前批准规格;内置针对软件规格的起草与设计评审工作流,其他文档可用 `/egm-review-loop`。

### 2.2 前端与全栈

- Anthropic 官方 frontend-design(前端审美与实现质量)——见[第一章](#一官方资源与开放标准)。
- [nexu-io/open-design](https://github.com/nexu-io/open-design) — OpenDesign(约 112k star,Apache 2.0):自称首个协作式 AI 设计 agent 工作区——从一句简报出发,用本地 coding agent 或 OpenDesign Cloud 生成遵循设计系统的原型,团队在同一项目里反馈、再由 agent 继续迭代;开源部分提供技能、设计模板、设计系统与插件;注意配套的 OpenDesign Cloud 与 Go / Design Plan 订阅为付费服务。
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — 单项精品(约 127k star,MIT):让 coding agent 做出 figma.com、x.ai 级别的企业官网,而非通用落地页——平实文案、单一设计系统、真实照片与品牌图标、每页一两个记忆点,并在真实浏览器里验证;需 Node 22+ 与本机 Chrome / Edge / Chromium,另有桌面版 TasteCode(内置设计 agent);`npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` 安装。
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — Together AI 联合创始人出品(约 68.7k star,MIT):"拒绝 AI slop 审美"的设计技能;v2 从 50 套"材质"主题里发三张牌,按访客要做的事来组织页面,并在真实浏览器里 lint 机器味套路(每段标题上方的小标、全大写字距标签、只高亮一个词的标题等),最后由全新上下文的评审者定夺;质检门分三层——Floor(对比度、焦点、reduced-motion、虚构事实、手机布局损坏)绝不放行,Reflex 可有据推翻,Finish 只管细节、不阻塞发布;`/hallmark redesign` 与 `/hallmark audit` 支持重做与只审不改。
- [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) — 花叔的设计技能(约 31.9k star,MIT),中文文档友好:在 agent 里打一句话,3 到 30 分钟拿回能交付的设计——网页与可点击的 App 原型、App Store 宣传图、小红书图文、可编辑 PPT、动画与信息图,3.5 版起新增微信小程序设计交付包;每个方向产出多个候选供挑选;`npx skills add alchaincyf/huashu-design` 安装。
- [ibelick/ui-skills](https://github.com/ibelick/ui-skills) — UI Skills 注册站与 CLI(约 12.0k star,MIT,2026-12-09 核对):已由个人技能集升级为技能目录——`npx ui-skills start / categories / list / get` 在终端浏览取用,另有 [MCP 服务器](https://www.ui-skills.com/mcp)(list_skills / get_skill)与 [playbook](https://www.ui-skills.com/playbook);由 motion-primitives 作者 Julien Thibeaut 维护,其本人的技能已迁至 [ibelick/skills](https://github.com/ibelick/skills)(约 2.8k star,MIT):14 个技能——baseline-ui(去 AI slop 基线清理)、improve-ui(只读审计并产出实施计划)、create-design-md(反推 DESIGN.md)、component-canvas / create-canvas、fixing-* 三项(无障碍、SEO 元数据、动效性能),及 extract-taste、session-reels、filming-software、photographing-software、device-frames 与路由技能 ui-skills-root;`npx skills add ibelick/skills` 安装。
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills) — 界面质量技能全家桶(约 13.8k star,MIT,2026-12-09 核对):17 个技能——better-* 八件套(interface 跨维度综合评审 / ui 细节抛光 / typography / colors / accessibility 对照 WCAG 2.2 / layout / motion 动效 / writing 界面文案),interface-review(评审分支 / PR 引入的界面回归)、explain-interface(逆向解释网站或动效如何实现)、build-design(Figma 或设计图还原 UI),及 variant / state-machine / break / afk / upskill / viewport-audit 等探索与压测工具;出品人 Jakub Krehel 为设计工程杂志 [Interfaces](https://interfaces.dev/) 主理人;`npx skills add jakubkrehel/skills` 一键安装,或 `/plugin marketplace add jakubkrehel/skills` 作为 Claude Code 插件市场取用;技能为 SKILL.md + 按需加载的参考文档。
- React / NestJS / Unity 等框架技能收录于 [BehiSecc 合集](https://github.com/BehiSecc/awesome-claude-skills);其中的全栈渐进披露包即 [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)(现为 72 个全栈开发技能,约 12.6k star,MIT)。
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — 约 161k star(MIT):跨平台、跨框架的 UI/UX 设计智能技能,内置可检索的 80 种 UI 风格、194 套配色、74 组字体搭配与 34 个落地页模式,并按行业列出"不要做什么"的反模式(如金融产品别用 AI 味的紫粉渐变);v2.0 的 Design System Generator 按项目需求推理生成整套设计系统;`/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` 或 `npm install -g ui-ux-pro-max-cli`。
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — 给 coding agent 的"设计词汇表"(约 124k star,Apache-2.0):装好后用 `/impeccable init` 起步,以 polish(打磨)、bolder(更大胆)表达方向,用 critique 与 audit 在上线前拦截 AI slop;共 24 个命令,适配 Claude Code、Cursor、Codex CLI、Copilot、Gemini CLI 等 20 个 agent;`/plugin marketplace add pbakaus/impeccable` 安装。
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — Skills for Designers and Engineers(约 63.8k star,MIT):22 个技能,聚焦动画与界面工程——animate、choreograph、gestures、animation-performance、review-animations、fix-layout-shift、pick-ui-library、prototype、mobile-native 等,兼有 apple-design 与 write-swift;经验源自作者在 Vercel、Linear 等公司的工作经历;`npx skills@latest add emilkowalski/skills` 安装。
- [greensock/gsap-skills](https://github.com/greensock/gsap-skills) — GSAP 官方技能(约 19.7k star,MIT):8 个技能教 agent 正确使用 GSAP——核心 API、时间线、ScrollTrigger、插件、React / Vue / Svelte 集成与性能;`npx skills add https://github.com/greensock/gsap-skills` 安装。
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — Vercel 官方技能集(约 35.7k star;仓库暂无许可证):9 个技能——react-best-practices(8 类 40+ 条规则)、web-design-guidelines(无障碍 / 性能 / 体验 100+ 条规则)、writing-guidelines(80+ 条规则)、composition-patterns、react-native-skills、react-view-transitions、deploy-to-vercel、vercel-optimize(先采指标再定位成本与性能问题)等;`npx skills add vercel-labs/agent-skills` 安装。

### 2.3 后端与语言生态

- [microsoft/skills](https://github.com/microsoft/skills) — 微软官方(约 3.3k star,MIT):面向 Azure SDK 与 Microsoft AI Foundry 的 175 个技能,另有自定义 agents、AGENTS.md 模板与 MCP 配置;按语言插件组织——Python 39、.NET 28、TypeScript 25、Java 25、Rust 7,加上语言无关的 Core 与 Foundry 各 11;`npx skills add microsoft/skills`,配套 [Skill Explorer 文档站](https://microsoft.github.io/skills/)可逐个安装。
- [laravel/boost](https://github.com/laravel/boost) — Laravel 官方(约 3.7k star,MIT):让 agent 按 Laravel 最佳实践编码的 guidelines + 技能(PHP)。
- [openai/plugins](https://github.com/openai/plugins) — OpenAI 官方 Codex 插件示例集(约 8.6k star;仓库无统一许可证,部分插件自带 LICENSE):前身 openai/skills 已声明弃用并指向本仓库;`plugins/` 下 62 个插件,每个以 `.codex-plugin/plugin.json` 为必备清单,可搭配 skills/、agents/、commands/、hooks.json 与 `.mcp.json`;代表性示例有 figma、notion、build-ios-apps、build-web-apps、expo、netlify、remotion 等。
- [larksuite/cli](https://github.com/larksuite/cli) — 字节飞书官方 CLI(约 18.3k star,MIT):200+ 命令、26 个 Agent Skills,覆盖即时消息、文档、多维表格、Sheet、幻灯片、日历、邮件、任务、会议等 18 个业务域,人与 agent 共用同一入口。
- [Unity-Technologies/skills](https://github.com/Unity-Technologies/skills) — Unity 官方工作流技能(约 1.4k star,自定义许可):37 个可复用技能,兼容 Claude Code、Copilot、Cursor、Cline 等 50+ agent,多数技能经 Unity CLI 直接驱动已打开的 Editor;`npx skills add Unity-Technologies/skills` 安装。使用 Claude Code 或 Codex 时,官方建议改装 [unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin)(约 720 star)——把同一批技能打包为一个插件,随插件一起更新并出现在原生的插件与斜杠命令菜单里。
- [google/skills](https://github.com/google/skills) — Google 官方(约 25.8k star,Apache-2.0):面向 Google 产品与技术(含 Google Cloud)的 Agent Skills,`skills/` 下 232 个——Cloud 206 个为主,另有 Ads 17、Developers 4、Analytics 2、Identity 2、platform-devices 1;`npx skills add google/skills` 安装。
- [googleworkspace/cli](https://github.com/googleworkspace/cli) — Google Workspace 官方 CLI(约 32.7k star,Apache-2.0):覆盖 Drive、Gmail、Calendar 等全部 Workspace API,结构化 JSON 输出,内置 40+ agent skills(仓库 95 个 SKILL.md);由社区 CLI 演进而来,现由 Google 支持;`npm install -g @googleworkspace/cli` 或 `brew install googleworkspace-cli`。
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) — Google Stitch 官方技能库(约 17.4k star,Apache-2.0):16 个技能打包为 stitch-design、stitch-build、stitch-utilities 三个纯技能插件,兼容 Antigravity、Claude Code、Codex、Cursor、Copilot、OpenCode;依赖 Stitch MCP 服务器与 Stitch API key;`npx skills add google-labs-code/stitch-skills --skill '*'` 安装。
- [android/skills](https://github.com/android/skills) — Android 官方(约 10.9k star,Apache-2.0):44 个面向 agent 的模块化技能,覆盖构建系统(AGP)、Jetpack Compose、Navigation 3、CameraX、性能(anr-audit-and-fix、r8-analyzer)、安全(权限 / Intent / JNI)、Play 支付与政策、Wear、XR 等;`/plugin marketplace add android/skills` 安装。
- [MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) — MiniMax 官方(约 14k star,MIT,Beta):面向 coding agent 的开发技能——frontend-dev、fullstack-dev、android-native-dev、ios-application-dev、flutter-dev、react-native-dev、shader-dev,另有 pptx-generator 插件与 minimax-docx / pdf / xlsx、多模态与音乐生成技能;`claude plugin marketplace add https://github.com/MiniMax-AI/skills` 安装。

### 2.4 测试与质量

- [LambdaTest/agent-skills](https://github.com/LambdaTest/agent-skills) — TestMu AI(原 LambdaTest)官方(约 405 star,MIT):90 余个测试技能(仓库实有 92 个 SKILL.md),覆盖 15+ 语言的 Playwright / Cypress / Selenium / Appium 等,生成生产级用例;需 TestMu AI 账号,`npx agentskillsforall add https://github.com/LambdaTest/agent-skills.git` 安装,供 Claude Code、Copilot、Cursor、Gemini CLI 等使用。
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) — 阿里巴巴官方(约 59.0k star,Apache 2.0):经阿里规模实战检验的混合架构代码评审,可接入 agent 工作流(工具型,非纯 SKILL.md)。
- [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) — Playwright 官方 CLI(约 15.7k star,Apache-2.0):录放并生成 Playwright 代码、检查选择器、截图,附带供 coding agent 使用的技能;README 直言对 coding agent 而言 CLI + SKILL 比 MCP 更省 token(无需把工具 schema 与可访问性树塞进上下文),而需要持久浏览器状态的探索式自动化仍适合用 [playwright-mcp](https://github.com/microsoft/playwright-mcp);`npm install -g @playwright/cli@latest`。
- Anthropic 官方 webapp-testing(Playwright 驱动的 Web 应用测试)——见[第一章](#一官方资源与开放标准)。
- superpowers 的 test-driven-development(红-绿-重构强制)——见 [2.1](#21-软件工程与方法论)。

### 2.5 DevOps 与基础设施

- [microsoft/azure-skills](https://github.com/microsoft/azure-skills) — Azure 官方技能插件(约 1.7k star,MIT):以工作流、决策树与护栏教 agent"Azure 的活儿怎么干"。
- [aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws) — AWS 官方 Agent Toolkit(约 3.8k star,Apache 2.0,已 GA):230+ skills + MCP + 插件(仓库实有 234 个 SKILL.md),awslabs 系列 MCP / 技能 / 插件的继任者;`aws configure agent-toolkit` 一键装配,Claude Code 亦可从官方市场装 aws-core、aws-agents、aws-data-analytics 等插件。
- [cloudflare/skills](https://github.com/cloudflare/skills) — Cloudflare 官方(约 3.6k star,Apache 2.0):教 agent"如何在 Cloudflare 上构建"。
- [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) — HashiCorp 官方(约 950 star,MPL-2.0):Terraform 16 + Packer 4 个技能,官方市场 terraform 插件的上游。
- [docker/skills](https://github.com/docker/skills)(容器化构建 / 测试 / 调试,约 680 star)、[grafana/skills](https://github.com/grafana/skills)(LGTM 可观测栈,带 lint + validate CI,约 330 star)、[getsentry/skills](https://github.com/getsentry/skills)(Sentry 团队自用并开源,31 个技能,`claude plugin install sentry-skills@sentry-skills`,约 1.2k star)等亦各有官方仓库。

### 2.6 数据与数据库

- [aliyun/data-agent-skill](https://github.com/aliyun/data-agent-skill) — 阿里云官方数据分析技能(约 60 star,暂无许可证):三个 skill——Python CLI Skill(面向终端或支持执行命令的 AI 助手)、MCP Skill(配 Go Server,面向 MCP 工具调用与多上游应用接入)、Arcvis 元技能(编写可复用的分析流程与报告模板)。
- [oceanbase/oceanbase-skills](https://github.com/oceanbase/oceanbase-skills) — OceanBase 官方技能集(约 9 star,Apache 2.0):13 个自包含技能,分两组——oceanbase-deploy(obd 部署运维:集群管理、obdiag 诊断、租户管理、基准测试等)与 seekdb 全生命周期(安装 / 构建 / 文档检索 / 导入 / 查询),兼容 Claude Code / Cursor / Windsurf 等支持 Agent Skills 规范的 agent。
- [supabase/agent-skills](https://github.com/supabase/agent-skills) — Supabase 官方(约 3.2k star,MIT):面向 AI agent 的 Supabase 开发技能。
- [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills)(约 580 star)、[mongodb/agent-skills](https://github.com/mongodb/agent-skills)(约 215)、[redis/agent-skills](https://github.com/redis/agent-skills)(约 180)、[neondatabase/agent-skills](https://github.com/neondatabase/agent-skills)(约 120)、[prisma/skills](https://github.com/prisma/skills)(约 83)等数据库厂商亦各有官方 agent-skills 仓库。

### 2.7 AI 与 LLM 应用开发

- Anthropic 官方 mcp-builder(生成 MCP 服务器骨架)——见[第一章](#一官方资源与开放标准)。
- [huggingface/skills](https://github.com/huggingface/skills) — Hugging Face 官方(约 11.5k star,Apache 2.0):把 Inference / Hub / datasets 生态能力交给 agent;以 `hf-cli` 技能为入口(教 agent 用全量 `hf` 命令:搜模型、管数据集与 bucket、起 Space、跑任务),其余工作流技能用 `hf skills add <skill-name>` 按需加装。
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — Google 官方(约 5.2k star,Apache 2.0):Gemini API / SDK 与模型交互技能。
- [NVIDIA/skills](https://github.com/NVIDIA/skills) — NVIDIA 官方(约 4.4k star,Apache 2.0):Physical AI / 机器人 / 仿真 / CUDA / RAG 端到端工作流;配套 [SkillSpector](https://github.com/NVIDIA/SkillSpector) 技能安全扫描器(约 29.2k star)。
- Vercel 官方技能见 [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)(收录于 [2.2](#22-前端与全栈));Netlify 等更多厂商官方技能见 [VoltAgent 合集](https://github.com/VoltAgent/awesome-agent-skills);Microsoft AI Foundry 技能见 [microsoft/skills](https://github.com/microsoft/skills)。

### 2.8 安全

- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — Cloudflare 官方安全审计技能(约 83.4k star,MIT,2026-12-09 核对):单仓库单技能,把 coding agent 变成安全审计员;六阶段编排隔离子代理——侦察(产出 architecture.md 与覆盖率台账 coverage-ledger.json)→ 按台账分派 hunter 逐面排查、覆盖率批评者查缺 → 每个候选交给未参与发现的全新 verifier 对抗验证 → 结构化输出 findings.json(confirmed / needs_validation / rejected 三档裁决,零依赖 Node 脚本对照 JSON Schema 校验)→ 独立复核最终记录 → 目标中立报告(REPORT.md / FINDINGS-DETAIL.md 等);附内存安全与二进制、提示注入与 LLM、Web 协议与认证、客户端、供应链与发布、云与部署、RPC 与消息、资源耗尽、租户隔离、桌面与本地 IPC 十类攻击面 hunting 手册。默认指引模式,仅显式要求完整审计或渗透测试才跑全流程;硬性要求 OS 级沙箱(禁外网、资源限额、只许写指定暂存路径),无沙箱时所有 lead 保持 needs_validation 而不执行目标代码。官方实测多次运行结果可加,单次运行约能覆盖重复运行漏洞总量的一半;`npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` 安装,方法源起见博客 [Build your own vulnerability harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness)。
- [trailofbits/skills](https://github.com/trailofbits/skills) — 顶级安全审计公司 Trail of Bits 的技能市场(约 8.7k star,CC-BY-SA-4.0):近百个技能与插件(仓库实有 99 个 SKILL.md)——静态分析、威胁建模、智能合约审计、GitHub Actions 安全审查(agentic-actions-auditor)、差异代码评审等,源自其真实审计工作流;可在 Claude Code、Codex 的插件市场与 ChatGPT 工作区市场安装(`/plugin marketplace add trailofbits/skills`)。
- [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) — 上述技能经 Trail of Bits 员工逐项代码评审后的精选市场(约 550 star,CC-BY-SA-4.0),每项均通过质量与安全审查;起因是公开技能中被发现过带后门与恶意 hook 的样本。
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) — 约 46.0k star(MIT):逆向工程 / 授权渗透测试 / 安全研究的技能路由包,定位"授权测试"边界清晰。
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — 约 36.8k star(MIT):面向漏洞挖掘与外部红队的技能包——85 个 skills + 16 个 slash commands,沉淀 681 个已披露 HackerOne 报告的模式(其中 633 个逐条可查),覆盖 24 类核心漏洞,其中 58 个 hunt-* 技能各带检测模式、payload、绕过表与利用链模板;可作为 Claude Code 插件安装。
- [morluto/rea](https://github.com/morluto/rea) — "Reverse Engineer Anything"(约 494k star,MIT):让 coding agent 逆向任何应用、游戏或网站——从应用行为一路看到二进制层面,解释某功能如何实现、给出证据,并为你的项目做一个版本;主技能 reverse-engineer-anything,另有产物格式、bug 修复、CI 测试审计等配套技能;原生反编译需自选支持目标格式的工具;README 明确仅限合法研究、教育、互操作与软件保存等获授权场景。`npx rea-agents setup` 安装。
- [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) — 约 37.3k star(Apache-2.0):817 个结构化网络安全技能,分 34 个领域,并映射到 MITRE ATT&CK、NIST CSF 2.0、MITRE ATLAS、D3FEND、NIST AI RMF 与 MITRE F3 六大框架;注意这是社区项目,与 Anthropic 无关(仓库名易误导),2026-08-31 后未再更新;`npx skills add mukul975/Anthropic-Cybersecurity-Skills` 安装。
- [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) — 约 12k star(MIT):进攻性安全技能库,每个 SKILL.md 针对一种攻击面给出专家级方法论(从 SQL 注入、shellcode 到 EDR 绕过、ADCS 滥用),目前 79 个,目标 130 个、23+ 类别。

### 2.9 文档与办公

- Anthropic 官方文档技能四件套 docx / pptx / xlsx / pdf(Claude 文档能力同款,现已随仓库改为 Apache 2.0)——见[第一章](#一官方资源与开放标准)。
- [tt-a1i/archify](https://github.com/tt-a1i/archify) — 约 106k star(Apache-2.0):把任何想法、计划或代码库变成可交互图表或一页纸答案——10 种图表类型、4 种风格的一页纸回答、架构诊断、故事走查(可出 1080p 视频)与 PR / MR 走查,产出为自包含 HTML;兼容 Claude Code / Codex / Cursor / OpenCode / Copilot。
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — 编辑级图表设计(约 80.8k star,MIT,Cathryn Lavery 出品):54 种图表类型,输出单个自包含 HTML + SVG 文件并套用你的品牌,可从 draw.io / Mermaid / Excalidraw / PlantUML 导入,导出 PNG / SVG;`npx skills add cathrynlavery/diagram-design` 安装。
- [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) — 宝玉的中文内容创作 20+ 技能(约 28.3k star,MIT):公众号排版、封面图、文章配图到发布的全流程,README 强调"按需安装"。
- [elvarofficial/teardown](https://github.com/elvarofficial/teardown) — 单项精品(约 4.8k star,MIT,2026-12-09 核对):把任意机械或机构做成可拆解的 3D 交互模拟器——单页离线 HTML(three.js 与字体全部内联),机器居中运转、四周面板读同一模型的真实数值、每个子系统一键展开,无人操作时自动巡游演示;同一套代码还可逐帧录成 60 fps 视频并合成程序化配乐;自带 V8 发动机、Cessna 起落架、Strandbeest 风力行走机构三个完整范例;工具型技能,依赖较重(Node 20+ 与 Playwright Chromium,视频另需 ffmpeg 与 Python 3),基于 whaleyxbt/claude-motion 构建;`npx skills add elvarofficial/teardown -g -a claude-code` 安装。
- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — Obsidian 官方(约 57.4k star,MIT):7 个技能教 agent 使用 Obsidian 及其开放格式——obsidian-markdown、obsidian-bases、json-canvas、obsidian-cli、obsidian-headless、defuddle、knap;遵循 Agent Skills 规范,Obsidian 已是 Claude、ChatGPT、Cursor 等平台的官方插件;`claude plugin marketplace add obsidianmd/obsidian-skills` 安装。
- [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) — 归藏的网页 PPT 技能(约 31.1k star,AGPL-3.0),适配 Claude Code / Codex:生成单文件 HTML 横向翻页 PPT、PPT 配图与多平台封面,内置编辑杂志与瑞士版式、排练与演讲者模式;每个踩过的坑都写进 checklist.md;`npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill` 安装。
- [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) — 约 95.9k star(MIT):Claude Code 插件,用多代理流水线分析项目,把每个文件、函数、类与依赖建成知识图谱,再给出可平移、缩放、搜索、提问的交互式仪表盘——主打"教会你的图,而非吓到你的图",适合接手陌生的大型代码库;`/plugin marketplace add Egonex-AI/Understand-Anything` 安装。
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — HeyGen 开源的 AI 视频编辑器(约 97.6k star,Apache-2.0):底层是把 HTML / CSS / JavaScript、媒体与可寻址动画确定性渲染成 MP4 的框架,可用 CLI、免费的 Studio 应用,或由 Claude Code / Codex / Cursor 通过技能驱动,改到帧级且不依赖 React;`npx skills add heygen-com/hyperframes` 或以 Claude Code 插件安装,另有社区技能库。
- [remotion-dev/skills](https://github.com/remotion-dev/skills) — Remotion 官方(约 9k star;仓库暂无许可证):14 个技能,定义在 Remotion 项目中工作的最佳实践,`npx skills add remotion-dev/skills` 安装。

### 2.10 科学与垂直领域

- [K-Dense-AI/scientific-agent-skills](https://github.com/k-dense-ai/scientific-agent-skills) — 原 claude-scientific-skills,约 60k star(MIT):现为 177 个科研技能(已移除从 anthropics/skills 引入的 docx / pdf / pptx / xlsx 四件套),覆盖生物、化学、医学、基因组学等领域的专用库与数据库操作;自述有 25 万+ 科研人员使用,另有桌面端 K-Dense BYOK。
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — 约 65.2k star(MIT):面向技术营销人的技能库——CRO、文案、SEO、分析与增长工程,赞助披露透明。
- [zLanqing/codex-claude-academic-skills](https://github.com/zLanqing/codex-claude-academic-skills) — 中文学术三件套(约 6.6k star,MIT):文献阅读 / PPT 生成、论文写作润色审稿、MATLAB / Python 科学计算与期刊级图表;2026-05 创建后未再更新。
- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) — 量化交易机构 Jane Street 出品(约 17.8k star,MIT,2026-12-09 核对):目前仅含一个技能 socratic-tutor,以苏格拉底式提问把 LLM 变成严格的私人教师——靠追问逼出推理,而不是灌输。开课先把主题拆成 4-10 个子技能,用 3-5 道由易到难的诊断题定位起点(诊断结束前不教任何内容),再按 0-5 级技能地图(0 一无所知 → 5 能教别人 / 应对边界情况)逐项推进;教学循环一次只问一个问题、问完即止,答错不给答案而是抛出更小的追问暴露矛盾,2-3 次失败后才直接讲解并换角度复测,答对时偶尔唱反调施压、要求守得住正确答案;评级从严——等级靠表现赢得而非赠予,须 2 次以上独立检验且至少一次是无提示回忆,穿插无预警的间隔复习,复习失败即降级,5 级须能应对边界或对抗性问题并讲得足以教人,全程不奉承;全部子技能达标(默认 4/5,要求精通则 5/5)后做综合期末测评,不过关则回到循环;支持 show progress / harder / easier / just tell me 等指令,save state 可导出进度块粘贴到新会话续学;入口设意图确认护栏,一次性的"解释一下 X"不会误触发整套教学流程。纯提示词技能:单个 SKILL.md(约 5 KB),无捆绑脚本,把技能目录复制进 agent 的 skills 文件夹即可用,纯聊天机器人则直接粘贴 SKILL.md 正文。技能自 Jane Street 内部仓库导出,不接受新增技能或改动现有技能文本的 PR(仅欢迎 issue),自行改编请留存副本。
- [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) — 约 60.1k star(CC BY-NC 4.0,禁止商用):面向 Claude Code 的学术研究技能套件,覆盖 research → write → review → revise → finalize 全流程,5 个技能——deep-research、academic-pipeline、academic-paper、academic-paper-reviewer、sr-screener(系统综述筛选);`/plugin marketplace add Imbad0202/academic-research-skills` 安装,README 有多语言版本(含简体中文)。
- [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) — 约 56.6k star(Apache-2.0):符合 Nature 论文学术表达与科研绘图的 25 个技能——nature-polishing、nature-writing、nature-figure、nature-reviewer、nature-response(审稿回复)、nature-paper2ppt / nature-paper2word、nature-literature-pipeline、nature-statistics 等;`npx skills add Yuan1z0825/nature-skills --list` 安装。注意 README 含 AI 会员代充等商业推广,取用时自行甄别。
- [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) — 约 14.5k star(CC BY-NC-SA 4.0):把博导十年科研经验炼化成可直接调用的 AI 技能,从 Idea 构思到论文投稿——idea-evaluator、intro-drafter、paper-writer、paper-polish、figure-designer、deep-research、pre-submission-reviewer 等 10 个技能,另有 rebuttal 指南与 drawio 复原;已作为科研技能嵌入豆包办公模式与百度库库 AI,并衍生出 Ducktor 原生插件。
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — 约 82.4k star(MIT):社交搜索技能,跨 Reddit、X、YouTube、TikTok、Hacker News、Polymarket 等 15+ 来源调研任意话题的近 30 天讨论,按点赞、播放乃至真实下注金额排序而非编辑推荐;单技能仓库,`npx skills add mvanhorn/last30days-skill -g` 安装。
- 游戏开发:[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)(约 42.6k star,MIT,49 个 agent + 75 个工作流技能,仿照真实工作室的分工把一句话创意推进成游戏)与 [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)(约 14k star,Apache-2.0,79 个游戏开发技能 + 路由器,覆盖 Godot、Unity、Unreal、Roblox 等 12 个引擎)。
- [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) — ARIS(Auto-Research-In-Sleep,约 20.6k star,MIT):纯 Markdown、无框架锁定的自主 ML 研究技能——跨模型评审循环、想法发现与实验自动化,兼容 Claude Code、Codex、OpenClaw 及任何 LLM agent;自称"是方法论而非平台"。
- 中文网文 / 长篇创作:[zenstory-ai/oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode)(约 9.3k star,14 个 skill 覆盖扫榜 → 拆文 → 大纲正文 → 去 AI 味 → 封面)与 [PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill)(约 6.2k star,从零生成 10-50 章完整中文小说;v2.0 引入三层递进问答、偏好记忆、中断续写与自动校验修复)。
- 金融投资方向可参考本仓库 [invest 插件](plugins/invest):A 股研究 9 技能(市场调研 / 公司研究 / 技术分析等)。

### 2.11 元技能(教 agent 写技能)

- Anthropic 官方 skill-creator 与 `template/` 脚手架——见[第一章](#一官方资源与开放标准)。
- superpowers 的 writing-skills(技能自我沉淀)——见 [2.1](#21-软件工程与方法论)。
- [agentskills.io 快速上手](https://agentskills.io/skill-creation/quickstart)与[格式规范](https://agentskills.io/specification)。
- [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) — 微软开源(约 19.8k star,MIT):"像训练神经网络一样训练技能"的文本空间优化器——带 epoch、batch size、学习率与验证门控,但不动模型权重;通过轨迹驱动的编辑与验证门控更新,为冻结的 LLM agent 训练出可复用的自然语言技能,产出可直接部署的 best_skill.md;属 AgentOpt 系列(SkillLens、Resource2Skill、EnvOpt、EvalOpt、Freehand)之一。
- [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) — 约 40k star(MIT):把书和文档蒸馏成按需加载的技能——提炼框架、决策规则与反模式,按章节拆文件,"是结构,不是摘要";`/book-to-skill ./my-book.pdf` 处理本地文件,或经 MCP 远程检索(`/book-to-skill search "Pro Git"`);`npx skills add virgiliojr94/book-to-skill` 安装。同类的"内容蒸馏"技能见 [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill)(约 13.6k star,MIT,把书、长视频、播客蒸馏成可调用技能)。
- [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) — 花叔的"女娲"(约 40k star,MIT):蒸馏任何人的思维方式——心智模型、决策启发式、表达 DNA——生成一个可运行的"视角技能",用名人的认知框架而非复读语录来帮你分析;基于 Agent Skills 开放标准,`npx skills add alchaincyf/nuwa-skill` 安装。同类的人物蒸馏技能见 [titanwings/distilly](https://github.com/titanwings/distilly)(约 27.1k star,MIT,原 Colleague Skill,附 arXiv 技术报告)。

### 2.12 输出风格与沟通

- [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) — 约 65.6k star(MIT),单一职责的输出风格技能:制止 agent 把答案埋进长篇大论——下一动作开头、步骤编号、每轮结尾给一个具体下一步、抑制跑题、错误就事论事、列表 ≤5 条、不写"好问题!"式开场白与总结腔;灵感源自《The Adult ADHD Tool Kit》,自称"无需确诊 ADHD 也能用"。核心就是一份 SKILL.md(10 条规则),另以 Claude Code / Codex 插件、Cursor / Copilot 技能、Gemini 扩展等多形态发布:`claude plugin marketplace add ayghri/i-have-adhd` 后 `claude plugin install i-have-adhd@i-have-adhd`,`/i-have-adhd` 启用。
- [blader/humanizer](https://github.com/blader/humanizer) — 约 78.4k star(MIT):以 24 条维基百科式反模式去除文本的 AI 生成痕迹;汉化版见 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)(约 24.6k star)。
- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) — "穴居人"极简输出风格技能 + 本地代理(约 126k star,Apache-2.0):让 agent 说得更少、读得更少,代码保持原样;官方实测整段 Claude Code 会话成本降低 42.9%(32 项编程与运维任务全部通过),并被 Adobe Research 引用、JetBrains 做 A/B 测试;适配 30+ agent。
- [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) — "说人话"(约 3k star,MIT):中文优先的去 AI 味改写,保事实、分场景,另有繁体衍生版。
- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) — 约 11.1k star(MIT):给 coding agent 的反 slop 规则手册——40 条规则分三层,外加 Liveliness Toolkit 与强制的 PASS / FAIL 报告,7 个技能仅在任务涉及 UI、文案或代码注释时按需加载;定位是过滤器而非风格指南,不规定配色、字体或布局。`npx skills add miqdadbadjuber/anti-slop` 安装;同类的 unslop 见 [MohamedAbdallah-14/unslop](https://github.com/MohamedAbdallah-14/unslop)(约 205 star,MIT,去除奉承开场、套话、对冲堆叠与破折号堆砌)。

### 2.13 Claude Code 插件与增强

- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) — 约 122k star(Apache 2.0):跨会话持久记忆插件,自动压缩会话并向未来会话注入上下文,兼容 Claude Code / Codex / Cursor / OpenCode 等 15+ agent。
- [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) — 约 34.9k star(MIT):开放的组件目录与 CLI,收录 1,980+ 项 skills、subagents、斜杠命令、hooks、MCP 服务器与 settings,可在 aitmpl.com 检索、预览每个组件写入的文件并组合安装;`npx claude-code-templates@latest` 直装,每个 PR 经 Claude Code 插件校验器检查并用 NVIDIA SkillSpector 扫描。
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — 约 27.0k star(MIT):161+ 专用 subagent 合集,持续更新。
- 上游注记:官方市场多个 external 插件为薄封装,上游是独立仓库——context7 → [upstash/context7](https://github.com/upstash/context7)(约 66.1k star,MIT,最新版库文档检索,现另有 `ctx7` CLI + Skills 模式)、playwright → [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)(约 40.8k star,Apache-2.0)、github → [github/github-mcp-server](https://github.com/github/github-mcp-server)(约 35.1k star,MIT,官方 MCP 服务器)、serena → [oraios/serena](https://github.com/oraios/serena)(约 32.1k star,基于 LSP 的语义检索;GPL-3.0-or-later,其中 SolidLSP 部分为 MIT)。
- [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) — 约 174k star(MIT):把一整间"AI 代理公司"装进 subagent——README 自述 230+ 个(仓库实有 270 余个),按 engineering、design、marketing、strategy、game-development、security 等部门划分,每个角色都有鲜明个性、工作流程与成型的交付物;源自一条 Reddit 帖子;配套 macOS / Linux / Windows 原生应用一键安装并自动更新。
- [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) — 约 41.3k star(MIT):"团队优先"的 Claude Code 多代理编排框架,86 个技能——`/autopilot`、`/ralph`、`/execute`、`/deep-interview` 等会话内技能与 `/team 3:executor ...` 式的多 agent 调度;以插件市场或 npm 包 `oh-my-claude-sisyphus` 安装,另有 Codex 版 oh-my-codex 与更轻量的 gajae-code。
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — `npx skills` CLI 本体(约 42.9k star,MIT):开放的 agent 技能安装器,配套发现站 skills.sh,支持 OpenCode、Claude Code、Codex、Cursor 等 75+ 个 agent;`npx skills find` 浏览、`npx skills add <owner/repo>` 安装、`npx skills update` 更新——本清单多数条目的安装命令都出自它。

## 三、Agent 上下文规范(AGENTS.md / CLAUDE.md / Rules)

> 这类资源回答"往 AGENTS.md / CLAUDE.md 等规则文件里写什么":工程规范、安全护栏与指令架构,决定 agent 的默认行为与边界。

### 3.1 标准与模板

- [agents.md](https://agents.md/) — AGENTS.md 开放标准("给 agent 的 README"):6 万+ 开源项目采用,Linux 基金会 Agentic AI Foundation 维护。约定:放仓库根目录,monorepo 中各包可嵌套、就近文件优先,聊天指令可覆盖文件规则;Codex / Gemini CLI / Cursor / Copilot / Junie 等广泛支持。
- [microsoft/skills](https://github.com/microsoft/skills) — 附现成 AGENTS.md 模板,沉淀 Azure SDK / AI Foundry 的工程规范。
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — 约 240k star(README 与 SKILL.md 标注 MIT,仓库无独立 LICENSE 文件;2026-04 后未再更新):一份可直接放进项目的 CLAUDE.md,提炼自 Andrej Karpathy 对 LLM 编码缺陷的观察——模型会替人做错误假设却不去核对,不管理自己的困惑,也不主动寻求澄清;规则涵盖先想再写(显式陈述假设、有多种解释就摆出来)、简单优先(不写没要求的抽象与"灵活性")、外科手术式改动(不顺手"改进"无关代码)等;同时打包为 karpathy-guidelines 技能与 Cursor 规则,语言无关,可直接并入规则文件。
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — 约 138k star(MIT):知名品牌设计系统的 DESIGN.md 合集——把配色、字体、间距等 tokens 与版式、组件模式、使用规则分析成一份纯文本文件,放进项目根目录并告诉 agent"照这个样子做个页面",即可生成视觉一致、贴合该品牌设计语言的 UI;无需 Figma 导出或 JSON schema,任何 coding agent 与 Google Stitch 都能直接读。
- [If You Build With AI, You Need This File](https://karozieminski.substack.com/p/if-you-build-with-ai-you-need-this) — AI 规则文件(CLAUDE.md 等)的写法:面向产品上下文、防止"agent 失控"的约束设计。

### 3.2 框架官方规范(可直接引入上下文)

- [laravel/boost](https://github.com/laravel/boost) — Laravel 官方编码规范 + 技能,直接约束 agent 产出符合框架惯例的代码。
- [microsoft/azure-skills](https://github.com/microsoft/azure-skills) — 以工作流 / 决策树 / 护栏形式提供 Azure 平台规范。

### 3.3 安全护栏与权限

- [guardrails.md](https://guardrails.md/) — 自治 agent 安全协议:以"Signs"(触发条件 / 确定性修复 / 理由 / 来源)沉淀失败教训,定义工件验证、上下文轮换、权限边界、速率限制四类通用护栏;放进项目根目录,agent 每轮迭代前读取。
- [Agentic Coding Hooks: Deterministic AI Guardrails](https://ranthebuilder.cloud/blog/agentic-coding-hooks-deterministic-ai-guardrails/) — 用 Claude Code hooks 做确定性护栏:概率性提示词管不住的事,交给钩子强制执行。
- [Equipping Claude Code with Deterministic Security Guardrails](https://blog.codacy.com/equipping-claude-code-with-deterministic-security-guardrails) — Codacy 实践:让每行代码都过确定性安全护栏的配置方法。
- [Practical Guardrails for Claude Code, Copilot, and Codex](https://dev.to/maxkrivich/ai-coding-agent-security-practical-guardrails-for-claude-code-copilot-and-codex-och) — 三大工具的权限收敽数字清单,配置可直接复制粘贴。

### 3.4 指令架构与提示词工程

- [The Complete Guide to Writing Agent System Prompts](https://medium.com/@fengliu_367/the-complete-guide-to-writing-agent-system-prompts-lessons-from-reverse-engineering-claude-code-09ecd87c7cc1) — 逆向 Claude Code 系统提示词:角色身份、安全边界、职责划分的四要素写法。
- [fainir/most-capable-agent-system-prompt](https://github.com/fainir/most-capable-agent-system-prompt) — 可整段粘贴的系统提示词:单代理优先架构、任务图、验证层、文件式持久记忆与自改进循环。
- [System Prompts, Tool Descriptions, and Instruction Hierarchies](https://zylos.ai/research/2026-03-30-prompt-engineering-ai-agent-systems-instruction-hierarchies/) — 生产级 agent 系统的指令层级研究。
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — "from vibe coding to agentic engineering"(约 69.8k star,MIT):持续更新的 Claude Code 最佳实践手册,主张主要工作流都收敛为 Research → Plan → Execute → Review → Ship 一套架构,附 9 个可参考的示例技能(presentation、time、weather 等)与 agent-teams 示例;适合作为写 CLAUDE.md、设计 agent 工作流时的对照清单。
- [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) — 约 18.5k star(MIT):面向上下文工程与 harness 工程的 26 个技能——上下文窗口的整体治理(system prompt、工具定义、检索文档、历史消息与工具输出的取舍)、lost-in-the-middle 等注意力衰减的应对、agent 运行循环设计与行为评估,平台无关;`/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering` 安装。

## 四、选型建议

1. 优先级:官方出品(Anthropic / Microsoft / Laravel / Trail of Bits / 阿里云等)> 活跃维护的单领域精品 > 堆砌式转载合集。
2. 判断维度:最近提交时间(本次复核已移除官方声明弃用的 anthropics/claude-plugins-community 与 openai/skills,以及长期停更的 travisvn/awesome-claude-skills、joneqian/claude-skills-suite 等条目);许可证(留意非开源许可:hesreallyhim/awesome-claude-code 为 CC BY-NC-ND,Imbad0202/academic-research-skills 为 CC BY-NC,HKUSTDial/Supervisor-Skills 为 CC BY-NC-SA;vercel-labs/agent-skills、remotion-dev/skills 暂无许可证;ComposioHQ/awesome-claude-skills、libukai/awesome-agent-skills、multica-ai/andrej-karpathy-skills 仅在 README 声明许可而无 LICENSE 文件;部分高星仓库为非标准 SPDX);是否渐进披露(元数据轻量、按需加载);是否符合 SKILL.md 开放标准(决定能否跨 Claude Code / Codex / ZCode 复用)。
3. 分工互补:技能教"怎么做事",MCP 提供"工具访问",规则文件定"行为边界"——按需组合,不要用规则文件硬编码本该做成技能的流程。
4. 安装第三方技能前先审读 SKILL.md 与捆绑脚本,确认无危险命令;优先选有人工审核背书的来源(如 trailofbits/skills-curated)。

## 收录标准与贡献

- **收录**:官方或知名团队出品;或社区口碑明确(star / 活跃度 / 被引)、仍在维护、可直接取用。
- **剔除**:长期停更且已有替代、纯镜像转载、无许可证且授权不明。
- 欢迎提 PR 补充条目(附一句话点评与核对日期),或直接修正过时信息。
