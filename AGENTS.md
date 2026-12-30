# AGENTS.md — AI 协作与论文修改指南

本文件规定 AI 助手在本工作区（研究生学术英语课程论文项目）中的工作流程、前置阅读要求与核心约束。

---

## 1. 工作区结构

- `src/main.md`：英文课程论文主稿（唯一正文源文件；日常 AI 操作仅针对此文件）。
- `src/main_zh.md`：中文对照附属稿（不作为日常维护对象，仅在最终提交前由 `src/main.md` 翻译生成）。
- `src/images/`：论文配图（`figure1.png`–`figure3.png`）。
- `docs/adr/`：决策文档记录目录（Architecture / Academic Decision Records）。
  - `docs/adr/README.md`：ADR 索引、编号与状态规范。
  - `docs/adr/0000-template.md`：新增 ADR 的标准模板。
- `docs/glossary.md`：全文统一术语表（单一术语权威标准）。
- `docs/ref.md`：学术英语课程论文规范与交稿自查手册（整理自四次助教课要求：字数、结构、方法、APA 与去 AI 痕迹规范）。

---

## 2. 处理前强制阅读要求（Mandatory Pre-Flight）

在对 `src/main.md` 或任何项目文档执行**分析、改写、扩写、润色或审查之前**，AI **必须先完成以下阅读步骤**：

1. **必须先阅读 ADR 决策文档**：
   - 先读 [`docs/adr/README.md`](./docs/adr/README.md) 查看所有决策索引。
   - 逐一阅读所有状态为 **`Accepted`** 的 ADR 文档（`docs/adr/0001-*.md` 及后续新增记录），明确当前生效的硬性边界与协作约定。
   - 若本次任务与某条 `Accepted` ADR 存在冲突，**不得静默违背**；必须先向用户指出冲突的 ADR 编号，并在用户确认后按规范新建 ADR 替代旧决策（将旧 ADR 标记为 `Superseded by ADR-YYYY`）。
2. **阅读统一术语表**：
   - 修改或评审正文前，阅读 [`docs/glossary.md`](./docs/glossary.md)，确保所有专业术语、统计口径、非因果措辞及符号格式完全一致。
3. **按需对照课程规范**：
   - 涉及章节结构、字数控制、研究方法、文献数量或去 AI 痕迹审查时，阅读 [`docs/ref.md`](./docs/ref.md)。

---

## 3. 写作、修改与决策维护规范

### 3.1 学术诚信与数据红线
- 严禁编造、臆测或擅自修改任何样本量、统计值、置信区间、*p* 值、文献作者、年份或 DOI。
- 横截面问卷设计严禁使用因果越界词（`cause`、`lead to`、`determine`、`prove` 等），统一使用 `association` / `associated with` / `indirect association`。
- 正文叙述须与表格及 `src/images/` 图表中的数值保持完全一致。

### 3.2 ADR 维护规则
- 当用户提出新的长期约束、写作风格要求、方法口径调整或协作边界变更时，复制 [`docs/adr/0000-template.md`](./docs/adr/0000-template.md) 在 `docs/adr/` 下按四位序号新增决策文件，并**仅在 [`docs/adr/README.md`](./docs/adr/README.md) 维护索引表**（不在 `AGENTS.md` 或 `README.md` 重复同步 ADR 列表）。
- 已确认的 ADR 遵循不可变原则；变更旧决策时新建 ADR 并将旧文档状态改为 `Superseded by ADR-YYYY`。

### 3.3 修改 `src/main.md` 后的自查清单
- [ ] 是否严格遵守所有 `Accepted` ADR（尤其是不越权排版、不滥用复杂词、不出现单一句式堆砌）？
- [ ] 所有专业术语、拼写（美式英语）、标点（半角、en dash、真负号、禁用长破折号 `—`）与统计符号是否完全符合 `docs/glossary.md`？
- [ ] 文内引用与文末 `References` 是否符合 APA 7th 且双向一一对应？
- [ ] 是否清除了常见 AI 套话、空泛修饰及无意义总结句？
- [ ] 正文字数（不含参考文献）是否维持在课程规范区间（3,500–7,000 词，最优 5,000 词以内）？
