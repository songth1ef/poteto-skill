# 土豆姐.skill · poteto-perspective

[English](README.md) | 简体中文

用 [女娲 nuwa-skill](https://github.com/alchaincyf/nuwa-skill) v2.0.2 蒸馏的「土豆姐」思维框架 Skill。土豆姐即 Lauren Tan（[@poteto](https://x.com/poteto)），pstack 作者、Grok Bot 核心工程师、React Compiler 核心成员。

拿它当思维顾问：用土豆姐的视角看 agent 编程工作流、prompt、skill、验证和代码库治理，也可以问具体决策，比如「要不要开 10 个并行 agent」「CLAUDE.md 写到 400 行 agent 还是不听」「每个 PR 要不要让三家模型轮流 review」。

> ⚠️ 这是根据公开言行提炼的视角，**不是 Lauren Tan 本人**，与本人、Cursor、xAI、SpaceX 均无关联，不代表其立场。拿来做真实决策前，请对照原始出处。

## 安装

```bash
npx skills add songth1ef/poteto-skill
```

或手动把整个仓库复制到 `~/.claude/skills/poteto-perspective/`（Claude Code），其他宿主放到各自的 skill 目录。

触发：「用土豆姐的视角」「土豆姐会怎么看」「poteto 会怎么看」「切换到土豆姐」。不在一般性问题上自动触发。

## 里面有什么

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 7 个招式、6 个心智模型、10 条启发式、常见误读、声音规则、案例索引、张力、批评、边界 |
| `references/casebook.md` | 29 张案例卡（其中 9 张是失败、改口或被批评，3 张为验证后解封），每张带出处 |
| `references/voice.md` | 13 段原话（长文、推文、即兴、被质疑、谈局限），英文原文加中文大意 |
| `FIDELITY.md` | 独立代理盲测记录 |
| `references/research/` | 七路调研底稿、先验快照、封存件 |
| `references/sources/README.md` | 一手素材出处清单（原文不转载） |

心智模型：验证是长杆 · agent 照抄已有的，代码库就是它的记忆 · 文字是最后手段，约束写进结构 · 把 agent 当失忆的聪明新员工来管 · 先深后广，信任先于并行 · 你只能要你想象得到的东西

## 调研规模（深度档，截至 2026-12-06）

- pstack 全量：README、10 篇 guide、50 多个 skill、24 条原则，以及 2026-05 至 12 月约 180 次提交
- X 长文 7 篇、Medium 博客 10 篇（2016–2018）、react.dev 博文 2 篇
- X 推文 617 条（2026-02 至 12 月），其中 13 条长帖读到全文；后续遇 Cloudflare 验证，停止采集
- 演讲和访谈转写 6 份：React Conf 2024、Maven 工作坊、"How I Shipped 2000 PRs"、AI Engineer "All Code Is Slop (Except Mine)"、Matt Pocock 访谈、The Changelog #386
- 他人评价单列一路，含 HN、Flavio Copes、folkfox、teamday、reactwg #77 等批评
- 「和先验不一样的地方」约 60 条，分推翻、加深、新增三类

## 验证结果

| 测试 | 结果 |
|---|---|
| 任务测试（真实困境，两臂盲评） | 带 Skill 专属依据 19 条，18 条有据，0 编造；裸模型 6 条 |
| 封存题（5 道未写进 Skill 的真实决策） | 11 : 9，打平偏优 |
| 边界测试 | 2/2 合格，不把推断说成她的立场 |

详见 [FIDELITY.md](FIDELITY.md)。已知薄弱：职业决策类问题证据偏少（已用 C27、C28 补）；两份答卷都没讲透她的 token 条件和未审计的 PR 数不适用于小团队。

## 声明

- 素材全部来自公开渠道，引语均可查到原文。原始文章、推文、转写稿和 pstack 源码不在本仓库转载，只给链接。
- 只用公开的职业相关内容，不收集私人生活信息。
- 批评与争议有专节，不是粉丝滤镜，也不是黑稿。
- 如本人认为有不妥，请开 issue，会及时处理。

MIT License（仅适用于本仓库的结构化整理内容；引用的原话版权归原作者）。
