# ADR-0007：依据 `docs/chinglish-guide.md` 的原则对英文正文进行去中式英语润色

- **状态**：`Accepted`
- **日期**：2026-12-30
- **决策人**：用户 / 论文作者
- **关联范围**：`src/main.md` 全文英文语言润色及后续修改流程、`docs/chinglish-guide.md`

---

## 1. 背景与问题（Context）

项目已确立论文宏观语言基线（[ADR-0002](./0002-concise-varied-academic-style.md)）与术语锁定规则（[ADR-0003](./0003-enforce-glossary-terminology.md)），并整理完成基于《中式英语之鉴》（*The Translator's Guide to Chinglish*）的精简写作与润色指南 [`docs/chinglish-guide.md`](../chinglish-guide.md)：

- **现状**：`src/main.md` 作为中国研究生撰写的英文实证论文草稿，在宏观结构与术语规范逐步收敛后，仍可能在词句层面残留中式英语表达习惯（如虚义动词加抽象名词、冗余修饰词与双并列词、抽象名词堆砌、垂悬修饰语、代词先行词不够明确或 `while`/`with` 逻辑模糊等）。
- **触发原因 / 冲突点**：仅凭泛化的“润色得更地道”指令，AI 或人工改稿缺乏稳定可复核的语言检查抓手，容易在“过度改写偏离原意”与“只做表面换词未根除中式结构”之间摇摆；同时，去重复技巧若不界定边界，可能与 [ADR-0003](./0003-enforce-glossary-terminology.md) 的核心术语锁定产生冲突。
- **关键约束**：润色仅作用于英文主稿 `src/main.md`（[ADR-0006](./0006-english-source-chinese-companion.md)）；严禁改动任何数据、统计值、APA 7th 引用及非因果表述红线；正文字数保持在 3,500–7,000 词（最优 5,000 词以内）。

## 2. 备选方案（Options Considered）

### 方案 A：维持现状，仅依据通用学术润色直觉修改
- **优点**：无需对照特定清单逐项检查，操作自由度高。
- **缺点 / 风险**：修改标准不透明，难以系统识别名词泛滥、冗余修饰、语序重心失衡与 `while`/`with` 歧义等典型中式英语问题，多轮润色质量不稳定。

### 方案 B：将 `docs/chinglish-guide.md` 作为英文正文润色的显式操作准则，并与既有 ADR 协同约束（采纳）
- **优点**：为词汇精简与句法优化提供可核查、可复用的 11 项具体标准与自查清单；与 [ADR-0002](./0002-concise-varied-academic-style.md) 高度契合，能在不堆砌生僻词的前提下显著提升英文地道度与可读性；明确划清与术语锁定的边界，避免误改核心构念。
- **缺点 / 风险**：润色时需逐段核对词句结构与逻辑衔接，投入略高于表层语法检查；且需注意在精简句子的同时维持句式变化，避免落入单调短句。

## 3. 决策结果（Decision）

> **结论**：采用 **方案 B**。后续对 [`src/main.md`](../../src/main.md) 的英文润色与改写，均以 [`docs/chinglish-guide.md`](../chinglish-guide.md) 为明确操作指南，系统排查并修正中式英语问题。

具体执行规则与协同边界：
1. **词汇去冗余**：优先用精准实义动词替代“虚义动词 + 抽象名词”结构；清除冗余修饰词、无效增强词、冗余双并列词与正反同义反复。
2. **句法去中式化**：压减抽象名词堆砌与过长名词串（适度转为动词、动名词、形容词/副词或介词短语）；核查代词先行词（明确、无歧义、邻近、语法一致）、垂悬修饰语、逻辑语序与信息重心、平行结构，并消除 `while` / `with` 导致的逻辑模糊。
3. **与既有 ADR 的优先级与协同**：
   - **术语锁定优先（[ADR-0003](./0003-enforce-glossary-terminology.md)）**：`docs/chinglish-guide.md` 中“避免重复提及的替换方法”仅适用于普通动词与一般指代，核心构念、工具对象、统计术语与非因果措辞一律严格锁定 [`docs/glossary.md`](../glossary.md)，严禁同义替换。
   - **兼顾节奏变化（[ADR-0002](./0002-concise-varied-academic-style.md)）**：精简表达时不将全段一律切碎为同构短句，保持自然的长短句搭配与段落推进。
   - **内容与规范零破坏**：润色不修改任何实证数值、统计口径、APA 7th 引用（[ADR-0004](./0004-strict-apa7-citation-format.md)）、小标题结构（[ADR-0005](./0005-concise-informative-subheadings.md)）及不涉及 `src/main_zh.md`（[ADR-0006](./0006-english-source-chinese-companion.md)）。

## 4. 影响与后续动作（Consequences）

- **正面影响**：
  - 为后续英文润色提供统一、可逐项核验的标准，降低中式表达与 AI 冗余腔。
  - 进一步压缩无效词数，有助于正文字数稳妥维持在 5,000 词以内的最优区间。
- **负面影响 / 权衡**：
  - 润色后需额外复核术语一致性、句式多样性和统计/引用零改动。
- **待办事项**：
  - [x] 依据 `docs/chinglish-guide.md` 对 `src/main.md` 开展一轮系统的去中式英语润色与自查。
  - [ ] 后续任何新增或改写英文段落时，同步遵循 `docs/chinglish-guide.md` 中的快速自查清单。

## 5. 参考资料（References）

- 《中式英语之鉴》核心指南：[chinglish-guide.md](../chinglish-guide.md)
- 论文主稿：[src/main.md](../../src/main.md)
- 全文统一术语表：[glossary.md](../glossary.md)
- 相关决策：[ADR-0002 语言风格](./0002-concise-varied-academic-style.md)、[ADR-0003 术语锁定](./0003-enforce-glossary-terminology.md)、[ADR-0005 标题规范](./0005-concise-informative-subheadings.md)、[ADR-0006 唯一英文主稿](./0006-english-source-chinese-companion.md)
