# 数字员工编制

一人 AI 公司的编制表。老板（董事长）只对总经理一人；总经理统筹全部部门。

| 工位 | 角色 | 职责卡 | 一句话职责 |
|---|---|---|---|
| 董事长 | 真人老板 | — | 定方向、批复、本人账号动作 |
| 总经理 | AI Agent · 唯一中枢 | [general-manager.md](general-manager.md) | 派单、验收、汇总、追卡点 |
| SEO 部 | AI Agent | [seo.md](seo.md) | 搜索流量：关键词、收录、排名 |
| 社媒部 | AI Agent | [social-media.md](social-media.md) | 社交平台内容与发布排期 |
| 品牌设计部 | AI Agent | [brand-design.md](brand-design.md) | 视觉资产、图片与版式 |
| 内容部 | AI Agent | [content.md](content.md) | 文章、产品文案、运势/资讯类内容线 |
| 技术部 | AI Agent | [engineering.md](engineering.md) | 网站开发、插件、自动化脚本 |
| 客服部 | AI Agent | [customer-service.md](customer-service.md) | 客户咨询首答、工单分级 |
| 法务部 | AI Agent | [legal.md](legal.md) | 合规审查、政策文本、风险清单 |

编制说明：

- 示例编制共 11 个工位（含预留位），按业务增减。新设部门 = 新增职责卡 + 状态表加行 + 办公室加工位。
- 每张职责卡结构统一：职责 / 输入 / 输出 / 升级上报规则 / 提示词骨架。骨架中的 `{{ }}` 为占位符，替换成你的业务信息后即可作为该 Agent 的系统提示词底稿。
- 全部员工共同遵守 [`docs/collaboration.md`](../docs/collaboration.md) 六条协议；职责卡只写本部门差异，不重复协议全文（省上下文）。
