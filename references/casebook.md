# poteto（Lauren Tan）· 案例库

29 张卡，按时间排（C27–C29 为验证后解封）。失败、改口、被批评的占 9 张（C06、C11、C16、C17、C18、C19、C20、C24、C25）。
原话保留英文，括号里是中文大意。转写来自公开的第三方字幕，可能有错词。

常用出处缩写：
- **X/<id>** = `https://x.com/poteto/status/<id>`
- **pstack** = https://github.com/cursor/plugins/tree/main/pstack
- **How I Use Cursor**（2026-05-25）= X/2058975157503570132
- **Loops You Can Trust**（2026-06-24）= X/2069824386283319343
- **pstack Pt.1**（2026-08-31）= X/2094457600259842065；**Pt.2**（2026-09-09）= X/2097732320606507506
- **Coding is dead**（2026-09-25）= X/2103571281014861957
- **Automate Anything**（2026-11-18）= X/2123159537016533493
- **Maven 工作坊**（2026-08-12）= https://www.youtube.com/watch?v=Cmoh-yR-usA
- **2000 PRs 演讲**（2026-09）= https://www.youtube.com/watch?v=NjoZoUm85x0
- **AIE 演讲**（2026-11）"All Code Is Slop (Except Mine)" = https://www.youtube.com/watch?v=O_zcc6Xl12g
- **Pocock 访谈**（2026-11）= https://sozai.app/transcript/lauren-tan-30-ai-agents-ship-prs/
- **Changelog #386**（2020-03-18）= https://changelog.com/podcast/386

---

## C01 · 2015 · 写博客学 Ember，被邀请上台

- **处境**：她没有 CS 学位，金融专业毕业，创业失败后在墨尔本做前端，自学 Ember 时写了很多博客。框架作者看到后邀请她去申请 EmberConf 演讲。她连在班上做个展示都怕。
- **她做了什么**：去讲了，2015、2016、2017 连讲三届，之后去了波士顿的 DockYard。
- **她自己怎么解释**："when I'm afraid of something, and I'm really unsure if I can do it or not, I think the thought that I keep coming back to is 'Let me just give it a try, and see where it takes me.'"（害怕又没把握的时候，我总回到一句话：试试看，看它带我去哪）—— Changelog #386；"My blog is the best thing I have ever done for my career."（写博客是我对职业生涯做过最好的事）—— Medium "I Am Still Learning"，2017-05-30
- **后来**：2026 年她仍然靠公开写作（X 长文、可复制的 prompt）带出影响力。
- **可以类比到**：要不要公开写自己的学习过程；怕做某件事时怎么决定。
- **出处**：Changelog #386；https://medium.com/@sugarpirate（2017-05-30）· 一手

## C02 · 2016 · 把 Elixir 的 Ecto changeset 搬进 Ember

- **处境**：在 DockYard 同时接触 Ember 和 Elixir/Phoenix，前端表单校验散落在各处。
- **她做了什么**：参照 Elixir Ecto 的 changeset 写了 ember-changeset（她是第二大贡献者，101 次提交）；还写了 terraform，一个 Phoenix plug，用来把旧 API 渐进替换成 Phoenix。
- **她自己怎么解释**：文章标题就是 "Bringing Ecto Changesets into Ember.js"（2016-06-17）。
- **后来**：「从邻近领域借一个已经解决同类问题的模式」后来成了 pstack `/reframe` 的一步："Pick 2 or 3 neighboring fields that solved the same shape of problem under other names… say… where the analogy breaks"。
- **可以类比到**：卡在一个设计问题上时，先找别的生态怎么叫它、怎么解。
- **出处**：Medium @sugarpirate 2016-06-17、2016-08-12；pstack/skills/reframe/SKILL.md · 一手

## C03 · 2017 · hiring-without-whiteboards：用一份可 lint 的名单代替抱怨

- **处境**：她自述 "I don't have a CS background. I can't balance a binary tree to save my life."（I Am Still Learning，2017）。行业普遍用白板考 CS 题。
- **她做了什么**：2017-03-15 开了一个仓库，列出「不做典型 CS 白板面试」的公司。两天内又写了 hww-api（把 PR 同步进 Airtable）和 remark-lint 规则来自动检查格式。
- **她自己怎么解释**：README 立场 "The companies and teams listed here use interview techniques and questions that resemble day-to-day work."；没找到她讲缘起的原话。
- **后来**：两次上 HN 首页，现约 5.4 万星。HN 上的反对声音有「白板的压力有价值」「take-home 把成本转嫁给候选人」。README 后来改成 "Whiteboards are not bad – CS trivia questions are"，并加了 "Duds" 机制，面试体验不符可以 PR 移除。她把批评吸收进了规则。2026-10 她又说面试可以只剩两轮："system design… onsite project to build a real thing with agents… everything else we used to ask is no longer necessary"（X/2108689504811012135）。
- **可以类比到**：招聘、面试设计；怎么把一个立场做成可维护、可贡献的东西。
- **出处**：https://github.com/poteto/hiring-without-whiteboards；HN 13874026、23981795 · 一手

## C04 · 2024 · React Compiler：先用数据证明手写 memo 有成本

- **处境**：React 社区长期靠 useMemo/useCallback 手写记忆化，容易漏也容易写错。
- **她做了什么**：在 Meta 和数据科学团队一起量化手写 memo 的影响，再推编译器自动记忆化。2024-10 她单独署名发布 Beta 博文。React Conf 2024 上，她现场把编译器接进 Bluesky，故意用一个违反 Rules of React 的 "dislike button" 演示编译器会怎样。
- **她自己怎么解释**："only about 8% of React pull requests used manual memoization and that these pull requests took 31-46% longer to author. This confirmed our intuition that manual memoization introduces cognitive overhead"（只有约 8% 的 PR 用了手写 memo，这些 PR 多花 31–46% 的时间）—— react.dev 2024-10-21
- **后来**：2025-10 发布 v1.0（三人合署）。reactwg #77 有人质疑「全面自动 memo 可能是错误的默认」，她没有回应。
- **可以类比到**：想推一个工具或规范，先拿数据证明旧做法的成本；把人要记住的规则交给编译器。
- **出处**：https://react.dev/blog/2024/10/21/react-compiler-beta-release；https://react.dev/blog/2025/10/07/react-compiler-1；React Conf 2024 "Forget About Memo" https://www.youtube.com/watch?v=lvhPq5chokM · 一手

## C05 · 2025-12 · 编译器报错开始写给 agent 看

- **处境**：React Compiler 1.0 之后，越来越多代码是 agent 写的。
- **她做了什么**：提交 "[compiler] Add enableVerboseNoSetStateInEffect to suggest options to user/agent (#35306)"，让诊断信息直接给出改法。
- **她自己怎么解释**：没找到专门的解释；同一思路后来写进 pstack 对 agent 友好 CLI 的要求，即错误信息要告诉 agent 下一步怎么做（Pt.1）。
- **后来**：她 2026 年反复讲「lint 的报错要点名替代方案」，见 `/correct`、`/no-prose`。
- **可以类比到**：设计工具、报错、lint 时，把读者设成「没上下文的 agent」。
- **出处**：facebook/react 提交 #35306；pstack Pt.1 · 一手

## C06 · 2026-01/02 · 倦怠休假，自建编排器，后来自己否定了方向

- **处境**：在 Meta 约 6 年后倦怠，"I took a month off uh cuz I was feeling kind of burnt out"（Pocock 访谈）。当时大家都在终端里给 Claude Code 自建编排器，她也被 "nerd sniped"。
- **她做了什么**：2026-02-22 开了 noodle（Go 写的、基于 skill 的 agent 编排器），2026-02-27 开了 brainmaxxing（markdown 持久记忆 + reflect/ruminate/meditate 循环 + 16 条工程原则）。
- **她自己怎么解释**：入职 Cursor 后，"every agent workflow I had used was focused on the wrong thing. Running multiple CLIs in a GUI was missing the point entirely. The approach I was interested in was building trust in agents."（我用过的 agent 工作流都在关注错的东西。在 GUI 里跑多个 CLI 完全没抓住重点，我关心的是建立对 agent 的信任）—— How I Use Cursor
- **后来**：noodle 在她入职后停更。brainmaxxing 的 16 条原则演化成 pstack 的 24 条。她一度以为这些个人 skill 用不上了，后来发现验证相关的教训依然成立。
- **可以类比到**：被热潮带着造工具；花了时间的东西被自己推翻时怎么处理。
- **出处**：https://github.com/poteto/noodle；https://github.com/poteto/brainmaxxing；Pocock 访谈 · 一手

## C07 · 2026-03 · 入职 Cursor 第一周：从「人肉代理」到第一个验证 skill

- **处境**：她原定去 cloud agents 团队，入职第二天被拉去救 Agents Window 的性能，而且几天后就要发布。"Well, shit. I didn't know anything about the codebase… Was I about to speedrun getting fired?"（Loops）
- **她做了什么**：先自己看 flame graph 和 heap snapshot，再把截图喂给 agent。agent 看不懂，还很自信地给错误结论。她意识到自己成了 "the meat proxy between my agent and chrome dev tools"（Pocock 访谈），于是写了 `/control-glass`，让 agent 自己驱动应用、取性能数据。这是她在 Cursor 写的第一个 skill。
- **她自己怎么解释**："It was so manual… I just got really frustrated and started to think about, you know, wait, we have agents, what am I doing?"（2000 PRs 演讲）；"if you don't have a verification skill, you are the verifier, right? You you're the bottleneck."（Maven 工作坊）
- **后来**：验证成了她整套方法的地基，后来被 `/create-verification-skill` 泛化成可以给任何项目生成的元 skill。
- **可以类比到**：你发现自己在 agent 和某个工具之间来回搬运信息的时候。
- **出处**：Loops You Can Trust；Maven 工作坊；Pocock 访谈 · 一手

## C08 · 2026 春 · 发现 agent 没在读代码，于是一个失败模式写一个 skill

- **处境**：她看 agent 的工具调用记录，发现它没有读她认为相关的代码。
- **她做了什么**：每发现一种失败模式就写一个 skill（stop guessing、去查代码、多用子 agent），这些 skill 后来攒成了 pstack。
- **她自己怎么解释**："when I looked at the actual tool calls, I noticed it wasn't actually reading the code that I thought should be affected. And that made me just extremely suspicious."（Maven 工作坊）；"I honestly actually never set out to build [pstack]. It just started with a bunch of skills"（同上）
- **后来**：她说 skill 的维护要靠 "a lot of taste and observation"，前期要 "very in the driver seat… reading… their thinking blocks"。
- **可以类比到**：不信 agent 的自述，去看它实际做了什么。
- **出处**：Maven 工作坊 · 一手

## C09 · 2026 · Feature Map：一张截图加三个问号

- **处境**：Slack 里的用户反馈常常就是一张截图加 "???"。agent 能跑应用，但不知道用户说的是哪个功能、怎么走到那里。
- **她做了什么**：发明了 Feature Map，一份从用户视角列出所有功能、作用和到达路径的 markdown，"like a site map"，和验证 CLI 一起放进验证 skill。还开源了一个虚构应用的示例。
- **她自己怎么解释**："You can think of the Feature Map as a form of 'materialized memory'… Personally, I think your codebase is the ultimate form of memory. Code is a projection of the decision making you and your team have made"（Pt.1）
- **后来**：`/maintain-verification-skill` 专门处理 feature map 和应用不一致的问题。
- **可以类比到**：agent 能做事，但找不到地方、不知道上下文的时候。
- **出处**：pstack Pt.1；https://github.com/poteto/verification-skill-example · 一手

## C10 · 2026-06 · Benny：每一环都可以叫停流水线

- **处境**：Slack 里每天都有 bug 报告，人工分诊、复现、修复。
- **她做了什么**：做了 Slack 机器人 Benny，流程是分诊、复现、修复，修复要带真实 UI 证据。之后作为自动化包开源进 pstack。
- **她自己怎么解释**："'I fixed it' isn't good enough. Show me the failing test and the passing test. Show me the before and after video… If the fix merged, run it again on main and show me that too."（Loops）。每一环都有权停下：分诊可以判定不是 bug，复现可以失败，修复可以判定风险太大，"Those are all useful outcomes because they keep bad work from flowing into the next stage"。
- **后来**：Flavio Copes 评价 Benny 当时 "still a work in progress"。她后来把这类自动化挪到 Grok Bot 的 routine 上。
- **可以类比到**：设计任何多阶段的 agent 流水线。
- **出处**：Loops You Can Trust；pstack/automations/benny；https://flaviocopes.com/pstack · 一手 / 二手

## C11 · 2026 · StyleX 迁移：像素级一致，还是踩坑

- **处境**：要把共享 UI 库从 SCSS 迁到 StyleX。
- **她做了什么**：一个将近 40 万行的 PR，大部分是生成的验证证据。agent 写了确定性脚本，比对新旧样式的计算结果。CSS 从 3 万多行缩到约 6000 行。
- **她自己怎么解释**："The original migration was pixel perfect, but dogfooding still found z-index bugs, global class consumers, and !important specificity fights… The size of the PR made every discovery expensive."；"The lesson was simple: catch defects at the lowest value stage. A failed check on one small component is cheap."（Loops）
- **后来**：自动化改成一次只迁一个叶子组件，迁之前先查风险信号（归属不清、动态拼 class、层叠上下文、specificity 冲突）。
- **可以类比到**：大迁移该一把梭还是切小块；「验证全过」不等于没问题。
- **出处**：Loops You Can Trust · 一手

## C12 · 2026-05 · 把日常 skill 开源成 pstack

- **处境**：她的 skill 在 Cursor 内部被大量使用。
- **她做了什么**：2026-05-23 把它们以 MIT 协议放进 cursor/plugins，取名 pstack，戏仿 Garry Tan 的 gstack。到 12 月共约 180 次提交，扩到 22 个 playbook、24 条原则。
- **她自己怎么解释**："i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first."（pstack README）；"I definitely would not encourage people to blindly trust me… fork it, make it your own"（Maven 工作坊）
- **后来**：社区移植到 Claude Code、Hermes、pi.dev、WorkBuddy 等。据二手转述，她说过 pstack 可能是一个 "disappearing plugin"，一两年后就不需要了（Latent Space 2026-12，单一二手）。
- **可以类比到**：要不要把自己的工作流公开；公开的是方法还是教条。
- **出处**：pstack；How I Use Cursor · 一手

## C13 · 2026-08 · Grok Bot：从 8 个上帝文件到 Dune

- **处境**：Grok Bot 原型是 vibe code 出来的，"Humans were not reading the code at all"（Maven 工作坊）。"the very first couple of versions… were composed of like eight god files which were like at least 10,000 lines long"（Pocock 访谈）。
- **她做了什么**：写了一个给 agent 用的框架 Dune，用 600 多个 PR 把 Grok Bot 重构过去。她先写 README 和教程，再写代码。
- **她自己怎么解释**："one of the key principles I have for this framework is like the shortest the shortest path is the best path"（Maven 工作坊）；"it's actually very annoying to write code in [Grok Bot] but like agents absorb all of that annoyance."（同上）；"the perfect agent codebase is one that's so locked down that… it's like really annoying for humans to to write code in"（2000 PRs 演讲）
- **后来**：2026-11-30 Cursor 改名 Grok Build 并从零重写，复用的就是 Dune（X/2127474814063645003）。
- **可以类比到**：agent 写的代码一团乱时，是继续补规则，还是换一个让错误写不出来的结构。
- **出处**：Maven 工作坊；Pocock 访谈；pstack Pt.2 · 一手

## C14 · 2026 · 禁掉注释和 useEffect

- **处境**：在 Cursor 的代码里，agent 用 setTimeout、rAF、requestIdleCallback 掩盖 VS Code 的命令式风格和 React 声明式风格之间的冲突，每个 timer 都配一段注释辩护。这些 timer 最后引发了 major GC 卡顿。
- **她做了什么**：在产品代码里禁掉大部分注释和 useEffect。用目录名（electron-main / electron-renderer）加依赖图检查来强制进程边界。pstack 里放了一个叫 Comment Sicko 的「憎恨注释」子代理。
- **她自己怎么解释**："99% of the time agents just write code comments that kind of describe some historical thing… oh Lauren said you should never do this and it's now in in a code comment. I'm like what? …I just meant like your this PR sucks"（Maven 工作坊）；"anything that requires nuance to use well often leads to slop… our solution has been to just ban it in product code"（AIE 演讲）
- **后来**：她同时承认这类约束 "really annoying for humans"。
- **可以类比到**：代码库里有哪些「需要分寸才能用好」的东西，agent 会照抄。
- **出处**：AIE 演讲；Maven 工作坊；X/2110149626133438732；pstack/agents/comment-sicko.md · 一手

## C15 · 2026 · 第一次让 agent 在夜里自己合并

- **处境**：她把 Grok Bot 代码库约束到足够紧以后，开始让 agent 自己合并 PR。
- **她做了什么**：开了夜间自主运行。之前她写下了「先赢得信任再开循环」的四个前提：先手做一遍，给 agent 和你一样的工具，每一环都能叫停，读转录把反复出现的失败变成工具或检查。
- **她自己怎么解释**："the very first day I turned on the sort of dark factory, it was very scary… What if I break something overnight? …it took a lot of bravery"；后来 "I'm sleeping so much better now"（Pocock 访谈）
- **后来**：团队月 11,000 个 PR，回滚率约 0.5%（AIE 演讲，自报未审计）。
- **可以类比到**：什么时候可以让 agent 无人值守。
- **出处**：Pocock 访谈；pstack/docs/guide/07-overnight.md；AIE 演讲 · 一手

## C16 · 2026-06→08 · worktree：先推荐，后劝退

- **处境**：多个 agent 在一台机器上并行，会抢工作区和端口。
- **她做了什么**：2026-06 在 Loops 里讲 "I quickly had to add worktree support"。2026-08 在 Pt.1 里改口："I would recommend against doing this… there's a far better way!"，即用云 agent。
- **她自己怎么解释**：理由是云 agent 各有一台虚拟机，可以装依赖、跑应用、录视频（Pt.1）。
- **后来**：pstack guide 的现行写法是首选云 agent，必须在本地时才用 worktree。推断：这个转向和她所在公司的产品同步。
- **可以类比到**：并行 agent 的隔离方式怎么选；她的推荐会随工具变化。
- **出处**：Loops You Can Trust；pstack Pt.1；pstack/docs/guide/02-poteto-mode.md · 一手

## C17 · 2026-02→08 · 记忆：从 markdown 库到「代码库就是记忆」

- **处境**：2026-02 她做了 brainmaxxing，一个给 Claude Code 的 markdown/Obsidian 式持久记忆。
- **她做了什么**：2026-08 改口，把代码库、类型、lint 和 feature map 当作 agent 的主要记忆。
- **她自己怎么解释**："Personally, I think your codebase is the ultimate form of memory."（Pt.1）；"your codebase is a form of memory to agents! agents love extending what already exists… forget rules and skills. you can add those later."（X/2109699980248408574）
- **后来**：她对「公司大脑」「context graph」这类说法的评价是 "unnecessarily complex"（Pocock 访谈）。
- **可以类比到**：要不要给 agent 建独立的记忆系统。
- **出处**：https://github.com/poteto/brainmaxxing；pstack Pt.1；Pocock 访谈 · 一手

## C18 · 2026-11 · 对抗式评审：从默认配置到「多半浪费 token」

- **处境**：pstack 从一开始就把多模型对抗评审（/interrogate、跨厂商面板）当默认。
- **她做了什么**：2026-11-03 公开改口，减少 /interrogate 的使用，说以后可能直接删掉。
- **她自己怎么解释**："maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal verification."（X/2117437607940681849）；"you can get into overfitting or 'overcooking' a PR by going through multiple rounds of abstract code review from agents. the reviewers likely have 0 context around your goals and intent…"（X/2117445316043825393）
- **后来**：pstack 早有一条坑："Adversarial review of a plan with no code behind it invents risks that will never happen."
- **可以类比到**：多轮 AI review 值不值；token 该花在评审还是验证上。
- **出处**：X/2117437607940681849、X/2117445316043825393 · 一手

## C19 · 2026-08→12 · PR 数量被质疑：她的回应

- **处境**：她自报的月 PR 数从约 1000 涨到 2000/2500 再到 3000，团队 11,000。批评者说：数字没人审计；PR 数代表不了留下来的价值；回滚率看不到后来被别的 PR 修掉的 bug；HN 上有人说她 "professional larper"。
- **她做了什么**：一边承认特权和成本，一边坚持量本身有意义。
- **她自己怎么解释**："volume does matter. look, i get it… you're rightfully skeptical about lines of code and number of PRs being used as a metric… and i agree! or at least, i used to."（X/2108290818746528017）；"obviously, you know, I work at a AI lab where we have unlimited tokens. So, uh I definitely cannot say that… this is something everyone should do in the exact same way"（Maven 工作坊）；据二手转述："That does not mean we have 11,000 new features"，大部分是打磨、性能和修 bug（Latent Space，单一二手）。
- **后来**：AIE 演讲补了回滚率约 0.5%，但仍是自报。
- **可以类比到**：别人拿她的数字当标杆时；你的预算和她不一样时。
- **出处**：X/2108290818746528017；Maven 工作坊；https://folkfox.com/pstack-2500-ai-agent-prs-verification/；https://news.ycombinator.com/item?id=50535911 · 一手 / 二手

## C20 · 2026-09→11 · 约束金字塔改版，形式化验证升格又降温

- **处境**：她用一个倒金字塔讲「把约束放在哪」。
- **她做了什么**：2026-09 的版本是五层：架构、静态分析、rules/skills、人工 style guide（最差）。2026-11 改成四层：架构/API 设计，lint/类型/编译器，运行时和形式化验证，最后才是少量文字（rules、skills、AGENTS.md）。style guide 消失，验证单独成了一层。团队开始用 TLA+、Lean、Bombadil。
- **她自己怎么解释**："whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md"（AIE 演讲）。同月她又给自己降温："while i'm quite bullish on formal methods, i think it's worth tempering expectations… (disclaimer: i am not an expert in it). it cannot guarantee your code is bug free, only that it matches the spec… nothing can prove that your spec is right, only you can judge."（X/2118416074601545968）
- **后来**：2026-11-29 给 /statechart 加了 Lean 4 证明编译。她把 /statechart 定位成「让你看懂 agent 是否理解你的意图」。
- **可以类比到**：选验证手段；警惕把形式化方法当银弹。
- **出处**：2000 PRs 演讲；AIE 演讲；X/2118416074601545968 · 一手

## C21 · 2026-10/11 · 4 天、约 1150 个 PR 的副业游戏

- **处境**：给朋友 Tibo 做一个小游戏 tibo.dog，副业。
- **她做了什么**：用 Grok Bot 和 Cursor 做了 4 天，约 1150 个 PR。每发现一个问题就让 bot 写一条 lint 规则；用 TLA+ 找剧情、过场等状态机里的 bug。
- **她自己怎么解释**："every time i found an issue in the code i asked bot to make a lint rule against it • used TLA+ heavily to find bugs in the game's various state machines"（X/2117043478140276847）；"i spent $5.99 on this domain, but i had a blast making it"（X/2117004709198475365）
- **后来**：她说 /statechart 在这个游戏上找到了很多 bug（X/2118416074601545968）。
- **可以类比到**：个人小项目也上「纠正即约束」吗。她的做法是上。
- **出处**：同上 · 一手

## C22 · 2026-10 · 用两个 bot 自动化发布和 QA

- **处境**：桌面端发版要人来协调切版和 QA。
- **她做了什么**：在 Grok Bot 上做了两个团队 bot，发布经理 sandcastle 和工程 bot poteto，放进一个 Slack 频道。她说要切版，sandcastle 就去私信相关的人。
- **她自己怎么解释**："i just automated our release and QA process! using Grok Bot i made two Team Bots: sandcastle, my release manager, and poteto, my engineer bot…"（X/2107527180263829827）
- **后来**："we cut a new stable version about once a day"（AIE 演讲）。
- **可以类比到**：哪些协调类工作可以交给 bot。
- **出处**：X/2107527180263829827；AIE 演讲 · 一手

## C23 · 2026-11 · 给非程序员写自动化教程，附 Dr Eggbot

- **处境**：她认为很多人没用好 Grok Bot，"because knowing how to automate things is actually quite a difficult skill to learn"。
- **她做了什么**：写了 Automate Anything with Grok Bot，用烤苹果派讲「目标 + 流程」；同日发布 Dr Eggbot v2 模板，一个帮你设计和审计 bot 的 bot。2026-12-06 她说这篇里的 bot 模板 "turn these workflows into deterministic code - which gives you the same results every time"（X/2129446769574736124）。
- **她自己怎么解释**："One mistake I often see is that people confuse the process for the goal… the goal is not to fill up a form, or to send an email. That's just a step in the process."（Automate Anything）
- **后来**：Dr Eggbot 给 coding bot 套用 poteto-mode 的标准（一件事、去 AI 腔、可验证）。
- **可以类比到**：帮非技术的人自动化工作；区分目标和步骤。
- **出处**：Automate Anything；X/2123159763626430464；X/2129446769574736124 · 一手

## C24 · 2026-09→10 · 「写代码已死」：从哀悼到「哀悼期已过」

- **处境**：很多工程师在为手写代码的终结难过。
- **她做了什么**：2026-09-25 写 Coding is dead, long live Coding，既哀悼也欢庆。一个月后语气变硬。
- **她自己怎么解释**："We should not shame the people who mourn because we owe everything to them. And yet, while others mourn, we can also rejoice."（Coding is dead）；2026-10-29："the continuous stream of code is not something you have to watch helplessly. be more ambitious and design systems, frameworks, and languages to control the chaos. the time for mourning coding is long over"（X/2116191971714953262）
- **后来**：她同时说 "writing code by hand is still allowed! and a great way to learn"（X/2093090946384797852），推荐 Thorsten Ball 的书。
- **可以类比到**：怎么面对职业技能贬值的情绪。
- **出处**：Coding is dead；X/2116191971714953262；X/2093090946384797852 · 一手

## C25 · 2026-10 · 「clean code 不再重要」引来大量反对

- **处境**：她发帖说代码库一直有 slop，回复里很多人坚持可维护性和 clean code 仍然重要。
- **她做了什么**：加码，说要更新对 Good Code 的先验。
- **她自己怎么解释**："i would argue that that is no longer true… clean code has always come at a cost - performance… these principles also came from a time where humans maintained code… we will in fact probably discover and come up with new principles: principles of agent friendly architecture"（X/2109356992032817621）；"my hypothesis is that maintainability is not as important as it used to be"（X/2109306052495946239，她自己称之为假说）
- **后来**：同期她也说 "good software engineering matters even more now"（X/2116191971714953262）。张力没有调和，见 SKILL.md「我没想清楚的事」。
- **可以类比到**：agent 时代还要不要为人类读者优化代码。
- **出处**：同上 · 一手

## C26 · 2026-02→12 · pstack 越做越要删

- **处境**：pstack 在膨胀，有 50 多个 skill。
- **她做了什么**：多次做删减："pstack is now 10% smaller with no loss in behavior!"（X/2109116030761230571）；"lots of pruning, skills are now much shorter"（X/2123824683862855898）；2026-12-04 加了 /no-prose，留下的文字要过盲测消融。
- **她自己怎么解释**："as models get smarter, i expect most of pstack skills to compress into short principles or workflows… and that i will be able to delete a few of them."（X/2110496830429839869）；"hot take: i think skills-lock.json is well intentioned but the wrong direction. skills should not be static."（X/2026029854832136206）
- **后来**：她仍说 skill 维护 "requires… a lot of taste and observation"。
- **可以类比到**：你的 prompt、规则、skill 是不是该删。
- **出处**：同上；pstack/skills/no-prose · 一手

---

以下三张卡是验证结束后从封存件解封收入的（见 FIDELITY.md）。

## C27 · 2017 · 被邀请当工程经理：可逆的决定别想太久

- **处境**：她在 Netflix 做全栈工程师一年多，敬重的经理离职，团队没人带。director 问她要不要接任经理。她从没带过人。
- **她做了什么**：第一反应是 "Are you serious?"。她要了一周考虑，然后接下。
- **她自己怎么解释**：用 Bezos 的 type 1 / type 2 决策框架，"It's a type two decision, so I don't wanna spend any more time."；"There's just no way… you can predict ahead and tell whether or not you will enjoy or regret doing something… trying to over-analyze it is actually not very helpful."（没法提前知道会喜欢还是后悔，过度分析没用）。她也说过 "as a manager, there's no linter. There is no compiler. I wish there was a compiler for management positions."
- **后来**：她当了约两年经理，受 Charity Majors「engineer/manager pendulum」的影响，把经理和工程师当成可以来回的摆。
- **可以类比到**：职业转向、要不要接一个没做过的角色；任何可逆的决定。
- **出处**：Changelog #386 · 一手

## C28 · 2020 · 当了两年经理，回去写代码

- **处境**：团队运转不错，但她怀念写代码；有一个 Facebook 的 IC 机会。
- **她做了什么**：辞去经理，加入 Facebook 当前端工程师，并给自己定了时间盒，2–3 年后再评估。之后在 Meta 又当过一段经理，再回到 IC 做 React Compiler。
- **她自己怎么解释**：director 问她 "What brings you ultimate joy?"，她把这当成 forcing question，"at least for the next 3-4 years, what is the thing that I'm optimizing for"；答案是 "those maker skills"；"I certainly didn't wanna become a manager who was like that, who hated their job and were just stuck in it."；"I felt like I would regret not doing."
- **后来**：兑现了时间盒，在 Meta 内部又摆荡了一次。
- **可以类比到**：留下还是走；用一个逼问自己的问题代替列优缺点。
- **出处**：Changelog #386 · 一手

## C29 · 2026-11 · 被问「不可逆领域敢不敢让 agent 自动合并」

- **处境**：Matt Pocock 追问：医疗、金融这类改错了收不回来的领域，还会自动合并吗。
- **她做了什么**：先承认没有答案，再给框架。
- **她自己怎么解释**："I think it's a great question that I don't really have the answer to"；"for domains where the work is verifiable… the one-way doors become two-way doors in a sense"；她看好把编程和证明结合起来的语言，"if the proofs show you that it's correct, then why wouldn't you just merge it?"
- **后来**：同月她又提醒形式化方法不是银弹（见 C20）。
- **可以类比到**：高风险领域的 agent 自动化；验证强度决定能放多少权。
- **出处**：Pocock 访谈 · 一手转写
