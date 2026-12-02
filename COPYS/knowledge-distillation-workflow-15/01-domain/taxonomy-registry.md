# Taxonomy Registry — 类型体系成长注册表 v5.0

本文件定义当前领域知识库的知识元类型注册规则。

## 一、设计原则

1. **基础类型先行**：15 类 knowledge unit，4 类 structure node；Cluster 属于发现候选，不是结构类型。
2. **发现优先于预设**：新类型必须来自摄入、查询、审查中的反复结构性需求。
3. **类型晋升有证据**：候选类型必须证明现有类型无法清晰表达其语义角色。
4. **迁移可恢复**：新增、合并、弃用类型须保留映射记录（见 taxonomy-migration-map.json）。
5. **领域可替换**：不同垂直领域可扩展不同类型，但共享同一套生命周期和审查协议。

## 二、Knowledge Units（15 类基础类型）

| # | 目录 | type | 判定问题 | 角色 |
|---:|---|---|---|---|
| 1 | `persons/` | `person` | X 是谁，做了什么？ | 自然人行动者 |
| 2 | `families/` | `family` | 这个亲缘群体是谁？ | 由血缘／婚姻／收养维系的家族 |
| 3 | `institutions/` | `institution` | 这个组织是什么？ | 组织实体（博物馆/图书馆/学校/报社/出版社） |
| 4 | `political-entities/` | `political_entity` | 这个统治实体如何统治？ | 可立法／征税／司法／外交／行政强制的政治主体 |
| 5 | `civilizations/` | `civilization` | 这个文明综合体是什么？ | 已进入国家阶段的最大社会文化单位 |
| 6 | `cultures/` | `culture` | 这种文化形态是什么？ | 弥散共享的实践／形态／传统／运动 |
| 7 | `places/` | `place` | 这个地理实体在哪？ | 地理坐标点 |
| 8 | `buildings/` | `building` | 这栋建筑是什么？ | 被建造、不可移动、可进入的建造物 |
| 9 | `works/` | `work` | 这件东西是什么？ | 可移动、可观看／触摸的造物 |
| 10 | `publications/` | `publication` | 这部出版物是什么？ | 经刊行、具书目身份的文本 |
| 11 | `archives/` | `archive` | 这份文献是什么？ | 未刊、文献形态的档案 |
| 12 | `terms/` | `term` | 这个词是什么意思？ | 稳定术语/概念名称/设计原则 |
| 13 | `ideas/` | `idea` | 这个观念主张什么？ | 需一个以上术语才能说清的思想整体 |
| 14 | `events/` | `event` | 发生了什么？ | 一次性、有起止时间与参与者 |
| 15 | `procedures/` | `procedure` | 一般怎么做？ | 可重复、有角色与步骤的操作 |

**判定顺序**：术语 → 观念 → 工序 → 事件 → 集体（家族／机构／政治主体／文明／文化）→ 地点 → 建筑 → 作品 → 文本（已刊出版物／未刊档案）→ 人物。知识种类先于对象种类。

## 三、Structure Nodes（4 类）

| 目录 | node_type | 角色 | 判断规则 |
|------|-----------|------|---------|
| `structure/domains/` | `domain` | Level 1 总问题域 | 当前项目信息可视化史与理论 |
| `structure/dimensions/` | `dimension` | Level 2 分析维度 | 当前 A–E 五维度 |
| `structure/themes/` | `theme` | 稳定问题群 | hierarchy Level 3；A.1/B.2 等代码 |
| `structure/topics/` | `topic` | 可研究问题 | hierarchy Level 4；组织多类 KU 材料 |

> structure node 不是 knowledge unit。如果一个对象可包含多个 unit，应提升为 structure node。
> canonical hierarchy 为 domain -> dimension -> theme -> topic -> KU。Cluster 仅存在于 discovery candidate/work package，可对任意层级形成召回信号，但不能作为正式 structure node。

## 四、Assertion & Evidence 层

| 元素 | 存储 | 格式 |
|------|------|------|
| `claim` | `quality/claim-registry.yml` | YAML |
| `evidence` | `quality/` | JSON |
| `source` | 嵌入 claim/evidence | 内联 |
| `citation` | 嵌入 source | Chicago 17th |

> claim 不作为 knowledge unit 目录存在。`ideas/` 已于 2026-12-02 恢复为正式 KU 类型（手册 15 类），旧 `idea` 到 claim/term 的迁移不再适用。

## 五、废弃类型映射

| 旧 type | 新 type | 迁移日期 |
|---------|---------|---------|
| `concept` | `term` | 2026-05-08 |
| `technique` | `procedure` 或 `term` | 2026-05-08 |
| `case` | `event` 或 `topic`（structure node） | 2026-05-08 |
| `theme` | structure node（非 knowledge unit） | 2026-05-08 |
| `conflict` | frontmatter `conflicts` 字段或 quality/ | 2026-05-08 |

> `idea` 于 2026-12-02 由废弃类型恢复为正式类型（15 类扩展），迁移映射见 `06-runtime/governance/taxonomy-migration-map.json`。

完整映射见 `06-runtime/governance/taxonomy-migration-map.json`。
