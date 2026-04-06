# 林少楠数字分身 × 公众号蒸馏工具

> 把一个人的公众号文章，蒸馏成一个能像他一样思考、对话、干活的 Claude Code Skill。

这个仓库包含两个东西：

1. **`skill/`** — 林少楠的数字分身（可直接安装使用）
2. **`distill-tool/`** — 蒸馏工具（用来给任何人制作自己的数字分身）

---

## 一、林少楠数字分身

蒸馏自「林少楠GCP」公众号 370+ 篇文章（2025.01 - 2026.04），内化了认知内核与人格。

**不是知识库检索，不是写作模仿——是数字分身。**

### 安装

```bash
# 把 skill/ 文件夹复制到 Claude Code 的 skills 目录
cp -r skill ~/.claude/skills/linshaonan
```

### 使用

在 Claude Code 中直接调用：

```
/linshaonan 你怎么看现在CRA的就业市场？
/linshaonan 帮我梳理一个AI+临床试验的全景落地图
/linshaonan 帮我写下周文章的提纲，关于DCT落地
/linshaonan 这篇文章的逻辑有问题吗？[粘贴内容]
```

**三个触发词：**
- `/linshaonan` — 完整分身（对话 + 干活）
- `/linshaonan-brain` — 纯认知模式，直接给判断和框架
- `/linshaonan-persona` — 纯人格模式，聊天用

### 分身构成

| 文件 | 内容 |
|------|------|
| `brain.md` | 认知内核：知识地图、核心判断（含置信度）、分析框架、价值观 |
| `persona.md` | 人格：硬边界、性格特征、情绪模式、说话习惯 |
| `source_index.md` | 文章索引：代表性文章与话题映射 |
| `SKILL.md` | Skill 入口文件 |

---

## 二、公众号蒸馏工具（distill-tool）

任何人都可以用这套工具，把自己的公众号文章蒸馏成专属数字分身。

### 原理

```
你的文章
   ↓  brain_extractor.md（三线并行提取）
认知内核 → brain.md      人格 → persona.md      索引 → source_index.md
   ↓
skill_writer.py（生成 SKILL.md）
   ↓
/你的名字  ← 可以直接在 Claude Code 里调用的数字分身
```

### 快速开始

1. 把你的公众号文章准备好（支持 .txt / .md / .html / .zip）
2. 在 Claude Code 中运行：

```
/distill-blog-knowledge
```

3. 按引导完成 5 个问题 + 文章导入，自动生成分身

### 工具文件说明

```
distill-tool/
├── SKILL.md                    ← 蒸馏工具的 Skill 入口
├── prompts/
│   ├── intake.md               ← 5个身份问题（了解你是谁）
│   ├── brain_extractor.md      ← 从文章中提取认知内核
│   ├── brain_builder.md        ← 生成 brain.md 的模板
│   ├── persona_builder.md      ← 生成 persona.md 的模板
│   ├── source_index_builder.md ← 生成文章索引的模板
│   ├── mode_router.md          ← 对话/干活模式路由
│   ├── merger.md               ← 新文章增量合并逻辑
│   └── correction_handler.md  ← 校正处理逻辑
└── tools/
    ├── skill_writer.py         ← 生成 SKILL.md 的脚本
    ├── article_parser.py       ← 文章解析工具
    └── version_manager.py      ← 版本管理工具
```

---

## 关于

**林少楠**
临床试验从业者，AI+临床试验观察者。公众号「林少楠GCP」，10万+粉丝，370+篇文章。

微信：Shaonan2050

---

## License

MIT — 蒸馏工具开源，欢迎 fork 制作自己的数字分身。
