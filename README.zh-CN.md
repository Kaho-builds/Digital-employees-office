![数字员工 + 办公室](assets/banner.svg)

[English](README.md) | **简体中文**

# 数字员工 + 办公室 · 一人 AI 公司操作系统

> 一个人 + 一队 AI 员工，怎么把一家公司真的跑起来。
>
> **Digital Employees + Office** — an open-source operating system for a one-person AI company: a visual office dashboard, a roster of AI department agents, and the collaboration protocol that keeps them coordinated without burning tokens.

这不是一个 Demo 概念稿。它来自一套真实运行的系统：老板一个人，日常运营一家跨境电商独立站，SEO、社媒、品牌、内容、技术、客服、法务全部由 AI 部门员工承担，老板只做三件事——定方向、批复、本人账号的动作。

系统由三部分组成：

1. **总裁办公室（可视化层）**：一间三层 3D 办公室，11 个工位，总经理坐镇，状态板实时显示各部门在干什么、什么在等老板拍板、什么卡住了。「等你拍板」面板点选批复，批复直接进执行队列。
2. **数字员工（组织层）**：总经理 + 各部门 AI 员工，每人一张职责卡：管什么、吃什么输入、交什么输出、什么事必须上报。
3. **协同协议（规则层）**：六条硬规则管住多 Agent 协同最容易翻车的地方——传话失真、重复汇报、派单没人接、批复被重复执行、上下文爆炸烧 token。

## 架构一览

![组织架构与数据流](assets/architecture.svg)

```mermaid
flowchart TD
    BOSS["👑 董事长（真人老板）<br/>定方向 · 批复 · 本人账号动作"]
    GM["🧭 总经理 Agent<br/>唯一中枢：派单 · 验收 · 汇总"]
    subgraph DEPT["部门 AI 员工"]
        SEO["SEO"]
        SOC["社媒"]
        BRAND["品牌设计"]
        CONTENT["内容"]
        ENG["技术"]
        CS["客服"]
        LEGAL["法务"]
    end
    TABLE[("📋 状态表 + 文件<br/>单一真相源")]
    QUEUE[("✅ 批复队列<br/>点选批复 → 执行 → 回写")]
    OFFICE["🏢 总裁办公室<br/>状态板 · 工位 · 拍板面板"]

    BOSS -->|"每日一次定版汇报 / 批复"| GM
    GM -->|"派单（送达制）"| DEPT
    DEPT -->|"进度 / 交付 / 卡点写入"| TABLE
    GM -->|"读状态汇总"| TABLE
    BOSS -->|"点选批复"| QUEUE
    QUEUE -->|"执行并回写结果"| GM
    TABLE --> OFFICE
    QUEUE --> OFFICE
    OFFICE --> BOSS
```

## 核心卖点：协同与省 token

多 Agent 系统最贵的不是模型，是**上下文浪费**：部门之间整段转发报告、老板被轮询式汇报淹没、每个 Agent 都背着全公司的历史。这套协议反过来设计：

- **流转只走表和文件，不走聊天** — 状态只有一个真相源，聊天里只发链接 + 结论。
- **汇报单次制** — 每天一次定版汇报替代全天轮询；没变化就不汇报。
- **派单送达制** — 立行 ≠ 派达，必须拿到带执行锚的接单回音，杜绝「以为派了、其实没人接」。
- **批复队列** — 老板点选即入队，执行后回写，已批条目置灰，防重复执行。
- **分级授权** — 托底内的事员工全权跑、只报结果；只有三类事回老板：本人账号动作、方向性取舍、对外承诺与花钱。
- **增量上下文** — 每个部门只读自己那条线的状态增量，不背全公司历史。

![一天的工作流](assets/workflow.svg)

详见 [`docs/collaboration.md`](docs/collaboration.md) 与 [`docs/token-efficiency.md`](docs/token-efficiency.md)。

## 仓库结构

```
digital-employees-office/
├── README.md                  # 英文主版
├── README.zh-CN.md            # 本文件（简体中文）
├── assets/                    # 横幅与示意图（SVG）
├── LICENSE                    # MIT
├── office/
│   └── index.html             # 单文件演示页：状态板 + 工位 + 拍板面板（双击即开）
├── agents/                    # 数字员工编制
│   ├── README.md              # 编制总览
│   ├── general-manager.md     # 总经理职责卡
│   ├── seo.md                 # SEO
│   ├── social-media.md        # 社媒
│   ├── brand-design.md        # 品牌设计
│   ├── content.md             # 内容
│   ├── engineering.md         # 技术
│   ├── customer-service.md    # 客服
│   └── legal.md               # 法务
├── docs/
│   ├── architecture.md        # 组织架构与数据流
│   ├── collaboration.md       # 六条协同协议
│   └── token-efficiency.md    # 省 token 方法论
├── templates/
│   ├── task-dispatch.md       # 派单格式模板
│   ├── daily-report.md        # 每日汇报四象限模板
│   └── approval-queue.example.json  # 批复队列结构示例
└── data/
    └── demo-state.json        # 演示状态数据（虚构）
```

## 快速开始

**看演示**：直接用浏览器打开 `office/index.html`，无需构建、无需联网。里面是状态板、工位网格和可点选的「等你拍板」面板，全部为虚构演示数据。

**搭自己的**：

1. 先读 `docs/collaboration.md`，把六条协议定下来——这是地基，界面只是壳。
2. 按 `agents/` 的职责卡给你的每个 Agent 写系统提示词（骨架已备，占位符 `{{ }}` 替换成你的业务）。
3. 准备一张状态表（电子表格或 JSON 文件均可），字段参考 `data/demo-state.json`。
4. 派单用 `templates/task-dispatch.md`，每日汇报用 `templates/daily-report.md`，批复走 `templates/approval-queue.example.json` 的结构。
5. 把 `office/index.html` 里内嵌的演示数据换成读你自己的状态表，它就是你的总裁办公室。


## 说明

- 本仓库所有公司、产品、数字均为**虚构演示数据**，不含任何真实业务信息。
- 协议与模板与具体模型、平台无关，可用于任何支持多 Agent / 多对话的工具链。
- License：MIT，见 [`LICENSE`](LICENSE)。作者：Kaho。

---

## English summary

**AI President Office** is the open-source blueprint of a real one-person AI company. A human founder runs a cross-border e-commerce store with a team of AI department agents (general manager, SEO, social media, brand, content, engineering, customer service, legal). The repo contains: a single-file visual office dashboard (status board, workstations, one-click approval panel), role cards with prompt skeletons for each agent, and — most importantly — the six-rule collaboration protocol (single chain of command, state in tables/files only, confirmed task dispatch, once-a-day reporting, an approval queue, tiered authorization) plus a token-efficiency playbook that keeps multi-agent context costs under control. All data in this repo is fictional demo data. MIT licensed.
