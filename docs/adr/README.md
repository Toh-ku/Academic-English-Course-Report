# 决策文档记录（ADR Index）

本目录用于记录项目/论文推进过程中的关键决策（Architecture / Academic Decision Records），确保每一次重要改动都有据可查、避免反复推翻。

## 命名与编写规范

1. **文件命名**：`NNNN-简短标题.md`（四位递增编号，如 `0001-survey-exclusion-criteria.md` 或 `0001-统计方法选择.md`）。
2. **新增流程**：复制 [`0000-template.md`](./0000-template.md)，按顺序编号填写，并在下方索引表登记。
3. **不可变原则**：已确认（`Accepted`）的 ADR 不直接覆盖原结论；若后续推翻或变更，请新建一条 ADR，并将旧 ADR 状态更新为 `Superseded by ADR-YYYY`。

## 状态说明

| 状态 | 含义 |
| --- | --- |
| `Proposed` | 提议中，待确认 |
| `Accepted` | 已采纳并生效 |
| `Deprecated` | 已废弃（场景不再适用） |
| `Superseded` | 已被新决策替代（需注明新 ADR 编号） |

## 决策索引

| 编号 | 标题 | 状态 | 日期 | 关联范围 |
| --- | --- | --- | --- | --- |
| `0000` | [ADR 模板](./0000-template.md) | Template | 2026-12-30 | 全局 |
| `0001` | [终稿排版不交由 AI 处理，统一由人工在最后阶段完成](./0001-manual-final-formatting.md) | `Accepted` | 2026-12-30 | `src/main.md` / 终稿排版 |
| `0002` | [论文语言保持简单精炼，同时避免句式与段落结构单一化](./0002-concise-varied-academic-style.md) | `Accepted` | 2026-12-30 | `src/main.md` / 语言风格 |
| `0003` | [论文专业术语严格遵从 `docs/glossary.md` 单一标准](./0003-enforce-glossary-terminology.md) | `Accepted` | 2026-12-30 | `src/main.md` / `docs/glossary.md` |
| `0004` | [文章严格遵守 APA 第七版（APA 7th）引用与参考文献格式](./0004-strict-apa7-citation-format.md) | `Accepted` | 2026-12-30 | `src/main.md` / 引用与参考文献 |
| `0005` | [精简并规范论文小标题，消除碎片化、重复与空泛模板标题](./0005-concise-informative-subheadings.md) | `Accepted` | 2026-12-30 | `src/main.md` / 标题层级与结构 |
| `0006` | [以 `src/main.md` 为唯一英文主稿，仅在最终提交前翻译生成中文附属稿 `src/main_zh.md`](./0006-english-source-chinese-companion.md) | `Accepted` | 2026-12-30 | `src/main.md` / `src/main_zh.md` |
| `0007` | [依据 `docs/chinglish-guide.md` 的原则对英文正文进行去中式英语润色](./0007-polish-by-chinglish-guide.md) | `Accepted` | 2026-12-30 | `src/main.md` / `docs/chinglish-guide.md` |
