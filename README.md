# Academic English Course Report

研究生学术英语课程论文协作仓库，用于维护英文课程论文正文、图表及配套写作规范。

## 论文简介

- **题目**：*Cognitive Trust, Information Verification, and Continuance Intention Among Computer Science Students Using Generative AI to Learn Course Concepts*
- **作者**：Zhenxuan Fei, Jiyuan Cui, Tongxun Hu, Luyang Zhang, Sicheng Song, Xurui Ren, and Ce Wang
- **内容概述**：基于一所高校 151 名计算机科学及相关专业学生的横截面在线问卷数据，锚定学生在所选课程中的主力 AI 工具，通过描述统计、Spearman 等级相关与简单中介模型，考察认知信任（cognitive trust）、信息核验（information verification）与持续使用意愿（continuance intention）之间的关联。

## 目录结构

```text
.
├── src/
│   ├── main.md          # 英文课程论文主稿（唯一正文源文件）
│   └── images/          # 论文配图（figure1.png–figure3.png）
├── docs/
│   ├── glossary.md      # 全文统一术语表与统计/符号规范
│   ├── ref.md           # 课程论文要求、排版规范与交稿自查手册
│   └── adr/             # 写作与协作决策记录（ADR-0001–0004）
├── AGENTS.md            # AI 协作流程与修改前强制约束
└── README.md            # 项目说明
```

## 写作与协作规范

本项目通过 [docs/adr/README.md](./docs/adr/README.md) 记录已生效的核心约定：

- **分工边界（[ADR-0001](./docs/adr/0001-manual-final-formatting.md)）**：Markdown 阶段专注内容、论证与文本级规范；Word/PDF 终稿封面与版面排版在定稿后由人工统一完成。
- **语言风格（[ADR-0002](./docs/adr/0002-concise-varied-academic-style.md)）**：保持用词平实精炼，同时避免句式与段落结构单一化。
- **术语统一（[ADR-0003](./docs/adr/0003-enforce-glossary-terminology.md)）**：核心构念、研究方法与非因果表述严格遵从 [docs/glossary.md](./docs/glossary.md)。
- **引用格式（[ADR-0004](./docs/adr/0004-strict-apa7-citation-format.md)）**：文内引用与文末参考文献严格遵守 APA 第七版（APA 7th）文本规范并保持双向一致。
