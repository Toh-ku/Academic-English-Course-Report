# 《中式英语之鉴》核心写作与润色指南

> **资料来源**：提炼自琼·平卡姆（Joan Pinkham）《中式英语之鉴》（*The Translator's Guide to Chinglish*）核心要点。  
> **核心主旨**：**精简表达、动词优先、结构清晰、逻辑明确**，消除因汉语表达习惯带入英文的词汇冗余与句法失衡。  
> **项目协作边界**：本文档作为英文语言润色参考，与 [ADR-0002](./adr/0002-concise-varied-academic-style.md)（简明精炼且句式有变化）协同使用；涉及核心构念与专业术语时，仍须严格锁定 [`docs/glossary.md`](./glossary.md)（见 [ADR-0003](./adr/0003-enforce-glossary-terminology.md)），不可为避免重复而随意替换核心术语。

---

## 一、删去不必要的词语（Unnecessary Words）

### 1. 不必要的名词与动词（Unnecessary Nouns and Verbs）
中文常使用“虚义动词 + 抽象名词”结构，直译为英文会造成拖沓。**原则：直接寻找精准的实义动词替代冗余搭配。**

| 冗余类型 | 中式表达 | 精简改写 |
| :--- | :--- | :--- |
| 虚义动词 + 名词 | `bring a change to ...` | `change ...` |
| 虚义动词 + 虚义名词 + 实义词 | `use the way of cheating / loving` | `cheat` / `love`（直接用实义动词） |

### 2. 不必要的修饰词（Unnecessary Modifiers）

| 类别 | 典型问题 | 示例与改写 |
| :--- | :--- | :--- |
| **冗余修饰词** | 修饰词的含义已包含在中心词、时态或复数形式中 | `economically developed` → `developed`；`now he is working` → `he is working`；`various projects`（无须强调多样时）→ `projects`；`imports of foreign goods` → `imports` |
| **自证修饰词** | 上下文已不言自明的限定词 | 语境明确指代本国时，`China's national ...` → `national ...` |
| **无效增强词** | 增强词 + 弱动词（应换强动词）；增强词 + 强动词（画蛇添足）；语义重复修饰 | `firmly believe` → `be convinced`；`totally abolished` → `abolished`；`actively promote` / `effective control` / `actual facts` → `promote` / `control` / `facts` |
| **削弱语气的修饰词** | 副词反而冲淡原词力度，或用冗长副词表达可能性 | `quite huge` / `fairly significant` → `huge` / `significant`；`perhaps` / `maybe` / `possibly` → `may` |
| **陈词滥调与高频词** | 反复堆砌 `very`、`fully`、`beautiful` 等常见修饰词导致语义钝化 | 删去空泛程度副词，或换用更具体、贴合语境的实义表达 |

### 3. 冗余的双并列词（Redundant Twins）
中文偏爱四字格或近义双词并列，直译进英文易显重复，可分为三类：
1. **同义并列**：如 `a major and important thing` → **删去其一**。
2. **包含/推导并列**：如 `a wise and sensible man` → **删去被包含项**。
3. **一具体一泛化**：如 `advances and developments` → **换用更精确的词**（如 `progress`），或为两者补足具体修饰语，说明各自所指。

### 4. 同义反复（Saying the Same Thing Twice）
- **单纯同义重复（Simple restatement）**：同一意思换词说两遍。
- **自证推导重复（Self-evident restatement）**：后半句只是前半句的自然推论，如 `allow me to make profits so I can increase financial capacity`。
- **正反话（Mirror-image statement）**：正面说完再从反面重说一遍，如 `pay attention to ... and not neglect it`。
- **修改方法**：回归本意，直接删去冗余部分（尤其是正反话）或重构句式；仅在正式声明中确需修辞强调时谨慎保留。

### 5. 重复提及同一事物（Repeated References to the Same Thing）
在保持指代清晰的前提下，避免在同一句群中机械重复相同的普通词组：
- **动词替换**：用 `do so`、`do the same`、`do likewise`、`do this` 替代重复动作。
- **名词精简**：
  1. 省去已知修饰词，保留核心名词（如前文已提 `the People's Congress`，后文用 `the Congress`）。
  2. 用上位或概括名词回指（如前文列举多项，后文用 `these matters` / `the two`）。
  3. 使用合适代词（`they`、`this`、`ones`）。
  4. 规范使用已定义的首字母缩写（遵循首次全称加括号缩写原则）。
- *学术写作提醒*：以上仅适用于一般指代；论文核心研究构念须按 [`docs/glossary.md`](./glossary.md) 全程保持单一术语。

---

## 二、优化句子结构（Sentence Structure）

### 6. 避免名词泛滥（The Noun Plague）
汉语偏向静态名词结构，地道英文更偏向动态动词表达。遇到抽象名词密集堆砌时，可从四个方向改写：
1. **名词转动词**：如将 `behavior` 类抽象名词改回 `behave ...`。
2. **名词转动名词（`-ing`）**：如 `economic revitalization` → `revitalizing the economy`。
3. **名词转形容词或副词**：如 `against blindness` → `acting blindly`；`correctness` → `be correct` 引出从句。
4. **拆解长名词串**：双词复合名词（如 `income tax`、`street corner`）通常自然；若三个及以上名词连用导致理解困难，可用介词短语拆开（如 `social policy decisions` → `decisions on social policy`）或合理使用连字符明确修饰关系。

### 7. 代词与先行词（Pronouns and Antecedents）
使用任何代词时，其先行词（antecedent）必须同时满足四项条件：
1. **明确出现（Explicitly stated）**：不能指代仅靠读者脑补的隐含概念。
2. **无歧义（Unambiguous）**：句中不能存在多个语义上都说得通的候选指代对象。
3. **位置邻近（Nearby）**：与代词距离足够近，避免中间穿插干扰名词。
4. **语法一致（Grammatical agreement）**：在单复数、人称与格上与代词严格一致。

### 8. 短语与从句的语序排布（Placement of Phrases and Clauses）
语序直接影响两项核心信息：
- **逻辑顺序（Logic）**：按事件先后、因果或条件顺序排列成分（如先发生的动作在前、后发生的在后，避免倒置导致逻辑混乱）。
- **信息重心（Emphasis）**：英语句末通常承载强调焦点（如 `A did this while B did that` 的重心往往落在 `B` 上）。调整重心时，可结合换词、主从互换或精简从句实现。

### 9. 消除垂悬修饰语（Dangling Modifiers）
分词短语、动名词短语、不定式、介词短语及独立形容词置于句首或句中时，若与主句主语不匹配，就会产生无明确修饰对象的“垂悬修饰”。两种修复方式：
1. **对准主语**：找出短语真正修饰的对象，将其改为主句主语。
2. **改为完整从句**：用 `since`、`if`、`when`、`which` 等引导独立从句，显式写出动作执行者。

### 10. 保持平行结构（Parallel Structure）
以下四类结构必须做到**语法形式一致、逻辑层级对等**：
1. **并列连词**：`and`、`but`、`so`、`yet` 连接的成分。
2. **关联连词**：`either ... or`、`not ... but`、`both ... and` 等。
3. **列举与各级标题**：同类条目与同级小标题须统一短语结构（如全用名词短语，见 [ADR-0005](./adr/0005-concise-informative-subheadings.md)）。
4. **比较结构**：`like`、`the same as`、`different from` 前后须为同类可比对象。

### 11. 准确使用逻辑连接词（Logical Connectives）
- **补足隐含逻辑**：句间若存在明确的递进、转折或因果关系，应选用恰当连接词显性标出，避免仅靠逗号堆砌松散分句：
  - **递进（Addition）**：`and`、`also`、`moreover`、`besides`、`furthermore`（注意节制，避免滥用制造虚假连贯）。
  - **转折（Contrast）**：`but`、`yet`、`although`、`however`、`in spite of`。
  - **因果（Cause / Effect）**：`because`、`since`、`so that`、`therefore`。
- **慎用多义词 `while` 与 `with`**：`while`（时间/对比/让步）与 `with`（伴随/原因/条件/方式）语义宽泛，极易造成逻辑模糊；出现歧义时，应替换为更精确的连词，或直接拆分为两个独立句子。

---

## 三、英文润色快速自查清单

- [ ] **去虚词**：是否能用单个精准实义动词替代“虚义动词 + 抽象名词”结构？
- [ ] **去冗余**：是否删掉了逻辑重复的修饰词、无效增强词、冗余双并列词与正反话？
- [ ] **减名词**：长句中是否堆砌了过多抽象名词或三词以上连串名词，能否转为动词、动名词或介词短语？
- [ ] **查指代**：每个 `it` / `this` / `they` / `which` 的先行词是否明确、邻近、无歧义且语法一致？
- [ ] **查修饰与语序**：句首分词/介词短语是否与主句主语匹配？语序是否顺应逻辑先后与信息重心？
- [ ] **查平行与逻辑**：并列项、比较项及同级标题是否语法平行？`while` 和 `with` 是否存在逻辑歧义？
