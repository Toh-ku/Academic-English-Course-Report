# ADR-0005：精简并规范论文小标题，消除碎片化、重复与空泛模板标题

- **状态**：`Accepted`
- **日期**：2026-12-30
- **决策人**：用户 / 论文作者
- **关联范围**：`src/main.md` 全文二级/三级标题层级与段落衔接

---

## 1. 背景与问题（Context）

审查 `src/main.md` 现行结构时发现，正文（不含参考文献不足 5,000 词）共包含 **23 个 `###` 三级小标题**，整体阅读体验碎片化、略显生硬，主要存在四个结构问题：

- **现状**：
  1. **过度碎切**：平均每个小标题仅管辖约 2 个短段，`Continuance Intention`、`Research Design`、`Pairwise Associations` 等多处小标题下仅含 1 个 3–4 句的短段，高频打断阅读节奏。
  2. **跨章标题撞车**：`Introduction` 的 4 个小标题与 `Literature Review` 的前 4 个小标题几乎一一对应，形成明显的重复感。
  3. **空泛与错位模板标题**：`Discussion` 中夹入空泛的 `Comparison With Previous Research`，不仅切断了相邻两个具体发现小节的逻辑流，还导致同一篇文献（Bansal et al., 2021）在相邻两节重复讨论；`Results` 中的 `Reported Levels of the Three Constructs` 措辞也较空泛。
  4. **同级语法不平行**：`Introduction` 中 `Using Generative AI to Understand Course Concepts`（动名词短语）与同级其余 3 个名词短语不平行，不符合 `docs/ref.md` 的格式规范。
- **触发原因 / 冲突点**：课程论文要求结构紧凑、去 AI 模板化、同级标题平行统一，且 `Introduction` 应遵循 CARS 漏斗模型顺畅推进；过碎、重复、空泛的小标题削弱了学术论证的连贯性。
- **关键约束**：调整标题结构时不得改动任何研究数据、统计口径、专业术语或文献引用，且须保持与 [ADR-0001](./0001-manual-final-formatting.md)–[ADR-0004](./0004-strict-apa7-citation-format.md) 完全一致。

## 2. 备选方案（Options Considered）

### 方案 A：维持现有 23 个三级小标题不变
- **优点**：无需调整段落衔接。
- **缺点 / 风险**：保留单段碎切、Intro/Lit Review 标题撞车、`Comparison With Previous Research` 逻辑断层及语法不平行问题，读感仍偏向提纲拼贴。

### 方案 B：大幅取消正文全部三级小标题，仅保留一级章节标题
- **优点**：形式最简洁，彻底消除小标题过多问题。
- **缺点 / 风险**：`Literature Review`、`Methods and Materials`、`Results` 与 `Discussion` 均包含多个清晰的功能与主题板块，完全取消小标题会降低可扫读性，也不利于满足 `docs/ref.md` 对文献综述按主题分节与方法按模块呈现的要求。

### 方案 C：按章节功能精简并重塑小标题，统一为平行名词短语（采纳）
- **优点**：去掉 `Introduction` 的冗余小标题以恢复 CARS 漏斗连贯性；合并单段过碎小节；取消空泛错位的 `Comparison With Previous Research` 并将文献对话自然融入具体发现主题；全文三级小标题统一为具体、平行的名词短语，显著提升论证流畅度与学术质感。
- **缺点 / 风险**：合并或删减标题后需微调少量段首过渡句，并复核所有文献引用与数字零遗漏。

## 3. 决策结果（Decision）

> **结论**：采用 **方案 C**。将全文 `###` 三级小标题从 23 个精简规范为 **16 个**，并在后续写作与修改中持续执行以下小标题规范。

具体执行准则：
1. **`Introduction` 不设三级小标题**：遵循英文实证论文惯例与 CARS 漏斗模型，以自然段推进从研究背景过渡到研究缺口与研究目的，消除与 `Literature Review` 的标题重复。
2. **避免单段碎切，按实质功能设节**：原则上三级小标题应管辖完整的论证模块或分析单元，不再为单个 3–4 句短段单独设题（如将 `Research Design` 与 `Participants and Sampling` 合并为 `Research Design and Participants`，将 `Results` 中的两两相关与间接关联分析合并为 `Pairwise and Indirect Associations`）。
3. **淘汰空泛与错位模板标题**：移除 `Comparison With Previous Research` 与 `Reported Levels of the Three Constructs` 等占位式标题；在 `Discussion` 中将前人文献对照直接融入具体发现小节（如 `Divergence Between Cognitive Trust and Information Verification`、`Role of Information Verification in Continuance Intention`），让标题传递明确论点而非孤立标签。
4. **同级标题语法平行统一**：全文所有三级小标题统一采用 **APA 7th 标题大写（Title Case）的名词短语**，不混用动名词短语与名词短语。
5. **与既有 ADR 协同**：标题中的专业术语严格遵从 [`docs/glossary.md`](../glossary.md)（[ADR-0003](./0003-enforce-glossary-terminology.md)），措辞简洁平实（[ADR-0002](./0002-concise-varied-academic-style.md)），Word 标题字号与视觉样式留待终稿人工排版（[ADR-0001](./0001-manual-final-formatting.md)）。

## 4. 影响与后续动作（Consequences）

- **正面影响**：
  - 彻底消除小标题过碎、前后章撞车及 `Discussion` 论证断层，提升全文阅读流畅度与去 AI 痕迹水平。
  - 满足 `docs/ref.md` 对同级标题平行结构、CARS 漏斗引言及主题式文献综述的规范要求。
- **负面影响 / 权衡**：
  - 后续增补正文内容时，须克制随意新增三级小标题的冲动，仅在确有独立多段模块时按名词短语规范增设。
- **待办事项**：
  - [x] 按本决策重构 `src/main.md` 的三级小标题（23 个精简至 16 个），并理顺段落衔接与 `Discussion` 文献对话整合。
  - [x] 核验修改后的正文引用双向一致性、术语规范及数据数值完全无变动。

## 5. 参考资料（References）

- 论文主稿：[src/main.md](../../src/main.md)
- 课程论文规范：[ref.md](../ref.md)（第二节标题层级、第三节 CARS 与章节结构）
- 全文统一术语表：[glossary.md](../glossary.md)
- 相关决策：[ADR-0002 语言风格](./0002-concise-varied-academic-style.md)、[ADR-0003 术语锁定](./0003-enforce-glossary-terminology.md)
