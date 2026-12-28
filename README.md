# AI 项目管理模板

一套面向 AI 协作的项目管理基础结构：用 `AGENTS.md` 作为单一入口，用 `docs/` 分层保存项目记忆，用 `.agents/skills/` 沉淀可复用工作流。本模板从实际运营项目中抽离，只保留通用方法，不含任何具体业务脚本、站点配置或密钥。

## 包含什么

- `AGENTS.md` — 代理入口：范围、秘密规则、会话开始顺序、技能与命令约定、工作规则、记忆维护协议。
- `docs/` — 分层项目记忆：当前状态、机制与约束、决策与理由、文件地图。
- `.agents/skills/` — 项目级通用技能：`project-memory`、`find-skills`、`humanizer`。
- `.env.example` / `.gitignore` — 配置与秘密分离的约定。
- `ONBOARDING.md` — 新环境（如 git clone 后）的初始化清单。
- `CHANGELOG.md` — 用户可见的重要变更记录。

## 不包含什么

- 具体业务的 API 客户端、发布/上传/图片处理等技能，以及业务数据库、运行产物和任何真实凭据。
- 不绑定语言或框架；共享环境的具体工具（如 Python 的 uv）可按项目替换。

## 快速开始

1. 复制本文件夹作为新项目根目录（或作为私有模板仓库的起点）。
2. 复制 `.env.example` 为 `.env` 并填入本项目需要的变量；不要提交 `.env`。
3. 按 `ONBOARDING.md` 初始化本地环境与运行产物，再把项目真实状态写入 `docs/`。
4. 阅读 `AGENTS.md` 与 `docs/STATUS.md` 开始工作；新流程沉淀为 `.agents/skills/<name>/SKILL.md`，新事实按记忆协议归档。

## 核心方法

- **单一入口**：只有 `AGENTS.md` 放代理行动规则；项目事实放 `docs/`，入口里只链接不复述。
- **分层记忆**：`STATUS` 是当前快照；`ARCHITECTURE` 讲机制、不变量和坑；`DECISIONS` 讲为什么；`TREE` 是地图；`CHANGELOG` 记用户可见变化。同一个事实只有一个权威出处。
- **技能项目化**：可复用流程按 `SKILL.md` + `references/` + `scripts/` 放在 `.agents/skills/`，随项目复制；来源可追踪的技能用 `skills-lock.json` 锁定；第三方技能先核实存在并审查内容再安装。
- **配置与秘密分离**：技能和文档保持通用，配置/凭据只在被忽略的 `.env` 或本地凭据文件；文档只记录变量名。
- **共享运行环境**：依赖与虚拟环境放在项目根目录统一管理，技能目录只放脚本，避免每个技能重复建环境。
- **先读后写、逐步确认**：先读取或发现合法参数，再逐个执行写操作并确认成功信号；只读外部数据源，派生数据留在项目内。
- **有证据的状态**：只把观察到的结果写成现状，未验证/计划中的内容明确标注；结束或中断前刷新 `STATUS`，让下一个会话可接手。

## 文档

- `AGENTS.md` — 代理入口与工作规则
- `docs/TREE.md` — 注释版文件地图
- `docs/ARCHITECTURE.md` — 结构、流程、不变量与常见坑
- `docs/DECISIONS.md` — 通用决策与理由
- `docs/STATUS.md` — 当前状态、下一步与验证结果
- `ONBOARDING.md` — 新环境初始化指南
- `CHANGELOG.md` — 变更记录

完整方法论文档见 `.agents/skills/project-memory/SKILL.md` 及 `references/`；技能发现与安装见 `.agents/skills/find-skills/SKILL.md`。
