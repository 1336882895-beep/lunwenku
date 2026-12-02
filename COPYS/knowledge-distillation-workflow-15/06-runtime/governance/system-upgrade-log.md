# 系统升级记录

## 工作流复刻初始化

- 原工作流按字节复刻，来源及哈希见 workflow-copy-manifest.json。
- 新增空数据目录与复用说明，不复制源项目知识和历史验收结果。
- 未执行新领域语义适配，未初始化 Git，未启用或验证客户端 Hook。
- 复制与回归验证结果见交付文件夹的 validation-report.json。
- 新项目正式运行后在本文件追加其自身升级记录。

## v5.4.0 — KU 类型体系扩展到 15 类

- 日期：2026-12-02
- 目标：按《知识蒸馏系统搭建手册》第四章，将 Knowledge Unit 从 8 类扩展为 15 类。
- 新增类型：`family`、`political_entity`、`civilization`、`culture`、`building`、`archive`、`idea`。
- 恢复类型：`idea` 由废弃类型恢复为正式类型；`concepts` / `techniques` / `cases` 继续废弃。
- 新目录：`04-knowledge/units/{families,political-entities,civilizations,cultures,buildings,archives,ideas}/`。
- 同步范围：`01-domain/`、ingest / verify / build-hierarchy / knowledge-graph 规则、41 个脚本中的类型常量与目录扫描、图谱生成器与主入口、回归测试、迁移映射。
- 未改动：`02-sources/` 与 `04-knowledge/` 业务数据仍为空；未做设计史领域适配；未初始化 Git；未启用客户端 Hook。
- 验收：`portable/run_tests.py` 250 passed、16 subtests；`portable/verify_copy.py .` 通过（241 文件）；`audit_rule_drift.py` 无 taxonomy drift；`audit_repo.py --summary` 显示 15 类。
- 完整性：已重建 `workflow-copy-manifest.json`（152 个 exact source copy、89 个 generated/modified），原 `SHA256SUMS.txt` 仍指旧 ZIP，不适用本工作副本。
