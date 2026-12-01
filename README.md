# 中文起名 Skill (`chinese-naming`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Spec-Agent_Skills-2ea44f.svg)](chinese-naming/SKILL.md)

一个面向中文场景的 Agent Skill，用于提出、比较与打磨中文人名。它在保留传统文化底色与诗词典故的同时，坚持**好用、好读、好写、不玄学**的实用标准，以清晰的结构输出候选方案、出处解析、音形评估与避坑检查。

---

## 核心能力

- **全场景覆盖**：支持宝宝名、学名、字、号、笔名/艺名、小名/昵称、兄弟姐妹/双胞胎成套名，以及按谐音/气质/寓意匹配的中英双语名建议。
- **内置「五宜十忌」评判标准**：
  - **五宜**：好听（平仄相间、顺口）、好讲（有出处或画面感）、好写（笔画适中、结构匀称）、好运（吉祥平衡，五行可选）、好相（字形端正、搭配提神）。
  - **十忌**：忌谐音、忌多音、忌生僻、忌难写、忌错位、忌浅显、忌不雅、忌不吉、忌贬义、忌同质化（避开流水线网红组合）。
- **两字名专项约束**：强调**同源性**（古典路线优先同诗同句或同意象）、**整体性**（成词成境，不机械拼字）与**端庄大气**。
- **五行 / 八字作为可选参考**：用户明确提出时才结合出生时间做轻量、克制的参考说明，不写玄学表演、不做绝对化命理断言；未提供时默认走「寓意优先」路线。
- **6 种风格原型**：内置 `古典端正`、`温润清朗`、`书卷自持`、`自然灵动`、`现代简洁`、`中性克制` 风格参考（详见 [references/name-modes.md](chinese-naming/references/name-modes.md)）。

---

## 安装

本仓库遵循标准 Agent Skills 目录规范（`SKILL.md` + `references/` + `agents/openai.yaml`）。

### 方式 1：Skills CLI（推荐，支持常见 Agent Skills 客户端）

```bash
npx skills add zhangjk1207/chinese-naming-skill@chinese-naming
```

### 方式 2：Codex 内置安装器

在 Codex 对话中直接运行：

```text
$skill-installer install https://github.com/zhangjk1207/chinese-naming-skill/tree/main/chinese-naming
```

> 安装完成后请重启 Codex 以加载新安装的 skill。

### 方式 3：手动安装

将仓库中的 [`chinese-naming/`](chinese-naming/) 目录复制到对应客户端的 skills 目录即可。

---

## 使用示例

安装后可以直接显式调用，或用自然语言触发：

```text
使用 $chinese-naming 给姓林的女孩起五个偏古典温润的名字，不要生僻字，避开“梓、轩、涵”。
```

```text
帮姓陈的男孩起四个两字名，偏书卷气、现代简洁，最好有《诗经》或唐诗出处，顺便配 1-2 个自然好读的英文名。
```

```text
帮我起一个技术专栏笔名，偏克制、有辨识度，不要太文青。
```

### 工作流与输出结构

Skill 按 **信息收集 → 分析与构思 → 方案生成 → 输出前检查 → 定向迭代** 五步工作。默认输出 3–5 个高质量候选方案，每个方案包含：

```markdown
### 【名字方案 1】[姓][名]
> 一句话核心推荐语

- **出处与寓意**：诗词典故、字义拆解与整体画面感
- **五行与结构**：字形结构、平仄声调、笔画观感（如用户关注五行则补充对应说明）
- **英文名推荐**：按需附 1–2 个与读音/气质匹配的英文名
- **专家寄语**：简短祝愿
- **推荐理由**：明确指出该名字在音韵、日常可用性与风格契合度上的亮点
```

---

## 仓库结构

```text
chinese-naming-skill/
├── LICENSE                           # MIT 许可证
├── README.md
└── chinese-naming/
    ├── LICENSE.txt                   # Skill 目录内独立许可证副本
    ├── SKILL.md                      # 核心起名规范、五宜十忌与输出流程
    ├── agents/
    │   └── openai.yaml               # Codex / OpenAI Skill 元数据与默认提示词
    └── references/
        └── name-modes.md             # 适用场景边界与 6 种风格原型参考
```

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源。
