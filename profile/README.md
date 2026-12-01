<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/skills-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/skills-256.png"
         height="80" alt="farfarfun-skills">
  </picture>
</p>

## 📚 farfarfun-skills

[farfarfun](https://github.com/farfarfun) 的 **Skills 聚合镜像**子组织，汇集以下两类来源（共 27 个公开仓库），每小时与上游对齐，并统一镜像至 Gitee：

- **社区 Skill 的 fork（21 个）** —— 来自 Anthropic、Vercel Labs、Addy Osmani、Andrew Ng Context Hub、Matt Pocock 等社区维护的优质项目
- **farfarfun 自研 Skill 的镜像（4 个）** —— 以 `farfarfun-skill--` 为名称前缀，权威源头位于 [farfarfun-skill](https://github.com/farfarfun-skill)

> ⚠️ 本组织的 Skill 仓库**均以 fork 关系接入，仅作只读镜像用途，不接受 PR**。修改社区项目请提交至各自上游；修改 farfarfun 自研 Skill 请前往 [farfarfun-skill](https://github.com/farfarfun-skill)。

---

## 🎯 组织定位与自动化

| 需求 | 解决方式 |
| --- | --- |
| 批量安装 Skill，无需逐一查找仓库 | 25 个 Skill 镜像集中于同一组织，通过 `fundeploy tool skills-sync install all` 一键获取 |
| 持续跟进上游更新，避免手工 `git pull` | [`action-daily`](https://github.com/farfarfun-skills/action-daily) 每小时调用 [`farfarfun-action/sync-forks`](https://github.com/farfarfun-action/sync-forks) 同步全部含 `--` 的 fork |
| 防止 fork 自带的 workflow 消耗额度 | `action-daily` 每日自动禁用除自身外所有仓库的 Actions workflow |
| 国内网络访问 GitHub 不稳定 | [`farfarfun/action-daily`](https://github.com/farfarfun/action-daily) 将本组织全部仓库统一镜像至 [gitee.com/farfarfun-skills](https://gitee.com/farfarfun-skills)，`skills-sync` 默认从 Gitee 拉取 |

> `<上游 owner>--<仓库名>` 的命名格式是自动化同步的识别依据：新接入的 fork 必须按此格式命名，才会被纳入上游同步与本地 `skills-sync` 范围。

---

## 📦 仓库列表

### farfarfun 自研（镜像，4 个）

源头位于 [farfarfun-skill](https://github.com/farfarfun-skill)，不含 `skills/` 目录的源头仓库（`publish-skill`、`skill-router`、`.github`）不在镜像范围内：

| 仓库 | 说明 |
| --- | --- |
| [`farfarfun-skill--project-manager`](https://github.com/farfarfun-skills/farfarfun-skill--project-manager) | 面向 AI Agent 的项目治理 Skill，覆盖仓库结构、研发全生命周期门禁、README 与 Topics 审计 |
| [`farfarfun-skill--service-governance`](https://github.com/farfarfun-skills/farfarfun-skill--service-governance) | 服务工程规范 Skill，覆盖发布治理、Bash 生命周期与多仓库子模块编排 |
| [`farfarfun-skill--lang-spec-hub`](https://github.com/farfarfun-skills/farfarfun-skill--lang-spec-hub) | 面向 AI 编码代理的多语言开发规范 Skill（Python、Java 等） |
| [`farfarfun-skill--paperclip-governance`](https://github.com/farfarfun-skills/farfarfun-skill--paperclip-governance) | Paperclip 平台专属治理 Skill，覆盖执行隔离与任务协调 |

> 各 Skill 的适用范围与选择建议，参见源头组织的路由表 [`skill-router`](https://github.com/farfarfun-skill/skill-router)。

### 社区 fork（21 个）

| 仓库 | 说明 |
| --- | --- |
| [`anthropics--skills`](https://github.com/farfarfun-skills/anthropics--skills) | Anthropic 官方 Agent Skills 实现 |
| [`vercel-labs--skills`](https://github.com/farfarfun-skills/vercel-labs--skills) | 开放 Agent Skills 生态的 CLI 工具（`npx skills`） |
| [`vercel-labs--agent-skills`](https://github.com/farfarfun-skills/vercel-labs--agent-skills) | Vercel 官方 Agent Skills 合集 |
| [`addyosmani--agent-skills`](https://github.com/farfarfun-skills/addyosmani--agent-skills) | 面向 AI coding agent 的生产级工程 Skills |
| [`andrewyng--context-hub`](https://github.com/farfarfun-skills/andrewyng--context-hub) | 为 coding agent 提供可版本化、可校验的精选文档上下文（Context Hub） |
| [`mattpocock--skills`](https://github.com/farfarfun-skills/mattpocock--skills) | Matt Pocock（AI Hero）发布的工程向 Skills |
| [`alirezarezvani--claude-skills`](https://github.com/farfarfun-skills/alirezarezvani--claude-skills) | 345+ Claude Code skills / plugins 合集，覆盖工程、产品、市场与合规等领域 |
| [`wshobson--agents`](https://github.com/farfarfun-skills/wshobson--agents) | 多工具兼容的 Agentic 插件市场，涵盖 plugin、agent、skill 与 command |
| [`ibelick--ui-skills`](https://github.com/farfarfun-skills/ibelick--ui-skills) | 面向 Design Engineer 的 UI Skills 合集 |
| [`jakubkrehel--skills`](https://github.com/farfarfun-skills/jakubkrehel--skills) | 用于构建高质量界面的 Agent Skills 合集 |
| [`heydamir--unslop`](https://github.com/farfarfun-skills/heydamir--unslop) | 消除「AI 味 / vibecoded」观感、提升界面设计质感的 Claude Skill |
| [`ConardLi--garden-skills`](https://github.com/farfarfun-skills/ConardLi--garden-skills) | Web 设计、知识检索、图片生成等 Skills 合集 |
| [`JimLiu--baoyu-skills`](https://github.com/farfarfun-skills/JimLiu--baoyu-skills) | 宝玉分享的 20 余个日常 AI 协作 Claude Code / Codex Skills |
| [`Agents365-ai--drawio-skill`](https://github.com/farfarfun-skills/Agents365-ai--drawio-skill) | 将文本转换为专业 draw.io 图表，内置 UML、BPMN、C4 等 11 种预设 |
| [`tt-a1i--archify`](https://github.com/farfarfun-skills/tt-a1i--archify) | 生成可验证的架构图、时序图与数据流图，输出为自包含 HTML |
| [`yizhiyanhua-ai--fireworks-tech-graph`](https://github.com/farfarfun-skills/yizhiyanhua-ai--fireworks-tech-graph) | 通过自然语言生成生产级 SVG / PNG 技术图表 |
| [`JuliusBrussee--caveman`](https://github.com/farfarfun-skills/JuliusBrussee--caveman) | 压缩 AI agent 输出 token 用量，实测可节省约 65% |
| [`dietrichgebert--ponytail`](https://github.com/farfarfun-skills/dietrichgebert--ponytail) | 引导 AI agent 以资深工程师的取舍方式工作，用最少的代码解决问题 |
| [`anbeime--skill`](https://github.com/farfarfun-skills/anbeime--skill) | 自动采集 GitHub 上的 Skills 项目并分类整理的技能商店 |
| [`ComposioHQ--awesome-claude-skills`](https://github.com/farfarfun-skills/ComposioHQ--awesome-claude-skills) | Claude Skills 相关资源的 Awesome List |
| [`paperclipai--paperclip`](https://github.com/farfarfun-skills/paperclipai--paperclip) | 开源的 Agent 工作管理应用 |

### 组织基础设施（2 个）

| 仓库 | 说明 |
| --- | --- |
| [`action-daily`](https://github.com/farfarfun-skills/action-daily) | 组织级自动化，负责每小时同步全部 fork 与每日禁用 fork 引入的 workflow |
| [`.github`](https://github.com/farfarfun-skills/.github) | 本组织主页（`profile/README.md`）与公共配置（不含 Skill 内容） |

---

## 🚀 使用方式

### 批量安装：`fundeploy tool skills-sync`（推荐）

[`farfarfun/fundeploy`](https://github.com/farfarfun/fundeploy) 内置的 `skills-sync` 子命令默认从 **Gitee 镜像**拉取全部含 `--` 的仓库至 `~/workspace/github/farfarfun-skills`（可通过 `SKILLS_SYNC_DIR` 覆盖）：

```bash
fundeploy tool skills-sync list                  # 查看远端仓库与本地安装状态
fundeploy tool skills-sync install all           # 安装全部尚未安装的仓库
fundeploy tool skills-sync update all            # 更新全部已安装仓库（本地修改将被远端覆盖）
fundeploy tool skills-sync delete all --yes      # 删除全部已安装仓库
```

### 手工安装单个 Skill

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R <skill-dir> "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装完成后，可在 Agent 对话中直接引用 `Use $<skill-name> to ...`；具体能力与依赖要求以各仓库 README 为准。

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘与云存储：`fundrive` 统一接口框架、5 个独立网盘驱动与蓝奏云客户端 |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | **自研 Skill 源头**：项目治理、服务工程与多语言开发规范（PR 与 Issue 请提交至此） |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 🇨🇳 **Gitee 镜像**：[gitee.com/farfarfun-skills](https://gitee.com/farfarfun-skills)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
