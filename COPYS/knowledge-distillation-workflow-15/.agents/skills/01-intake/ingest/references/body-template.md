# 知识元正文模板 v5.0

> 当前正文模板适用于 15 类 KU：person / family / institution / political_entity / civilization / culture / place / building / work / publication / archive / term / idea / event / procedure。旧 concepts / techniques / cases 不再作为 KU 类型；ideas 自 2026-12-02 起恢复为正式类型。

## 一、通用结构

所有 KU 正文至少包含：

1. `## 描述` 或 `## 定义`
2. `## 核心内容`
3. `## 在层级体系中的位置`
4. `## 相关知识元`
5. `## 验证状态`
6. `## 参考文献`

`## 相关知识元` 是兼容展示章节；正式关系以 `relation-index.yml` 与 frontmatter `relations` 镜像为准。

## 二、通用模板

```markdown
## 描述

<1-3 句中文精确描述，说明对象边界与本体系相关性。>

## 核心内容

<按类型填写专有字段；不得用空泛摘要替代对象内容。>

## 在层级体系中的位置

- primary_domain:
- primary_dimension:
- primary_theme:
- topic_memberships:
- role_in_theme:
- scope_note:

## 相关知识元

- [中文名（关系说明）](../<type>/<slug>.md)

## 验证状态

- evidence_status:
- verification_level:
- last_verified:
- no-data / external_lookup:
- limits:

## 参考文献

1. <Chicago 17th citation>
```

## 三、类型专有内容提示

### person

```markdown
## 核心内容

- **name_original**:
- **language_original**:
- **name_zh**:
- **birth_death**:
- **occupation**:
- **nationality**:
- **contribution_scope**:
- **representative_works**:
- **authority_sources**:
```

### institution

```markdown
## 核心内容

- **official_name**:
- **institution_type**:
- **location**:
- **active_period**:
- **parent_institution**:
- **collections**:
- **publishing_roles**:
```

### place

```markdown
## 核心内容

- **modern_name**:
- **historical_names**:
- **coordinates**:
- **spatial_scope**:
- **administrative_context**:
- **related_events**:
```

### work

```markdown
## 核心内容

- **title_original**:
- **creator**:
- **year**:
- **medium**:
- **format**:
- **collection**:
- **image_assets**:
- **visual_features**:
```

### publication

```markdown
## 核心内容

- **title_original**:
- **author**:
- **publication_year**:
- **publisher**:
- **doi**:
- **isbn**:
- **worldcat**:
- **archive_url**:
- **edition**:
```

### term

```markdown
## 定义

<术语定义、适用边界与本领域语境。>

## 核心内容

- **term_original**:
- **term_zh**:
- **definition**:
- **scope_note**:
- **broader_terms**:
- **narrower_terms**:
- **related_terms**:
- **academic_translation_status**:
```

### procedure

```markdown
## 描述

<说明这是可执行、可复用或可传授的操作性知识。>

## 核心内容

- **action_name**:
- **steps**:
- **inputs**:
- **outputs**:
- **constraints**:
- **example_works**:
- **historical_context**:
```

### event

```markdown
## 描述

<说明时间、地点、参与者与发生项边界。>

## 核心内容

- **date**:
- **location**:
- **participants**:
- **cause**:
- **result**:
- **associated_works**:
- **source_basis**:
```

### family

```markdown
## 描述

<说明亲缘群体边界、存续时期与本体系相关性。>

## 核心内容

- **family_name**:
- **origin**:
- **lineage_structure**:
- **membership_rule**:
- **period_active**:
- **region**:
- **social_status**:
- **estates_or_enterprises**:
- **representative_members**:
```

### political_entity

```markdown
## 描述

<说明政体类型、统治范围与主权来源。>

## 核心内容

- **polity_type**:
- **territorial_scope**:
- **sovereignty_source**:
- **powers**:
- **period_active**:
- **administrative_center**:
- **major_institutions**:
```

### civilization

```markdown
## 描述

<说明文明综合体的地理范围、时间跨度与国家阶段。>

## 核心内容

- **geographic_scope**:
- **time_span**:
- **state_formation**:
- **writing_and_religion**:
- **institutions**:
- **material_culture**:
- **neighboring_civilizations**:
- **transformation_or_decline**:
```

### culture

```markdown
## 描述

<说明文化形态的共享群体、分布范围与边界。>

## 核心内容

- **form_or_practice**:
- **tradition_or_movement**:
- **shared_group**:
- **distribution**:
- **period_active**:
- **carriers**:
- **relation_to_institutions**:
```

### building

```markdown
## 描述

<说明建造物类型、地点、建造年代与功能。>

## 核心内容

- **builder**:
- **construction_date**:
- **location**:
- **building_type**:
- **materials_and_structure**:
- **function**:
- **dimensions_and_layout**:
- **current_status**:
- **alterations**:
```

### archive

```markdown
## 描述

<说明档案组的文献形态、年代与收藏机构。>

## 核心内容

- **document_type**:
- **creator**:
- **date_range**:
- **holding_institution**:
- **reference_code**:
- **content_summary**:
- **original_condition**:
- **accessibility**:
- **digital_link**:
```

### idea

```markdown
## 定义

<说明观念的核心主张、构成术语与适用边界。>

## 核心内容

- **term_original**:
- **term_zh**:
- **core_claim**:
- **constitutive_terms**:
- **proposed_by**:
- **context**:
- **evolution**:
- **influence**:
- **criticism**:
```

## 四、易错清单

1. 禁止使用旧类型 concepts / techniques / cases（ideas 已恢复为正式类型）。
2. 禁止把 claim 写成 KU 正文。
3. 禁止把 structure node 写成 KU 正文。
4. 禁止将 `related` 当作正式关系证据。
5. 禁止因 Wikipedia / Wikidata 无结果删除或否定 KU。
6. 禁止输出中的解释性概括直接回填为 KU 事实。

