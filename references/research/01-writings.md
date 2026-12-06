# 01 · 著作与长文（Lauren Tan / @poteto）

> 采集日期：2026-12-06。范围：她本人写的长文（X Articles、Medium、React 官方博客、GitHub README）。X 短推不在此（另有 agent）。pstack 插件本体另有人读，这里只在她文章里提到时引用。
> 原文全文存于 `references/sources/articles/`（文件名带日期）。
> 标注：【一手】= 她本人署名的文字；【二手】= 别人写她。类别：〔她说〕〔她做〕〔别人说〕〔推断〕。

---

## A. 来源清单（共 24 篇/份）

| # | 日期 | 标题 / 位置 | 类型 | 本地文件 |
|---|---|---|---|---|
| 1 | 2016-04-21 | Route Closure Actions in Ember.js（Medium @sugarpirate） | 一手 | `2016-04-21-medium-sugarpirate-route-closure-actions-in-ember-js.md` |
| 2 | 2016-04-21 | Declarative Templating in Ember with Composable Helpers | 一手 | `2016-04-21-medium-…composable-he.md` |
| 3 | 2016-06-17 | Bringing Ecto Changesets into Ember.js | 一手 | `2016-06-17-…ecto-changesets…md` |
| 4 | 2016-06-28 | Component dependency injection in Ember.js | 一手 | `2016-06-28-…md` |
| 5 | 2016-08-12 | Rise From the Ashes — Incremental APIs With Phoenix | 一手 | `2016-08-12-…md` |
| 6 | 2017-05-30 | **I Am Still Learning**（个人经历长文） | 一手 | `2017-05-30-medium-sugarpirate-i-am-still-learning.md` |
| 7 | 2017-10-11 | Skeleton Screen Loading in Ember.js | 一手 | `2017-10-11-…md` |
| 8 | 2018-02-26 | **An Engineer's Guide to Communication**（Art of Engineering） | 一手 | `2018-02-26-…communication.md` |
| 9 | 2018-02-28 | **Commit to Commit** | 一手 | `2018-02-28-…commit-to-commit.md` |
| 10 | 2018-10-28 | Exploring the Strongly Typed Graph（Netflix 时期，GraphQL/类型） | 一手 | `2018-10-28-…strongly-typed-graph.md` |
| 11 | 2024-10-21 | React Compiler Beta Release（react.dev，单独署名） | 一手 | `2024-10-21-reactdev-react-compiler-beta-release.md` |
| 12 | 2025-10-07 | React Compiler v1.0（react.dev，与 Joe Savona、Mofei Zhang 合署） | 一手（合著） | `2025-10-07-reactdev-react-compiler-v1.md` |
| 13 | 2026-02 | poteto/noodle README（2026-02-22 建仓） | 一手 | `readme-poteto-noodle.md` |
| 14 | 2026-02-27 | poteto/brainmaxxing README + brain/principles.md（16 条原则） | 一手 | `readme-poteto-brainmaxxing.md`、`2026-02-brainmaxxing-brain-principles.md` |
| 15 | 2026 | poteto/how README | 一手 | `readme-poteto-how.md` |
| 16 | 2026-05-25 | **How I Use Cursor**（X Article，pstack 开源宣言） | 一手 | `2026-05-25-x-article-how-i-use-cursor.md` |
| 17 | 2026-06-24 | **Loops You Can Trust**（X Article，核心长文） | 一手 | `2026-06-24-x-article-loops-you-can-trust.md` |
| 18 | 2026-08-19 | "i shipped 1000 PRs last month"（X 长帖，被学习站当文章收录） | 一手 | `2026-08-19-x-post-shipped-1000-prs.txt` |
| 19 | 2026-08-31 | **The Complete Guide to pstack Pt. 1 — Verification is all you need** | 一手 | `2026-08-31-x-article-complete-guide-to-pstack-pt1.md` |
| 20 | 2026-09-09 | **The Complete Guide to pstack Pt. 2**（研究/规划/原型/架构） | 一手 | `2026-09-09-x-article-the-complete-guide-to-pstack-pt-2.md` |
| 21 | 2026-09-25 | **Coding is dead, long live Coding** | 一手 | `2026-09-25-x-article-coding-is-dead-long-live-coding.md` |
| 22 | 2026-11-18 | **Automate Anything with Grok Bot**（面向非技术用户 + Dr Eggbot） | 一手 | `2026-11-18-x-article-automate-anything-with-grok-bot.md` |
| 23 | 2026 | verification-skill-example README、hiring-without-whiteboards README + RECOMMENDATIONS | 一手 | `readme-poteto-verification-skill-example.md` 等 |
| 24 | 2026-10-17 | Matt Van Horn: "Who Is Lauren Tan, aka Poteto?"（X Article，传记式长文，引用大量她的原话） | **二手** | `2026-10-17-x-article-mvanhorn-who-is-lauren-tan-SECONDHAND.md` |

抓取方法：X Articles 通过公开 `api.fxtwitter.com` 拿到 article blocks 转 markdown；Medium 通过公开 RSS；react.dev 通过 GitHub 源码仓库；README 通过 `gh api`。
文章索引参考：非官方学习站 https://pstack.ganhai.cloud/en/from-poteto/ （列出她 7 篇 X Article，确认没有遗漏）。

---

## B. 她做过的事（时间线，过去时叙事）

〔她说/她做，一手为主；标注二手处〕

- **少年—大学（新加坡→澳洲）**：15 岁左右开始用 Photoshop 自学网页设计（二手：mvanhorn 引 EmberConf 2015）。在澳洲读了 3 年职业设计学校，再去 Monash 读金融；"The only programming I had ever done was over-engineered Excel spreadsheets and some HTML and CSS"（一手，I Am Still Learning, 2017）。React Conf 2024 自我介绍里也说用 Excel/VBA 入门（二手转引）。
- **大学毕业后创业失败**：和合伙人都不会写代码，花积蓄雇外包，"They didn't come through. Neither did our savings."（一手 2017）。二手补充：项目名 ThePriceGeek，月入峰值约 $1,000（mvanhorn 引 The Changelog 2020，未核实）。
- **第一份工作 & 写博客学 Ember**（墨尔本）："My blog is the best thing I have ever done for my career."（一手 2017）。因为博客被 EmberConf 组织者找来演讲，2015、2016、2017 连讲三届。
- **2015 去 Boston 加入 DockYard**（Ember/Elixir 咨询公司），"remains one of the best places I've worked at"。期间写了 ember-changeset（受 Elixir Ecto 启发，文 #3）、Phoenix 增量替换 API 的 terraform（文 #5）。
- **2016 进 Netflix**：面试前很怕——"I don't have a CS background. I can't balance a binary tree to save my life."（一手 2017）。后做了 Talent Innovation Engineering 团队的工程经理，"I hired and lead an 11 strong team"（一手 2017）。ai.engineer 简介（二手）说她先带 Studio Programming 工程团队，再进 UI Engineering 管理，2020 回到写代码。这段时期写了 hiring-without-whiteboards（现 5.4 万星）。
- **2020 加入 Facebook/Meta React 团队**（二手：Dan Abramov 邀请）。先原型化 React Server Components 并给 Relay 加支持（二手 ai.engineer）；随后参与 React Compiler 重写——"Joe Savona, Sathya Gunasekaran, Mofei Zhang, and Lauren Tan worked through our first rewrite, moving the compiler's architecture into a Control Flow Graph (CFG) based High-Level Intermediate Representation (HIR)"（一手合著 v1.0 博文）。2024-10 独立署名 Beta 发布文；2025-10 合署 v1.0。中间又回去做过一段管理（二手）。当时 X 账号是 **@potetotes**（react.dev 署名链接）。
- **2025 末—2026 初离开 Meta，倦怠，休一个月**：二手引她 2026-07 推文："i knew i wanted to leave meta as early as last year… every hour spent there felt like agony"。休息期间"burnt out → start a new side project"（一手，访谈），做了 **noodle**（Go 写的 skill-based agent 编排器，2026-02-22 建仓）和 **brainmaxxing**（2026-02-27，"stupid simple persistent memory"，markdown/Obsidian vault + reflect/ruminate/meditate 学习循环 + 16 条工程原则）。〔推断〕这就是 pstack 的前身：pstack 的 principle-* 技能名大多直接来自 brainmaxxing 的 16 条。
- **2026-03 底加入 Cursor**："Since joining at the end of March"（一手 How I Use Cursor）。本该去 cloud agents 团队，入职第二天被经理拉去救 Agents Window（内部代号 glass）性能："oh and btw, glass launches in a few days. good luck"（一手 Loops）。她先手工看 DevTools，然后写了 `/control-glass`——第一个验证 skill；再做了 Slack 机器人 Benny（triage→repro→fix 自动化）；做 StyleX 迁移（近 40 万行 PR，CSS 从 3 万行缩到约 6000 行）。
- **2026-05-25 开源 pstack**（Cursor marketplace，后进入 cursor/plugins）。
- **2026-08 Cursor 并入 SpaceX AI；Grok Bot 8-11 发布**，她成为 Grok Bot 工程负责人（二手 Peter Yang 称 "lead engineer"）。原型是 vibe-coded 的"8 个至少一万行的 god file"（一手访谈），她用 600+ 个 PR 把它重构到自研框架 **Dune**。
- **PR 量**：2026-07 约 1000、8 月约 2000、9 月 2500（一手 X 帖/文章），11 月 AIE 演讲说"上个月 3000"，团队月 11,000、回滚率约 0.5%。
- **2026-11-18** 发 Dr Eggbot v2 模板（见 E 节）。现 GitHub bio："Software Engineer @xai-org & @react compiler core team"——仍挂 React Compiler 核心团队。

---

## C. 反复出现的论点（按出现频次排序）

### C1. 瓶颈是验证；"Verification is all you need"
- 〔她说〕"The bottleneck with agents is verification. Agents can write a large amount of code quickly. Making sure it's all correct is exceedingly difficult."（How I Use Cursor, 2026-05）
- 〔她说〕"Verification has become the limiting step, or long pole of software development"（Loops, 2026-06）——用 Andy Grove《High Output Management》的"三分钟煮蛋早餐工厂"作比：蛋最慢，烤面包再快也不会让早餐早到。
- 〔她说〕"if an agent can't verify its own work, nothing else matters. You remain the bottleneck, and your whole day will be spent babysitting your agents."（pstack Pt.2）
- 〔她说〕验证 skill 要当"critical infrastructure"维护，"You may even want to put an oncall rotation on it"；"Done well, you will 100-1000x your whole team's output."（Pt.1）
- 〔她说〕技术栈选择要服从可验证性："I would unironically suggest building your own rich debugging tools, or even choosing a different tech stack… The harder your tech stack is to debug and control, the more difficult it will be to use agents productively."（Pt.1）

### C2. 先深后广：信任先于并行
- 〔她说〕"If you want to go fast, go deep first."（How I Use Cursor 小标题；pstack README 同句）
- 〔她说〕"Naive parallelization just makes them write slop faster." / "Trying to parallelize agents you don't trust yet is a huge waste of tokens and introduces more slop into your codebase."
- 〔她说〕"It's agent orchestration, but applied depth first rather than breadth first."
- 〔她说〕Loops 结尾五步清单（原文）：
  1. Do the work by hand first, so you know what good looks like.
  2. Give agents the same tools and signals you use.
  3. Make every stage prove its work and stop when it doesn't meet the bar.
  4. Read the transcripts and turn recurring failures into tools, skills, or evals.
  5. Make loops autonomous only after it earns your trust.

### C3. 管理学视角：agent = 失忆的聪明新员工
- 〔她说〕"Agents are like new hires in a constant state of amnesia and idiocy. They don't remember what you tell them, and they never really learn anything new… They're capable yet stupid, and very teachable."（How I Use Cursor）
- 〔她说〕"treating agents like brilliant new hires with amnesia. What surprised me was just how similar managing a team of agents is to managing people."（Loops）
- 〔她说〕"managerial leverage"（Grove）："humans can do the work once by authoring reusable skills and tools, and increase the output of your whole agent team."
- 渊源〔她做〕：2017 年 Netflix EM 时写的《Commit to Commit》《Engineer's Guide to Communication》已在讲信任、承诺、"informed captain"、"disagree and commit"。

### C4. 确定性 vs 判断：能脚本化就别让 agent 想
- 〔她说〕"If a script can do it deterministically, use the script. Agents are useful for the fuzzy parts: choosing hypotheses, interpreting evidence, and deciding when something needs human judgment."（Loops）
- 〔她说〕**Build the Lever**："Do the first unit by hand to learn the recipe, then have the agent write a codemod for the mechanical parts and a checker that proves the output." / "When I see one repeatedly doing something by hand, I have it write the tool or skill it wishes it had. Every future run inherits it."
- 〔她说〕验证 skill 里放 CLI 而不是只放 markdown："we prefer to give agents tools rather than just markdown"（Pt.1），并列了 agent 友好 CLI 的六条属性（易组合、Ousterhout deep modules、破坏性命令有 `--dry-run`、子命令渐进披露、错误信息告诉 agent 该怎么做、机器可读输出）。

### C5. 展示证据，不要解释："show me your work"
- 〔她说〕"'I fixed it' isn't good enough. Show me the failing test and the passing test. Show me the before and after video… If the fix merged, run it again on main and show me that too."（Loops）
- 〔她说〕"Artifacts, like screenshots or videos, beat a plausible sounding explanation which may be wrong."
- 〔她说〕"every stage can stop the line"——triage 可以判定不是 bug、repro 可以复现失败、fixer 可以判定太冒险，"Those are all useful outcomes because they keep bad work from flowing into the next stage"。
- 〔她说〕"catch defects at the lowest value stage"（StyleX 迁移教训，Grove 术语）。

### C6. 不相信抽象计划：用代码做计划
- 〔她说〕"in pstack, I cheekily said that 'I don't believe in planning'. The truth is that I do plan, but I do so through code."（Pt.2）——pstack README 原句（二手转引）："i don't believe in planning. the best spec is code."
- 〔她说〕"most harnesses that have plan modes tend to over-specify implementation details and under-specify everything else."
- 〔她说〕"abstract plans only give you the illusion of progress. A long and lengthy plan makes it look like you and your agent were very productive, but it's probably lacking in substance."
- 〔她说〕"I never bother with reviewing abstract plans adversarially. The agents start hallucinating theoretical risks…"
- 替代：README-driven development（写 Dune 时先写教程）、prototyping playbook（"Prototyping is planning, but with code"）、/architect（多模型并行出类型签名草图 → 异模型交叉评审 → 实现 → 错了就扔）。
- 经验判据〔她说〕："If the same workaround appears across unrelated call sites, or if the types require escape hatches like `any` or forced casts, that is empirical proof that the architecture is wrong."

### C7. 代码库就是记忆
- 〔她说〕"Personally, I think your codebase is the ultimate form of memory. Code is a projection of the decision making you and your team have made"（Pt.1）
- Feature Map = "a form of 'materialized memory'"（她自创说法）。
- 〔推断〕这与 2026-02 她自己做的 brainmaxxing（markdown vault 记忆）形成了自我修正：从"给 agent 单独建脑"转向"代码库+skill 内嵌的 feature map 才是记忆"。

### C8. 间接提问：让 agent 用自己的话复述
- 〔她说〕"Instead of telling the agent exactly what I want, I try to draw it out of the agent instead - in its own words."（Pt.2）例："/poteto-mode read this slack thread. restate in your own words and in plain english what you think the underlying issue is"
- 三个理由：压缩噪音、早发现误解、"I haven't potentially led it down the wrong path by stating my own assumptions"。
- 〔她说〕"This is the art of supervising someone smarter than you"——她承认最新模型"able to write code better than you or I can"。
- 同一手法迁移到给非技术用户的 Grok Bot 教程："restate what you think my goal and process is in simple English"（Automate Anything）。

### C9. 目标 vs 流程
- 〔她说〕"One mistake I often see is that people confuse the process for the goal… the goal is not to fill up a form, or to send an email. That's just a step in the process."（Automate Anything, 2026-11）
- 〔她说〕"Automation is really just a way of thinking that anyone can learn… a goal, and a process."

### C10. 对"写代码之死"的态度：哀悼 + 欢庆
- 〔她说〕"Coding is dead, but yet coding still lives on in the weights of the models we now use"；"We should not shame the people who mourn because we owe everything to them. And yet, while others mourn, we can also rejoice."（2026-09-25）
- 〔她说〕"as a self taught programmer, I am thrilled at the thought of more people discovering the joy of building things."
- 〔她说〕"What I used to be limited in by my own ability, I can now will into existence if I can figure out the right incantations"——"incantations"（咒语）是她描述 prompt 的词。

---

## D. 自创/惯用术语表

| 术语 | 含义 | 出处 |
|---|---|---|
| **pstack**（potato stack） | 她的 skill 合集；名字戏仿 Garry Tan 的 gstack（同姓无亲戚） | How I Use Cursor；访谈 |
| **/poteto-mode**（内部叫 /lauren-mode） | 高阶路由 skill，按任务挑 playbook | 1000 PRs 帖 |
| **Feature Map** | 从用户视角列出所有功能、怎么到达、怎么驱动的 markdown 地图，"like a site map" | Pt.1 |
| **materialized memory** | feature map/代码库作为记忆的说法 | Pt.1 |
| **Build the Lever** | 先手做一个单元学配方，再让 agent 写 codemod + checker | Loops / pstack 原则 |
| **stop the line** | 每个阶段都有权叫停（借丰田/Grove） | Loops |
| **limiting step / long pole** | 验证是限速步骤 | Loops |
| **managerial leverage** | Grove 概念移植到 agent | Loops |
| **go deep first / depth first orchestration** | 先深后广 | How I Use Cursor |
| **Full Autopilot** playbook | agent 全程自主拥有、验证、发货 | 1000 PRs 帖 |
| **outer loop / inner loop** | Grok Bot 拉外部上下文（Slack/X/Linear）= 外环；cursor 项目/云 agent 写代码 = 内环 | 1000 PRs 帖；访谈 |
| **farm context** | 用 bot routines "种/收"上下文 | 1000 PRs 帖 |
| **indirect prompt / in your own words** | 让 agent 复述 | Pt.2 |
| **the art of supervising someone smarter than you** | — | Pt.2 |
| **Dune** | Grok Bot 自研的 Electron 客户端框架，"designed for agents to write" | Pt.2；演讲 |
| **gardener / Grok Bot's gardener and maintainer** | 她对自己角色的称呼 | Pt.1 |
| **slop artist** | 贬义，"i don't want to ship like a team of twenty slop artists" | pstack README（二手转引）|
| **coding machines** | 前公司对超高产工程师的叫法 | AIE 演讲 |
| **Dr Eggbot** | 帮你设计/审计 bot 的 bot | Pt.1；Automate Anything |
| **Benny** | Cursor 内的 Slack 修 bug 机器人（狗头像） | How I Use Cursor |
| **Matcha** | 她的 eng lead bot，只拆任务不干活（二手 Peter Yang）| Behind the Craft |

---

## E. 「dr eggbot」是什么（已查清）

- 〔她说，一手〕"I also recommend adding Dr Eggbot, my bot that helps you create high quality bots, to your roster. Dr Eggbot ships with pstack. It'll teach coding bots how to use it, and it can also make non-coding bots with the same rigor."（pstack Pt.1, 2026-08-31）
- 〔她说〕"I taught everything I know about automating work to Dr Eggbot… Dr Eggbot is a bot designer - it will create high quality bots for you."（Automate Anything, 2026-11-18）
- 〔她说，X 帖〕2026-11-18："There's also a new Dr Eggbot v2 bot template that you can install. It comes with new skills that help with automating your work and life. It's different from the old template, so reinstall this one and ask the old eggbot to transfer anything you want to preserve in the new bot!" https://x.com/poteto/status/2123159763626430464
- 〔别人说〕Grok Bot 第三方市场页（botsnbeans / grokbot.dev）：它问几个偏好问题后用 CreateAgent 创建别的 bot；给 coding bot 套用 "poteto-mode bar (one job, unslopped, verified)"。Peter Yang 播客章节标题："Dr. Eggbot, a bot that designs and audits your bots"。
- 结论：Dr Eggbot 是 Grok Bot 平台上的一个**官方模板 bot（bot 设计师/审计师）**，把她的自动化方法论（目标→流程→自我改进→routine）+ pstack 打包成可安装模板。名字〔推断〕是 egg（呼应"三分钟煮蛋"/食物系命名，Sonic 的 Dr. Eggman 谐音）+ bot。
- 「写过一篇文章附 bot 模板把工作流变确定性代码」〔推断〕最可能指 **Automate Anything with Grok Bot**（2026-11-18，与 Dr Eggbot v2 模板同日发布）；但该文本身讲的是"目标+流程+让 bot 自我改进+routine"，"变确定性代码"的说法更贴近 Loops You Can Trust 的 "If a script can do it deterministically, use the script" 与 Build the Lever。Loops 也附了开源的 Cursor Automations 示例 skill（"I am also open sourcing example skills that you can use as references for your own Cursor Automations"）。两篇都可能，未能唯一确定。

---

## F. 文风观察（写作 DNA）

- **长文是正常大小写**，不是推文那种全小写；推文/README 才小写（"i shipped 1000 PRs…"）。
- 开头常用**场景/故事钩子**：三分钟煮蛋（Loops）、"I need to get something off my chest. Before my interview @cursor_ai, I had never actually used Cursor."（How I Use Cursor）、"To my friends mourning…"（Coding is dead）。
- **自嘲与粗口点到为止**："Well, shit." / "Was I about to speedrun getting fired?" / "resign myself to the permanent underclass" / "my BS meter kept going off"。
- **食物/厨房比喻是主轴**：Michelin stars、head chef、"sharpening my knife"（Pt.2 原话："I had to first spend some time sharpening my knife, by creating the /technical-writing skill"）、apple pie 食谱（Automate Anything）。昵称 potato，例子 bot 也叫 Potato。
- **大量引用书和人**：Andy Grove《High Output Management》、Thorsten Ball（"Italian shoe makers… look at your feet"）、Boris Cherny 的 "latent demand"、John Ousterhout deep modules、Diátaxis、Conway's law（2018）、Patrick Lencioni（2018）、Karpathy auto research。
- **以数字背书**：PR 量、回滚率 0.5%、CSS 3 万→6000 行；2024 Beta 文："only about 8% of React pull requests used manual memoization and that these pull requests took 31-46% longer to author"——早在 Meta 就用数据科学支撑工具决策。
- 结尾固定 "Thanks for reading!"，且常带一个可复制的 prompt 模板（`> /poteto-mode …`）。
- 2017-2018 Medium 带 emoji 和"Thanks for reading! 😊"，语气更温和、更个人；2026 文风更自信、更"带货"（Cursor/Grok Bot 产品推荐贯穿全文）。

---

## G. 改口 / 演变的地方

1. **"software factory / dark factory"**：How I Use Cursor（2026-05）还说 "true agent parallelism, like in a dark factory for software, might be possible" 并称 Benny 为 "This factory"；Loops（2026-06）改用 "Michelin stars / head chef"；后续演讲公开说 "I'm not a fan of the term software factory"（见 02）。
2. **worktree**：Loops（2026-06）讲"I quickly had to add worktree support"；Pt.1（2026-08）明确 "I would recommend against doing this… there's a far better way!"（云 agent）。〔推断〕立场随她所在公司产品（Cursor cloud agents）同步转向。
3. **记忆**：2026-02 brainmaxxing 主张 markdown vault 记忆；2026-08 Pt.1 说"your codebase is the ultimate form of memory"。
4. **原则集演变**：brainmaxxing 16 条（含 cost-aware-delegation、serialize-shared-state-mutations）→ pstack 24 条（删 cost-aware-delegation，改为 separate-before-serializing-shared-state，新增 attack-the-premise、build-the-lever、explain-the-number、laziness-protocol、minimize-reader-load、model-the-domain、type-system-discipline、test-behavior-not-implementation、sequence-verifiable-units 等）。
5. **对 Claude Code 的评价**：How I Use Cursor 说在 Meta 时 "Claude Code was explosively taking off. I even paid for a personal $200 a month plan"，但批评其 compaction 慢、"the model just got super dumb after compaction in cc"、"its simplicity tends to drive people to want to build their own abstractions"；同时她自己 2026-02 就在 cc 上做了 orchestrator（noodle）——后来自我否定："every agent workflow I had used was focused on the wrong thing. Running multiple CLIs in a GUI was missing the point entirely."
6. **对 AI 的总体态度**：二手（mvanhorn 引 React Conf 2025）她在 2025-10 说 "the best use of AI is really as a pair… and not a tool to just replace the act of writing code, or worse, outsourcing your thinking"；10 个月后月发 2000+ PR、"I don't really look at the code anymore"（02 访谈）。**原话未能一手核实**。

---

## H. 和先验不一样的地方

**推翻**
- 先验第 5 条"写作直接、口语化、小写字母风格"：长文是规范大小写、结构化（小标题+编号清单+prompt 模板），小写只出现在推文/README。
- 先验"2025 年前后离开 Meta"：更准确是 2026 年初（2026-03 底入职 Cursor，之前休息一个月，2026-02 在做 side project）。
- 先验"不确定是 Cursor 还是 xAI"：两者都对且有先后——Cursor（2026-03）→ Cursor 被并入 SpaceX AI（2026-08）→ Grok Bot 工程负责人，GitHub 现写 @xai-org。
- 先验第 3 条"偏『小而深』团队与个人技艺"：她追求的是**巨量吞吐**（月 3000 PR）+ 质量，用管理学框架看 agent 团队；"深"指的是 rigor 而非小团队。不过她确实说过不想"become like Meta… 10,000 person engineering org"（见 02）。

**加深**
- 先验第 1 条"编译器思维：隐式约定→可检查规则"：完全成立并扩展为全局方法论——每次纠正 agent 都应变成 lint/类型/API 约束而不是一句 AGENTS.md；类型收窄（type narrowing）是她自述的思想来源（见 02）。
- 先验第 4 条"对 AI 乐观但强调人把控"：加深为"人仍对结果负责（your name is on it）"，人的工作转为设计环境、采样品尝、修系统。

**新增**
- 管理学是第一透镜（Netflix EM 两段经历 + Grove《High Output Management》），不是编译器。
- "验证是限速步骤"、"show me your work / artifacts beat explanations"、"stop the line"。
- "我不相信计划，用代码计划"；README-driven development；prototyping 即 planning。
- 食物/厨房比喻系统（三分钟煮蛋、米其林厨房、磨刀、苹果派）。
- 无 CS 学位、金融出身、Excel/VBA 入门、"我还在学习（Ancora imparo）"、靠写博客和 X 获得每一份工作。
- hiring-without-whiteboards：反 CS 琐碎题面试，本人"can't balance a binary tree"。
- 非技术用户导向（2026-11 Automate Anything 是写给小商家/普通人的）。

## I. 没查到的维度

- EmberConf 2015/2016/2017、TSConf 演讲的文字稿（只知道讲过；TS 类型收窄演讲她在访谈里自述）。
- dev.to、个人站（poteto.github.io 只有 README）——未发现她的长文。
- Cursor 官方博客 / xAI 博客上她署名的文章：未发现。
- pstack Pt.3：她 Pt.2 结尾说 "stay tuned for Part 3"，截至 2026-12-06 未见。
- The Changelog 2020 播客（二手提及，未找到页面）。
- React Conf 2025 "AI as a pair" 原话（只见二手引述）。
- 她的 X 长帖 "thank-you to X at 50K"（2026-08-24，二手提及；属推文路，未采）。
