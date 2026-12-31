# 全文统一术语表（Paper-Wide Terminology Glossary）

> **定位**：本文档为 [src/main.md](../src/main.md) 的**单一术语权威标准（Single Source of Truth）**，以概念清晰、全文唯一为准则；若 [src/main.md](../src/main.md) 现状与本表冲突，**以本表为准**并按文末对照表统一回改正文。  
> **基本原则**：核心构念与关键实体全程锁定单一英文术语（概念一致优先于词汇多样）；用词平实精炼（遵循 [ADR-0002](./adr/0002-concise-varied-academic-style.md)）；全文采用**美式英语**与 **APA 第七版**符号规范。

---

## 一、核心构念（严格锁定，禁止同义替换）

| 标准术语 | 中文释义 | 唯一允许的派生 / 图表简称 | 禁用变体 | 界定边界 |
| :--- | :--- | :--- | :--- | :--- |
| `cognitive trust` | 认知信任 | 图表标签可用 `trust`（*Note.* 须注明指 `cognitive trust`） | `perceived trust`, `general trust`, `trustworthiness`, `emotional trust` | 对单一课程主力 AI（`main AI`）在解释课程概念上的能力与可靠性判断（4 题，1–5 同意度） |
| `information verification` | 信息核验 | 强调频率评分时用 `verification frequency`；图表标签可用 `verification`（*Note.* 须注明指 `information verification`） | `fact-checking`, `validation`, `information checking`（作构念名） | 接受 AI 解释前对照独立来源核查的行为（4 题，1–5 频率）；不含向同一或另一 AI 追问 |
| `continuance intention` | 持续使用意愿 | 图表标签可用 `intention`（*Note.* 须注明指 `continuance intention`） | `continued use intention`, `retention intention`, `adoption intention`, `usage intention` | 初次使用后继续使用同一 AI 学习课程概念的计划（5 题，1–5 同意度）；须与初期采纳 `adoption` 区分 |

---

## 二、工具、人群、来源与理论术语

| 类别 | 标准术语 | 中文释义 | 规范用法与禁用变体 |
| :--- | :--- | :--- | :--- |
| **技术总称** | `generative artificial intelligence (AI)` | 生成式人工智能 | 摘要与正文首次出现均写全称，后文统一用 `generative AI` 或 `AI`；禁用 `GenAI`, `GAI`, `A.I.` |
| **锚定工具** | `main AI` | 主力 AI | 统一指学生在所选课程中最常用的 AI（如 `each student’s main AI`、`their main AI`）；禁用 `primary AI tool`, `primary tool`, `main AI tool`, `main tool`, `AI products` |
| **工具泛称** | `AI` / `generative AI` | AI / 生成式 AI | 正文统一收窄为 `AI` 或 `generative AI`（作主语时用单数谓语，如 `Generative AI lets...`）；禁用 `AI tool`, `AI tools`, `generative AI chatbot`, `chatbot`, `chatbots`；具体产品名严格按官方拼写 `ChatGPT` |
| **AI 输出** | `AI explanations` | AI 解释 | 核心评价对象统一用 `AI explanations`（强调来源时用 `AI-generated explanations`）；仅指具体可证伪论断时用 `claims`；减少与 `answers`, `replies`, `outputs` 无故混用 |
| **核验来源** | `independent sources` | 独立来源 | 统一总称（指证据本身时用 `independent evidence`）；具体举例用 `textbooks`, `lecture notes`, `instructor materials`；淘汰 `independent external sources`, `external materials`, `outside evidence` |
| **研究人群** | `computer science and related-program students` | 计算机科学及相关专业学生 | 专业范围称 `computer science and related programs`（Methods 明确含 software engineering, artificial intelligence, cybersecurity）；仅在转述原文献时沿用 `computing students`；禁用 `CS majors`, `IT students` |
| **学习对象** | `course concepts` | 课程概念 | 统一指特定课程中借助 AI 理解的学科概念；课程语境称 `selected course` |
| **理论框架** | `expectation-confirmation model` | 期望确认模型 | 对应 Bhattacherjee (2001)，全文统一用 `model`（禁用 `expectation-confirmation framework` 混用） |
| **相关概念** | `trust calibration` / `overreliance` / `perceived credibility` / `cognitive forcing prompts` | 信任校准 / 过度依赖 / 感知可信度 / 认知强制提示 | `overreliance` 一律无连字符；引用 Buçinca et al. (2021) 原机制称 `cognitive forcing functions`，教学设计场景称 `cognitive forcing prompts` |

---

## 三、方法、统计与非因果表述规范

### 1. 研究设计与分析口径

| 标准术语 | 中文释义 | 统一口径 / 格式 |
| :--- | :--- | :--- |
| `cross-sectional online survey` | 横截面在线问卷调查 | 平台首次写 `Wenjuanxing (问卷星)`；抽样写 `convenience and snowball sampling` |
| `submissions` / `analytic sample` | 回收份数 / 最终分析样本 | 统一口径：`170` `submissions`，剔除 `19` 份，最终 `analytic sample` 为 `151`（保留率 `88.8%`）；不再混用 `submitted questionnaires` / `questionnaires returned` |
| `pilot` | 预测试 | 中文措辞评审 `8` 人；完整 `pilot` `17` 人（`pilot responses` 不纳入 `main analysis`） |
| `scale scores` | 量表得分 | 首次说明为各构念题项均值后，全文统一称 `scale scores`（不再混用 `composite scale scores` / `scale means`） |
| `five-point Likert scale` | 五点李克特量表 | 同意度：`1 (strongly disagree)` to `5 (strongly agree)`；频率：`1 (never)` to `5 (always)` |
| `Kaiser–Meyer–Olkin (KMO) measure of sampling adequacy` | KMO 抽样适切性检验 | 首次写全称加括号缩写，后文一律用 `KMO`（不再重复展开或换称 `KMO index`） |
| `corrected item–total correlation` / `Cronbach’s alpha` | 校正项总相关 / 克隆巴赫 α | 连字符用 en dash `–`；符号用正体 `α` |
| `Bartlett’s test of sphericity` / `parallel analysis` / `principal axis factoring with promax rotation` | 巴特利特检验 / 平行分析 / 主轴因子法（Promax 旋转） | 卡方正体 `χ²`；平行分析 `1,000 permutations` |
| `Spearman rank correlation` | 斯皮尔曼等级相关 | 符号正体 `ρ`；`5,000 bootstrap resamples`，`percentile 95% CI` |
| `simple mediation model` | 简单中介模型 | `PROCESS Model 4 in SPSS 26`，`ordinary least squares (OLS) regression`，报告 `unstandardized regression coefficients` 与 `bias-corrected 95% CI`（`5,000 bootstrap resamples`）；禁用 `bootstrap mediation model` 混称 |

### 2. 非因果措辞红线（横截面设计强制约束）

| 必须使用 | 严禁用于本研究结果 |
| :--- | :--- |
| `association`, `associated with`, `correlated with` | `cause`, `causal effect`, `lead to`, `determine`, `prove` |
| `indirect association` (`ab`), `direct association` (`c′`), `total association` (`c`) | `mediates`（作因果结论）, `causal mediation`, `temporal mediation`, `indirect effect` |
| `suggest`, `indicate`, `corresponded to` | `confirm definitively`, `demonstrate that X causes Y` |

---

## 四、拼写、标点与 APA 符号规则

1. **美式英语统一**：全程用美式拼写（`analyze`, `behavior`, `personalized`, `operationalized`, `generalizability`, `summarizes`, `overreliance`），禁止混入英式拼写。
2. **标点与破折号**：全英文半角标点；数值区间与并列词用 en dash `–`（`3.13–4.50`, `Trust–verification`, `item–total`）；负数用真负号 `−`（`−.026`）；正文禁用长破折号 `—`。
3. **斜体与前导零**：拉丁统计符号斜体（*N*, *M*, *SD*, *Mdn*, *SE*, *p*, *r*, *a*, *b*, *c*, *c′*, *ab*），希腊字母与缩写正体（α, ρ, χ², CI, Q1, Q3, KMO, OLS）；绝对值不可能超过 1 的统计量不写前导零（`.535`, `< .001`），可超过 1 的数值保留前导零（`0.111`, `0.559`）。
4. **缩写规则**：正文首次出现写全称加括号缩写（如 `confidence interval (CI)`），后文直接使用缩写；图表 *Note.* 可独立展开以保证自明。

---

## 五、`src/main.md` 术语一致性同步记录（已对照本表完成修订）

以下为对照本表排查出的 [src/main.md](../src/main.md) 历史混用点，均已按 [ADR-0003](./adr/0003-enforce-glossary-terminology.md) 统一回改完毕：

| 序号 | 原 `src/main.md` 混用写法 | 已统一为标准术语 | 涉及位置 | 状态 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `primary AI tool` / `primary tool` / `main AI tool` / `main tool` / `AI tool(s)` / `chatbot(s)` / `AI products` | 统一收窄为 `main AI`（锚定对象）与 `AI` / `generative AI`（泛称） | Abstract、Intro、Lit Review、RQ1、Methods、Results、Discussion、Limitations、Conclusion | ✅ 已同步 |
| 2 | 标题 `Verification`；RQ2/RQ3 与 Table 4 注释混用 `information verification` / `verification frequency` | 构念名统一为 `information verification`（标题改为 `Information Verification`）；仅在指频率分数时用 `verification frequency`，Table 4 注释与表内口径一致 | Title、RQ2–RQ3、Figure 1、Results/Discussion 小标题、Table 4 Note | ✅ 已同步 |
| 3 | `independent external sources` / `outside evidence` / `external materials` / `external evidence` | 统一为 `independent sources`（或 `independent evidence`） | Lit Review、Methods、Discussion、Limitations | ✅ 已同步 |
| 4 | `expectation-confirmation framework` 与 `expectation-confirmation model` 混用 | 统一为 `expectation-confirmation model` | Intro | ✅ 已同步 |
| 5 | `bootstrap mediation model` 与 `simple mediation model` 混用；Abstract 使用 `mediates` | 模型名统一为 `simple mediation model`；Abstract 收紧为测试 `indirect association` | Abstract | ✅ 已同步 |
| 6 | `Kaiser–Meyer–Olkin (KMO) index` 后在 Results 再次展开为 `Kaiser–Meyer–Olkin measure of sampling adequacy` | Methods 首次用 `Kaiser–Meyer–Olkin (KMO) measure of sampling adequacy`，Results 直接用 `KMO` | Methods、Results | ✅ 已同步 |
| 7 | `170 submissions` / `170 submitted questionnaires` / `170 questionnaires returned` | 统一为 `170 submissions` | Figure 2 Note、Results | ✅ 已同步 |
| 8 | `composite scale scores` / `scale means` / `scale scores` 混用 | 首次说明均值计算方式后，统一为 `scale scores` | Methods | ✅ 已同步 |
| 9 | `computer science and closely related programs` / `computing courses`（指本研究课程时） | 本研究统一用 `computer science and related programs` / `computer science and related-program students`（仅转述前人文献时保留 `computing students`） | Intro、Methods、Conclusion | ✅ 已同步 |
| 10 | `AI explanations` 与 `answers` / `replies` / `outputs` 交替出现 | 统一以 `AI explanations` 为主，具体论断用 `claims` | Intro、Lit Review、Methods、Discussion、Conclusion | ✅ 已同步 |
