# 05 重大决策（Decisions）

调研日期：2026-12-06。每条按「年份 / 处境 / 她做了什么 / 结果 / 她怎么解释」过去时叙事。
可信度标注同 04：[一手] [二手交叉] [单一二手] [推断]。原话保留英文；查不到原文的不加引号。
职业年表主要依据 cosign.co/poteto（**未认领的聚合简历页，自注可能不准**，https://cosign.co/poteto）＋她本人在 Changelog #386（2020-03-18，本地存档 `../sources/web/changelog-386.txt`）的口述＋ GitHub API 数据。

---

## D1. 从金融转向编程、从设计走进前端（约 2012–2015）

- **处境**：她说自己 13 岁左右从设计入门（Macromedia Fireworks），15–16 岁第一份活是重做学校网站；上大学前读过一阵艺术学校；在父母鼓励下读了「practical」的金融。[一手，Changelog #386]
- **做了什么**：毕业后与同学创业做 The Price Geek（2012–2013），失败；随后做 UI/UX + 前端（Everperform 2014、Homely.com.au 2014-12→2015-04）。[一手口述 + cosign 单一二手]
- **她怎么解释**：
  - "Silly me, thinking l needed to go to college, I needed to do something that was practical … which was at the time finance. … When I look back, I don't regret it at all."
  - 创业："It didn't really go very far, but we learned a ton from that process"
  - "some of my friends have actually joked that I could be a one-person startup, because I can do all the roles…"
- **矛盾并列**：teamday 说她在金融建模课里更喜欢写表格和宏而转向编程（二手）；cosign 列 Monash（Finance）+ LSE；而 Matt Pocock 直播的机器转写里出现 "I did a drama degree right"（可能是听写错误或玩笑，**未核实**）。Changelog 里她自述 "art school for a while, before college, doing finance"。

## D2. 写博客 → 被 Ember 社区邀请演讲 → 进 DockYard（2015）

- **处境**：自学阶段，大量写 Ember.js 学习博客。
- **做了什么**：被框架作者看到并邀请去 Ember 大会申请演讲；她几乎放弃，最终上台；随后入职 Boston 咨询公司 DockYard（2015-04→2016-07），写 Ember addon（ember-changeset 2016-06 创建于 adopted-ember-addons，她是第二大贡献者 101 commits；ember-macaroni、ember-hypersearch 等）。[一手口述 + GitHub API]
- **她怎么解释**（原则「做让你害怕的事」）：
  - "the creator of the framework stumbled upon those blog posts … they then invited me to come and be a speaker - or to apply to be a speaker … The Ember.js framework, at the time."
  - "There's no way I can do this. I can't even go out to my class and give a presentation…"
  - "when I'm afraid of something, and I'm really unsure if I can do it or not, I think the thought that I keep coming back to is 'Let me just give it a try, and see where it takes me.'"
- **结果**：成为 Ember/Elixir 大会常客（ElixirConf 2016 总结 567★、EmberConf 2016 链接汇总 270★）。

## D3. 加入 Netflix，并在 1.5–2 年后接任工程经理（2016-07 / 2017-11）

- **处境**：Netflix Studio（内容规划工具）全栈工程师；她敬重的经理离职，团队无人带。
- **做了什么**：director 提议她当经理；她要求一周考虑，然后接下。[一手口述]
- **她怎么解释**：
  - "my director then kind of pulled me aside and said 'Hey, Lauren, … we think you're ready. Why don't you be the manager of this team?' And my reaction was like 'Are you serious?'"
  - 用 Bezos 的 type 1 / type 2 决策框架："It's a type two decision, so I don't wanna spend any more time."
  - "There's just no way, honestly, that at any point in your life you can predict ahead and tell whether or not you will enjoy or regret doing something. … trying to over-analyze it is actually not very helpful."
  - 受 Charity Majors「engineer/manager pendulum」影响。
  - 对管理的工程师式比喻："as a manager, there's no linter. There is no compiler. I wish there was a compiler for management positions."

## D4. 开源 hiring-without-whiteboards（2017-03-15）

- **处境**：在 Netflix 任工程师/准管理者期间。[推断：时间吻合]
- **做了什么（她做的）**：2017-03-15 05:09 UTC 初始提交，README 一句话 "A listing of companies that don't do typical CS based whiteboard interviews"；22 分钟后由 HN 用户 **sugarpirate** 提交到 HN（423 分）——[推断] sugarpirate 是她早年博客/账号名（未独立核实）。两天后又写了 hww-api（把 PR 新增同步进 Airtable）、remark-lint 规则来自动校验链接格式。[一手 GitHub/HN API]
- **结果**：截至 2026-12：53,919★ / 4,012 fork / 2,182 commits，仍有维护（最近 push 2026-11-30）。README 后来改写为 "Whiteboards are not bad – CS trivia questions are"，并设立 "Duds" 机制。
- **她怎么解释**：**未找到她本人讲缘起的原话**。README 立场即其表态："The companies and teams listed here use interview techniques and questions that resemble day-to-day work."
- **推断**：典型的 poteto 做法——用一个可贡献、可 lint、可自动化（Airtable API + remark-lint）的「规则化名单」代替口头抱怨。

## D5. 辞去 Netflix 经理、加入 Facebook 当前端工程师（2020-02/03）

- **处境**：做了约两年 EM；director 问她 "What brings you ultimate joy?"。
- **做了什么**：写博文 "Does it spark joy?" 宣布辞去 EM（博文原文未取到）；离开 Netflix，2020-03 入职 Facebook（Menlo Park）为 Staff SWE，做 Relay 编译器/运行时与 React Server Components 内部原型。[一手口述 + cosign]
- **她怎么解释**：
  - "the thing that I was missing the most, and the thing that I wanted to continue working on, was those maker skills."
  - "this question, of what brought me ultimate joy, was a really great forcing question … at least for the next 3-4 years, what is the thing that I'm optimizing for"
  - "I certainly didn't wanna become a manager who was like that, who hated their job and were just stuck in it."
  - "it really boiled down to the fact that I came across an opportunity that, as you say, I felt like I would regret not doing. … I will be joining Facebook as a front-end engineer."
  - 时间盒："reevaluate again in 2-3 years and see 'Do I wanna keep going, or not?'"
- **结果**：2020-12-21 与 Dan Abramov、Joe Savona、Sebastian Markbåge 共同发布 React Server Components 介绍演讲/RFC（她在约 12 分钟处讲 demo）。https://react.dev/blog/2020/12/21/data-fetching-with-react-server-components [二手交叉]

## D6. 在 Meta 内部再次 manager ↔ IC 摆荡（2021-11 → 2022-08）

- **她做的**：2021-11 转为 React 团队工程经理（NYC；React Conf 2021 讲者页写「engineering manager supporting React」）；2022-08 又回到 Staff SWE，投入 React Compiler（原名 React Forget）。[cosign 单一二手 + React Conf 2021 页面二手交叉]
- **她怎么解释**：**未找到原话**。
- **推断**：兑现了 2020 年自己说的「2–3 年后再评估」的 pendulum；她的 facebook/react commit 从 2022-11 起出现（compiler 历史并入后）。

## D7. React Compiler：从 IR 重写到 1.0 发布（2022-08 → 2025-10）

- **她做的**：
  - cosign 写其工作包括 "compiler representation rewrite"（单一二手）。
  - React Conf 2024 演讲 "Forget About Memo"。
  - facebook/react 中她的 commit 月度分布（GitHub API）：2024-07 峰值 77、2025-03 65；2025-10 集中在 eslint-plugin-react-hooks 7.0、RecommendedLatest 预设、changelog 脚本。
  - 2025-10-07 React Compiler v1.0 博文三作者之一（Lauren Tan, Joe Savona, Mofei Zhang）；React Conf 2025 Day 1 keynote 由她宣布 1.0，并建议新应用默认用编译器、所有应用用编译器驱动的 ESLint 插件。https://react.dev/blog/2025/10/16/react-conf-2025-recap [一手官方]
  - 2025-12：提交 "[compiler] Add enableVerboseNoSetStateInEffect to suggest options to user/agent (#35306)" ——**编译器错误信息开始面向 agent 设计**。[一手 commit]
- **她怎么解释**：本轮未找到她关于 Compiler 决策的长访谈原话（JSJ 636 播客存在但未读）。
- **结果/外界**：reactwg #77 质疑「全面自动 memo 是错误默认」，她未回应。

## D8. 离开 Meta、休息一个月、自己摸索 agent 编排（2025-末 → 2026-03）

- **处境**：在 Meta 约 6 年；倦怠。
- **她说的**：
  - "I used to work at Meta on the React team." / "I took a month off uh cuz I was feeling kind of burnt out" / 那段时间的副业项目 "eventually sort of became the basis of [pstack] even though I didn't know it at the time." / "It's on my GitHub like [poteto]/noodle"（Matt Pocock 直播转写，一手转写，转写把 pstack 记成 "PAC"）
  - 二手转述（Mai Yang / 搜索汇总）：她前一年就知道想离开 Meta，但不知道下一步；在那里的每小时都很煎熬；倦怠到怀疑自己是否还适合做工程。——**单一二手，不加引号**
- **她做的（GitHub）**：2026-02-22 创建 noodle（Go 写的 skill-based agent 编排，842★，最后 push 2026-03-19 → 入职 Cursor 后停更）；2026-02-27 brainmaxxing（给 **Claude Code** 的极简持久记忆 + reflect/ruminate/meditate 技能，454★）；2026-03-01 poteto.github.io。
- **矛盾并列**：cosign 写 Meta 至 2026-03；redreamality 说 Meta 结束于 2026-03 中；她自述「took a month off」——时间上是在职请假还是离职后空档，**不明**。facebook/react commit 2025-12 起骤减（12 月 3、1 月 3）。
- **推断**：先在 Claude Code 上自建编排层（Flavio Copes 也写到「加入 Cursor 前她用 Claude Code + 自己的编排层」），再带着这套方法进 Cursor。

## D9. 加入 Cursor（2026-03），被改派到 agents window

- **她说的**：
  - "I joined cursor in March"；"the beginning of the cursor journey was very manual."（Pocock 直播转写）
  - "I was supposed to join a different team, the cloud agents team, but since I have a lot of experience working on React…"（SozAI Part 1 转写）
  - "I joined five months ago, and in my first month I wasn't very productive"（同上，约 2026-08 的演讲）
  - "you are the verifier. You're the bottleneck."；"I realized my agent had no idea either."（同上）
  - 二手（bestmusic 日文转述）：加入 Cursor 时觉得休息期写的 skills 没用；做 agents window 和 Grok Bot 时才发现 verification 的教训仍然成立。
- **她做的**：2026-05-01 benny-avatars（"orchestrate skill Slack bot in anysphere/everysphere"——Benny 是她内部的编排 Slack bot）。

## D10. 把内部 skills 开源成 pstack（2026-05-23）

- **处境**：她的 Cursor skills 在内部被大量使用。
- **她做的**：2026-05-23 向 cursor/plugins 提交 "Add pstack plugin"（MIT）；之后持续迭代：179 个触及 pstack 的 commit（2026-05: 26, 06: 14, 07: 27, 08: 8, 09: 15, **10: 79**, 11: 9, 12: 1）；最新 2026-12-04 "add /no-prose skill, eval playbook controls, and /reframe recipe"，11-29 "add Lean 4 proof compilation to /statechart"。[一手 GitHub API]
- **她怎么解释**：Cursor 落地页标题 "pstack: the skills behind 10,000 agent runs"（cursor.com/lp-team/lauren，**现已 307 跳转到 grok.com/pricing**，Wayback 无存档）；二手转述：上周工程团队用了她的 skills 10,000 次所以开源（Flavio Copes 写为发布时一周 9,000 次）。
  - 她对 pstack 前景的判断（Latent Space，BigGo 引）："Maybe P-Stack will be the disappearing plugin... in two years or one year there'll be no more P-Stack" [单一二手]
  - 也说 pstack 是想法来源而非前提（joaoqueiros 转述）。

## D11. 随 Cursor 并入 SpaceXAI，成为 Grok Bot 核心工程师（2026-06 → 2026-08）

- **背景事实**：SpaceX 于 2026-06 中旬（IPO 后数日）签约以约 600 亿美元全股票收购 Anysphere，原定 Q3 交割（The Decoder 称已交割，未二次核实）。https://thenextweb.com/news/spacex-cursor-acquisition-official-60-billion [二手交叉]
- **她做的**：cosign 列 SpaceXAI Principal Engineer 自 2026-08；GitHub bio 现为 "Software Engineer @xai-org & @react compiler core team"。Grok Bot 2026-08-11 beta 发布（HN 351 分）；Lightcone：她与 Roman Ugarte 是把 Grok Bot 从第一行代码做到发布（约 7 周）的核心团队。[二手交叉]
- **她怎么解释**：只找到 "before I joined cursor uh which is now SpaceX AI."（Pocock 直播转写）——**未找到她解释为何留下/转岗 xAI 的原话**。
- **结果**：AI Engineer 演讲（2026-11）称团队月 11,000 PR、revert ~0.5%、10 月约 227 人贡献；她个人 PR 审阅从 2024 年约 3/天到近 300（teamday 二手）。
- **推断**：这次「转岗」不是她主动跳槽，而是收购带来的组织迁移；她的主动选择是把方法论（pstack/验证优先）带进一个新产品。

## D12. 离开 Meta 后仍保留「React Compiler core team」身份并继续贡献

- **她做的**：2026-05→09 仍向 facebook/react 提交 compiler 代码，包括 **Rust 版编译器**（"[rust-compiler] Represent string values as JsString (WTF-16 aware)"、"Add release profile: fat LTO…"、"Port JSX tag classification fix to Rust"），最近一次 2026-09-22。[一手 GitHub API]
- **她怎么解释**：未找到。
- **推断**：React Compiler 正在被（部分）移植到 Rust；她以外部核心成员身份参与，这与她 2019–2020 自学 Rust（advent-of-code-2018 "Learning rust from scratch"、monkers 字节码 VM）形成长线呼应。

---

## 和先验不一样的地方

- **推翻**：先验「2025 年前后离开 Meta」——实际是 **2026-03** 前后（Meta 2020-03→2026-03），不是 2025。
- **推翻**：先验「在 Netflix 做过工程」——不止工程，她在 Netflix 做过约 2 年工程经理，并且在 Meta 又做过一段 EM，是有明确方法论（type 2 决策、pendulum、时间盒）的**反复 manager↔IC 摆荡者**。
- **推翻/修正**：先验「Ember 社区背景」正确，但起点是 DockYard（波士顿咨询公司）而非直接进 Netflix；她进入行业的门票是「写博客→被邀请演讲」。
- **新增**：她不是 CS 科班，路径是设计→金融→失败创业→前端；「做让你害怕的事」和「what are you optimizing for」是她自述的决策原则。
- **新增**：xAI 身份来自 SpaceX 收购 Cursor，而非主动跳槽。
- **新增**：离开 Meta 后仍以 core team 身份给 React Compiler（含 Rust 移植）提交代码。
- **加深**：pstack 的前身是她倦怠休假期在 Claude Code 上做的 noodle/brainmaxxing。

## 没查到的维度

- "Does it spark joy?" 博文原文（只拿到 Changelog 转述）。
- 她本人解释 hiring-without-whiteboards 缘起的原话。
- 2021–2022 在 Meta 内部转 EM、再转回 IC 的原因。
- React Compiler 中她的具体技术决策的长访谈（JSJ 636 未读）。
- 离开 Meta 的完整原话（只有 "burnt out"、"took a month off"；"每小时都很煎熬"仅二手）。
- 为什么在 xAI 收购后留下、对 Musk/xAI 的态度——无公开原话。
- LinkedIn 原始页面（未访问，cosign 为聚合）。
