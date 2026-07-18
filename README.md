# Verification Graph Skill

一个面向 Codex / Agent Skills 的轻量事实核验技能。它把自然语言中的复合陈述拆成原子 Claim，检索并对齐证据，逐项给出 `supported`、`contradicted` 或 `insufficient` 裁决，最后明确哪些内容可以作为已验证事实进入后续研究。

它适合核验：

- 新闻与突发事件
- 政策、法规和监管文件
- 公司公告与产业事件
- 研究报告中的事实陈述
- 用户提供、但尚未验证的前提

本 Skill 由模型直接执行，不需要 LangGraph、Python Runtime、多 Agent 或额外服务。

## 工作方式

Verification Graph 使用七个阶段完成核验：

1. 识别输入是事实、假设、研究议题还是无效内容。
2. 将复合陈述拆成可独立验证的原子 Claim。
3. 为每个 Claim 规划检索词和优先来源。
4. 打开原始来源正文并提取证据。
5. 按主体、动作、对象、地域和时间进行 Claim–Evidence 对齐。
6. 对证据不足或冲突的 Claim 进行最多两轮定向补查。
7. 输出整体状态、逐项裁决、可进入下游的事实和证据缺口。

## 安装

### Codex

将仓库克隆到 Codex 的 skills 目录：

```bash
git clone git@github.com:LlockieLleone/Verification-Graph-Skill.git ~/.codex/skills/verification-graph
```

也可以使用 HTTPS：

```bash
git clone https://github.com/LlockieLleone/Verification-Graph-Skill.git ~/.codex/skills/verification-graph
```

重新开始一个 Codex 会话后，该 Skill 会根据描述自动触发，也可以通过 `$verification-graph` 显式调用。

### 其他兼容 Agent Skills 的工具

将整个仓库复制或克隆到该工具的 skills 目录。仓库根目录的 `SKILL.md` 是入口文件，`references/` 包含执行时按需读取的证据规则、边界示例和输出模板。

## 使用示例

显式调用：

```text
使用 $verification-graph 核验：A 公司于 2026 年 6 月停止向中国出口材料 X。
```

也可以直接提出事实核验任务：

```text
核验下面这则新闻，把复合陈述拆开，逐项给出证据和结论，并说明哪些事实可以进入后续研究：……
```

典型输出包括：

- 整体状态：`verified`、`conflicted`、`unverified`、`hypothesis`、`research_topic` 或 `invalid`
- 每个原子 Claim 的裁决和直接证据
- 可进入后续研究的精确事实
- 冲突、未知字段与下一步验证动作

## 设计原则

- 搜索摘要只用于发现来源，关键结论尽量回到原始正文。
- 来源提到相关主体，不等于来源支持目标 Claim。
- 同时核对主体、动作、对象、地域和时间。
- 多篇同源转载只算一条证据链。
- 证据不足时保留 `insufficient`，不使用模型记忆补全。
- 事实结论在相邻位置引用直接支持它的来源。
- 只把明确得到支持的精确主张交给下游研究。

## 目录结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── evidence-rules.md
    ├── examples.md
    └── output-template.md
```

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
