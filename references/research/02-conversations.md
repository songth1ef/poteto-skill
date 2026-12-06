# 02 · 长对话：演讲、工作坊、访谈（Lauren Tan / @poteto）

> 采集日期：2026-12-06。yt-dlp 被 YouTube 的 "Sign in to confirm you're not a bot" 拦截（未绕过），转写全部来自公开的第三方字幕/转写页（YouTube 自动字幕或 ASR），会有错词（如 "potato"=poteto、"PAC/Pystack"=pstack、"Grockbot/Graph Bot"=Grok Bot、"Incursor"=in Cursor）。
> 全文存于 `references/sources/transcripts/`。
> 标注：【一手】= 她本人口述（转写）；【二手】= 页面摘要/别人转述。类别：〔她说〕〔她做〕〔别人说〕〔推断〕。

---

## A. 来源清单（6 份有转写 + 3 份仅摘要）

| # | 日期 | 场合 | 时长 | 可信度 | 本地文件 / 链接 |
|---|---|---|---|---|---|
| T1 | 2024-05（React Conf 2024） | 演讲 "Forget About Memo"（Blue Sky 现场接入 React Compiler） | ~30 min | 一手（自动字幕） | `2024-05-reactconf-forget-about-memo-lvhPq5chokM.txt` · https://www.youtube.com/watch?v=lvhPq5chokM |
| T2 | 2026-08-12 | Maven 工作坊，主持 Colin Matthews（Grok Bot 发布次日）"how do you trust agents" | ~60 min | 一手（自动字幕） | `2026-08-12-maven-workshop-colin-matthews-trust-agents-Cmoh-yR-usA.txt` · https://www.youtube.com/watch?v=Cmoh-yR-usA （被多频道转载，如 ONeM6YDmvqA、jLKQp4SgGr0 韩文字幕版；二手称合计约 87 万播放） |
| T3 | 2026-09-21 发布 | "How I Shipped 2000 PRs Last Month"（原定 Cursor Compile London 的演讲，改为 X 上免费发布；二手称 394 万播放） | ~38 min | 一手（第三方转写） | `2026-09-21-talk-how-i-shipped-2000-prs-compile-london-NjoZoUm85x0.txt` · https://www.youtube.com/watch?v=NjoZoUm85x0 |
| T4 | ~2026-11 | AI Engineer 演讲 "All Code Is Slop (Except Mine)" | 17:31 | 一手（自动字幕）+ ai.engineer 编辑改写版（二手） | `2026-11-aie-all-code-is-slop-except-mine-VERBATIM.txt`、`…-EDITORIAL-aiengineer.txt` · https://www.youtube.com/watch?v=O_zcc6Xl12g |
| T5 | ~2026-11（T4 之后约 10 天） | **Matt Pocock** 直播访谈（围绕 T3 的 Q&A；"skill Mount Olympus"） | 65 min | 一手（ASR，说话人未分离） | `2026-11-interview-matt-pocock-trust-ladder.txt` · https://sozai.app/transcript/lauren-tan-30-ai-agents-ship-prs/ |
| S1 | 2026-09-27 | Peter Yang《Behind the Craft》"We Built Grok Bot. Here Are Our 14 Best Bots"（与设计负责人 Peng Zheng） | ~45 min | 二手（付费墙，仅章节与摘要） | https://creatoreconomy.so/p/grok-bot-team-14-best-bots-peng-zheng-lauren-tan |
| S2 | 2025-10 | React Conf 2025 keynote（React Compiler 1.0 发布，与 Joe Savona、Mofei Zhang） | — | 二手（仅 mvanhorn 转引一句） | — |
| S3 | 2026-09-15~17 | Grok Bot Galaxy 72 小时直播（与 Matt Palmer、Roshan Sadanani "从零建公司"） | 72h | 二手 | mvanhorn 文 |
| S4 | — | 学习站视频目录（B 站合集）确认以上 T2–T5 为她全部主要长视频 | — | 索引 | https://pstack.ganhai.cloud/en/from-poteto/videos/ |

主持人识别〔推断，高把握〕：T5 主持人说自己 "did a drama degree"、"releasing a course"、有 "grill me" "wayfinder" 技能，她回答 "how much do you trust, you know, me and Matt"——即 Matt Pocock（B 站标题亦为 "Matt Pocock × poteto"）。

---

## B. 她讲过的经历（用于叙事，过去时）

- **2026-03 底入职 Cursor 的第一周**（T2/T3/T5 反复讲同一个故事）：本该去 cloud agents 团队，因有 React 经验被拉去救 Agents Window 性能，"agent window is going to launch in like a week"。她手工看 flame graph 和 heap snapshot，agent 也看不懂——"I would take a screenshot… send it to it and it be like, 'Yeah, it kind of looks like this'… confidently state like it's this thing… turns out that's not the actual thing."（T2）。自称 "I was the meat proxy between my agent and chrome dev tools"（T5）。于是写了 **control-glass**——"the first skill I built when I joined cursor"。
- 〔她说〕T3 的版本："It was so manual… I just got really frustrated and started to think about, you know, wait, we have agents, what am I doing?"
- **入职前**：在 Meta 倦怠后休一个月——"what do you do when you're burnt out? You go and start a new side project."（T5）。当时（2026-01/02）大家都在终端里自建 orchestrator，"I was a bit nerd sniped by that"；做的 skills 和 brain 目录"still open source… potato/noodle"（T5）。入职 Cursor 后"I sort of abandoned my personal skills because I didn't think they'd be relevant anymore"，后来发现验证相关的经验依然适用。
- **pstack 怎么来的**："I honestly actually never set out to build PAC. It just started with a bunch of skills"（T2）——每发现一个 agent 失败模式就写一个 skill："stop hallucinating actually go and search up, look up the code, use a lot of sub agents… stop guessing."（T2）
- **发现 agent 不读代码**："when I looked at the actual tool calls, I noticed it wasn't actually reading the code that I thought should be affected. And that made me just extremely suspicious."（T2）
- **Feature map 的起因**：Slack 反馈常是"一张截图 + 三个问号"，agent 能跑 app 但不知道用户指的是哪里（T2/T3）。
- **Grok Bot 重构**：原型 "vibe coded very quickly. Humans were not reading the code at all"（T2）；"the very first couple of versions of Grockbot were composed of like eight god files which were like at least 10,000 lines long"（T5）；"over 600 PRs… when I refactored all of Grockbot to this new architecture"（T2）。
- **第一次开"暗工厂"**："the very first day I turned on the sort of dark factory, it was very scary… What if I break something overnight? …it took a lot of bravery"；现在"I'm sleeping so much better now"（T5）。
- **"超过 10 个 chief of staff"**：一个管桌面端性能、一个修用户报的 bug、一个"exploring rewriting it in a different language just for fun… what if… it was like a native app. It's just a toy."（T5）
- **团队效果**（T4）：团队月 11,000 PR、十月 227 人至少提过一个 PR、回滚率稳定在约 0.5%、启动/打字/开切聊天均比发布时快；"we cut a new stable version about once a day"。
- **非工程师也在提交**："our PMs… often times they will just say oh here's a bug I fixed it can you look at it and then I'll go review it and actually it's just perfect. I'm like okay stamp."（T2）
- **2024 React Conf**（T1）：现场把 React Compiler 接到 Bluesky，演示 "dislike button" 故意违反 Rules of React；开场让观众每次她喝水就鼓掌。

---

## C. 反复出现的论点（口头版，带原话）

### C1. 一切归结为信任（trust ladder / trust curve）
- 〔她说〕"you can't go to a 100 agents… spawn 100 agents when you don't even trust the output of one agent"（T2；二手称这是她被引用最多的一句）
- 〔她说〕"I think there's really no shortcut for going from here to there because this is really about your personal level of trust in agents"（T2）
- 〔她说〕"some people like to call this a software factory. Uh but I like to keep it simple and I think of it as all about trust. Not blind trust but investing in your agents environment so you can trust that your agents are going to do the right thing."（T4）
- 〔她说〕"trust to me is really about trust in your own tools."（T5）
- 管理类比〔她说〕："if I'm an a manager… and I don't trust them then the mode of operation I'm going to be in is going to be like micromanagement"（T2）

### C2. 验证是最重要的 skill（"hands and eyes"）
- 〔她说〕"the most important skill that you should have in your toolbox when you work with agents is verification… it doesn't guarantee your agent writes good code uh but it allows them to at least write correct code"（T2）——**区分"正确"与"好"**：验证管正确，pstack 其他 skill 管质量（T3 同义："verification's really about correctness… But it doesn't tell you much about… the performance or the code quality"）。
- 〔她说〕"you can sort of give your agent uh hands and eyes in a way that's the the analogy I like"（T5）
- 〔她说〕"the most important part of a loop that allows it to be a loop is the verification part"（T5）
- 〔她说〕"if you don't have a verification skill, you are the verifier, right? You you're the bottleneck."（T2）
- 〔她说〕"most of my token usage goes to verification"（T4，引 Cindy Sridharan 70% 的说法并表示"tracks with what I see"）；"we are entering a golden age of software testing and verification because agents let us test everything to a much greater degree than used to be economical."（T4）

### C3. 倒金字塔：确定性约束优先，散文（prose）垫底
- T3 版（2026-09）是五层：codebase/架构（让错误"categorically impossible"）→ 静态分析（lint、编译器诊断、CI）→ rules / Bugbot / skills（软约束）→ 人工 style guide（最差）。
- T4 版（2026-11）重排为四层："The first two layers are deterministic… good API design, architecture, refactoring, or using lint rules, type systems, compilers… Verification, both runtime and formal… And then finally, you want to layer with a little bit of prose. So, things like rules, skills, agents.md, things that require judgment."——**验证被提进金字塔、style guide 消失**（演变点）。
- 〔她说〕"whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code"（T4）
- 〔她说〕"if you only have rules and bug ball and skills and a style guide for your code… it's only a matter of time before your code base looks like complete trash. I'm sorry to say that"（T2）
- 〔她说〕"the worst place to be in is if you are stuck in code review land where you actually enforce all of the constraints… Every time you have to do that, you should consider that as a code smell… how do I turn this into a lint rule? …Or how do I even categorically eliminate this problem uh entirely?"（T2）
- 〔她说〕"if you write a lint rule, you can at least stop the bleeding"（T3）

### C4. 让最短路径成为正确路径
- 〔她说〕"agents… tend to take shortcuts. Uh they tend to do the easy thing… how do I make the easy thing the right thing?"（T5）
- 〔她说〕"one of the key principles I have for this framework is like the shortest the shortest path is the best path… why not make that the best way to solve the problem?"（T2）
- 〔她说〕"it's designed again for you know like the dumbest agent like you don't have to think"（T2）
- 〔她说〕"it's actually very annoying to write code in [Grok Bot] but like agents absorb all of that annoyance."（T2）
- 〔她说〕"the perfect agent codebase is one that's so locked down that… it's like really annoying for humans to to write code in, but it's so conventional, it's so standardized that… even innocent-looking patterns are just forbidden."（T3）

### C5. 代码库是花园；她是园丁；坏模式像病毒
- 〔她说〕"your codebase is kind of like a garden… in many ways, the job of being a software engineer is kind of becoming like gardening."（T4）
- 〔她说〕"any workarounds, um anti-patterns, deprecated code, tech debt, it's now likely to be just copied by the next agent since it looks like the established pattern"（T4）
- 〔她说〕"if you have existing anti-patterns, you'll actually find that these will spread kind of like a virus"（T3）
- 〔她说〕"every team really needs… a role that I'm calling a gardener"（T3）；"I don't really know much about gardening that well."（T3，自嘲）
- 〔她说〕目标心态："your code base is just constantly kept in a state where you would be happy if an agent would have copied it."（T3）
- 〔她说〕"organic architecture"（T2/T4 自创词）

### C6. 禁掉注释和 useEffect（最具争议的具体主张）
- 〔她说〕"I actually ban code comments as well… 99% of the time agents just write code comments that kind of describe some historical thing… like you know oh Lauren said you should never do this and it's now in in a code comment. I'm like what? …I just meant like your this PR sucks"（T2）
- 〔她说〕"they're not enforceable. So what seems well intentioned… never ends up actually being anything that you can trust."（T4）
- 〔她说〕"anything that requires nuance to use well often leads to slop… some people joke that you need a PhD to use use effect… our solution has been to just ban it in product code"（T4）
- 具体案例：Cursor 里 agent 用 setTimeout/rAF/requestIdleCallback 掩盖 "VS Code's imperative style and React's declarative style" 的架构冲突，注释为每个 timer 辩护，最终大量 timer 引发 major GC 卡顿（T4）。
- Electron 主进程/渲染进程：目录名就叫 electron-main / electron-renderer，依赖图分析禁止互相 import（"context through directory structure"，T4）。

### C7. 米其林厨房 > 软件工厂（她最核心的即兴比方系统）
- 〔她说〕"I've never really liked the term software factory. Not because… it's not accurate but… when they think factory… they don't necessarily equate that with quality or craft"（T5）
- 〔她说〕"I'm called potato, of course, and I like cooking."（T5）
- 家庭厨房思想实验：一个人做饭→全家挤进厨房会很焦虑→所以要设计分工（T5）。
- 〔她说〕"you're almost like the tech lead right for the kitchen… they're like the CEO of the kitchen… when do you order ingredients how do you store them"（T5）
- 〔她说〕"you as the human are still responsible… Your name still is associated with the work that you do, your reputation"（T5）
- 〔她说〕"you haven't spent the time sharpening your own knives… if you have a dull knife, then everything's going to take a long time."（T5）；"garlic mashers… machines and tools were invented for a reason"（T5）
- 〔她说〕"everyone should have their own set of knives… every chef when they go to a different job… they bring their knives with them."（T5）
- 〔她说〕Gordon Ramsay 开连锁店："I've spent the time building one kitchen and one restaurant and now I… don't actually have to be there anymore"；"each big chat is sort of like a restaurant… I'm sort of like helicoptering between them"（T5）
- 〔她说〕"you don't want to be in a position where you're not tasting your food ever again… for scale, you cannot be tasting every single dish… So it becomes more about sampling"（T5）
- T3 里当场划掉词："in fact, I'm going to you know, cross cross out this this term cuz I don't like this term."

### C8. 外环 / 内环；"context not control"
- 〔她说〕"I like to talk about this outer loop and the inner loop. I don't know if I'm using the definition correctly but… my inner loop is… my agent engineers working on the code… building towards an intent or snapshot of my intent… that snapshot can go stale"（T5）
- 〔她说〕"when I used to work at Netflix one of the biggest things that managers would talk about was this idea of context not control… teach your engineers how to be self-sufficient and then you don't have to micromanage them."（T5）
- 〔她说〕"a big theme here is really just like always thinking about like what where am I the bottleneck in this process? Why do my agents need me… to answer this question?"（T5）
- 〔她说〕"a lot of people talk about this idea of a company brain… Or a context graph. I feel like those terms are unnecessarily complex… To me, it's just about… how do I take information that my agent needs that I would otherwise have to go and pass it myself and just teach it how to do it"（T5；T3 同义："I personally don't think you need anything that sophisticated here because agents are really good at using tools"）

### C9. 缓冲队列与"看见森林"
- 〔她说〕扫 React 坏模式的 agent "I don't actually tell it to fix the issue first. I tell it to append it to a document and then every couple of days I look at it and I see actually these are all the same thing… you almost want like a buffer a cue sometimes that's actually more effective than just spawning off… a lot of sub agents"（T5）
- 〔她说〕"that's also really the benefit of having something like a chief of staff agent is uh it can see the forest"（T5）
- 〔她说〕一个 bug 一个 agent 会丢掉线索、重复劳动，"when I looked at this one report, I thought the bug was here, but… when I see the other multitude of bugs is actually up here"（T5）

### C10. 确定性/判断是一条梯度
- 〔她说〕"I also think of… agents and skills in sort of like it's like a gradient… refactor some code… from one pattern to another. That's very mechanical… You don't need an agent to think about it"（T5）
- 〔她说〕"I try to extract out the deterministic parts and turn that into code and just leave only the parts that actually require judgment to the agent"（T5）
- 〔她说〕"how do I uh make very efficient use of determinism and non-determinism and… let [agents] shine at the non-deterministic parts, right? because that's what they're trained to do."（T5）
- 〔她说〕CLI 的谦虚定位："I don't think the CL is really that interesting… It's just something that interacts with like Playwright and the Chrome DevTools protocol… It's like it's just a bunch of glue."（T5）；起因是"the agent would try to verify its work but it would basically rebuild the world each time and then every agent did it differently"（T5）

### C11. skill 只是语言；会越来越小
- 〔她说〕"a skill is really much just process… at the end of the day a skill is just English or or language. It's just markdown."（T5）
- 〔她说〕"skills from last year were really more about like almost like implementation details… with the latest models you can just delete those parts and just really focus on the workflow… over time we'll see that skills get smaller and smaller"（T5）
- 〔她说〕"the past chats… is like a a treasure trove of context… it's like the process materialized right like it's the real process not an abstract idea in your head"（T5）→ /recall 的来历（Cursor 虚拟列表 bug 跨多个 chat）。
- 〔她说〕"pull the agent to a different latent space which is kind of like a fancy way of just saying… when you give it some high quality tokens… it can kind of pattern match on like a higher space that's you know smarter"（T2）
- 评测：eval 是"like a unit test for an agent"；子 agent 目录命名要"not let the sub agent know that it's being evaluated because… agents can actually tell and when they do, they change their behavior"；用异模型做 judge；"/loop… keep looping on this eval right until everything is 10 out of 10"（T2）。
- 维护 skill 要当"backseat driver"："You want to be very in the driver seat in the initial stages… opening up the all the tool calls and… reading… their thinking blocks"（T2）

### C12. 领域专家更重要了；瓶颈是表达意图
- 〔她说〕"domain expertise is is more important than ever… as the models get really really really good it almost becomes like the bottleneck is no longer the agent right it becomes your ability to express your intent and your goals in a clear way"（T5）
- 〔她说〕医生、律师只要"a little bit like you know tech technocurious"就能做出很好的产品（T5）。
- 〔她说〕"I've always been interested in language actually uh like programming languages natural human languages… now with agents it's sort of like this meeting of natural language with programming language but it's all it's all language"（T5）

### C13. 绿地项目最危险也最有机会；大厂基建本来就为"最弱的工程师"设计
- 〔她说〕"a lot of big tech company problems are now everybody's problems"（T2）
- 〔她说〕"you'll be surprised that the code quality is actually not that good [at Meta]… before AI sloth, we had human sloth."（T2，转写为 sloth=slop）
- 〔她说〕"you're catering to the… least capable engineer on your team… you restrict credentials so that you know your intern doesn't wipe your production database"——所以 brownfield 大厂代码库对 agent 反而友好（T2）。
- 〔她说〕"green field applications… are like the biggest risk in my opinion. Uh and also the greatest opportunity"（T2）
- 〔她说〕"I'm actually here to make a case for why you might want to consider [rewriting]"（T2）——一反"别重写"的行业共识。

---

## D. 被追问时怎么答（应答模式）

| 追问 | 她的回答方式 |
|---|---|
| **"你怎么 review 2500 个 PR？"**（T5） | 承认不全看，转成"采样 + 修环境"："as a quality supervisor on a factory you… can't look at every single item. You sample"；看到多个 agent 走同一条捷径才改 skill/lint/类型，单次事故"maybe there's nothing to fix there"。 |
| **"这不就是暗工厂吗？"**（T5，Matt 追问） | **当场改口**：先说 "this isn't a dark factory right this the [lights] are on" → Matt："It kind of is." → 她："Is it? Yeah. Well, it's dark in the sense that… if my agents are merging their own pull requests, it's sort of become dark where I go to sleep." 最后两人折中为"dimmer switch"，她回到厨房比喻"you still might go to your restaurants every now and then to take a peek in, taste the food"，并提出 **"sampling instead of blocking"**。 |
| **"一扇门（不可逆）的 PR 怎么办？医疗/金融？"**（T5） | 先坦白："I think it's a great question that I don't really have the answer to"；再给框架：一切取决于验证质量，"for domains where the work is verifiable… the one-way doors become two-way doors in a sense"；展望形式化验证/Bend 这类"marries programming with proofs"的 agent 向语言；"if it compiles… if the proofs show you that it's correct, then why wouldn't you just merge it?" |
| **"普通人没有无限 token 怎么办？"**（T2） | 先承认特权："obviously, you know, I work at a AI lab where we have unlimited tokens. So, uh I definitely cannot say that… this is something everyone should do in the exact same way"；再转成 ROI：雇人 vs 花 token 搭约束；"you don't want to become like meta… a 10,000 person engineering org… it's not super fun… you want to stay very nimble"；顺带推 Grok 4.6 性价比（带货）。 |
| **"平均 PR 多大？"**（T2） | 不给数："I think the average PR size I actually don't know"；50 行到上千行，"no hard cap"；但鼓励拆小——"the git history is a very rich source of context… I like each PR to sort of atomically describe what that small piece of thing is doing"。 |
| **"怎么维护 skill？怎么知道验证够好？"**（T2） | 讲 eval playbook、异模型 judge、hill climb；同时承认 "maintaining skills is actually pretty hard. Uh it requires I think a lot of taste and observation"。 |
| **"你的 skill 和我的（Matt）怎么组合？"**（T5） | 拒绝站队："everybody's skills and tool set is going to look different"；"if you trust us both, of course, use our skills, but I also encourage you to… look at your own transcripts"。T2 同类："I definitely would not encourage people to blindly trust me… fork it, make it your own"。 |
| **讲到一半卡壳**（T5） | 直接认："I think I I sort of lost my train of thought [laughter]"。 |

规律〔推断〕：(1) 先承认局限或特权，再给框架；(2) 不给精确数字时会说"I don't know"而不编；(3) 被追问时回到厨房比喻收束；(4) 习惯把问题重构成"瓶颈在哪/谁是 proxy"。

---

## E. 口头表达 DNA

- 自我介绍固定梗："I am Potato on Twitter. Uh, potato with spelled with an E."（T2）；"My name is Potato, also known as Lauren."（T4）；"I guess not many people know my last name."
- 口头禅：**"right?"**、"you know"、"like"、"I think"、"super"、"extremely"、"wild"、"ridiculous"（"I shipped a thousand PRs which is ridiculous"）、"nerd sniped"、"yapping"（"I've been yapping for quite a lot"）。
- 自嘲先行再给硬结论："it makes me sound like a slop artist, but I I promise I'm not"（T2）；"I say that not just… to sell you tokens"（T2）；"It's 2026 and I still don't know how to use Zoom."（T2）
- 舞台幽默（T1）：喝水要观众鼓掌；"I secretly want to dislike that post… just to feel something in my cold dead heart"；"every time a button re-renders… I'm raging inside"。
- 常用"This is wild / it feels so magical"表达兴奋；常带推广（Grok Bot、Cursor cloud agents、Grok 4.6、"Opus 5.5… I love"）。
- 喜欢援引他人：Karpathy（auto research, vibe coding）、Brett Taylor "rewrote all of Google Maps in a weekend"、Cindy Sridharan、Garry Tan（gstack）、Matt 的 tautological tests。

---

## F. 改口 / 演变

1. **dark factory**：见 D 表（T5 当场从"不是暗工厂"改为"某种意义上是"）。How I Use Cursor（2026-05）曾积极使用 "dark factory for software"。
2. **倒金字塔版本**：T3（09）五层含 style guide → T4（11）四层且把 runtime+formal verification 作为独立层。
3. **形式化验证的分量上升**：T3 时 "very few people really do… still very much an open question"；T4 时团队已用 TLA+（多设备通知流程）、Lean（自研虚拟列表无闪烁/抖动）、Bombadil（UI 性质测试），"we've already found quite a few bugs"，但"certainly not a silver bullet"。
4. **是否看代码**：T2（08-12）"I don't really look at the code anymore"；T5（11）改为每天采样、"scrutinize it very rigorously"——〔推断〕不是倒退，而是从"不看"细化为"不逐个看、但抽样严看"。
5. **对 AI 的总体态度**：二手 S2（React Conf 2025-10）"the best use of AI is really as a pair… not… outsourcing your thinking"→ 10 个月后自动合并 PR、多个 chief of staff 24/7。**她自己在公开材料里没有直接回应过这次转变**（未查到）。
6. **自建编排器**：2026-01/02 被 orchestrator 热潮 "nerd sniped" 自己做了 noodle → 后来认为"Running multiple CLIs in a GUI was missing the point entirely"（01 文）→ 现在用 Cursor projects 的 coordinator agent + Grok Bot。

---

## G. 和先验不一样的地方

**推翻**
- "偏『小而深』团队与个人技艺"：她明确追求量（月 3000 PR、团队 11,000），并把"深"定义为 agent 的工程 rigor；对个人手艺持"哀悼但欢庆其终结"态度（见 01 Coding is dead）。
- "现在供职哪家不确定"：Cursor（2026-03）→ SpaceX AI（Cursor 被并入，2026-08）→ Grok Bot 工程负责人；她口中"cursor uh which is now SpaceX AI"。

**加深**
- "编译器思维"：她亲口把源头说成 TypeScript 的 **type narrowing**——"one of my most favorite things about Typescript is actually type narrowing… you can actually narrow the space… there's a lot of parallels I think to that with constraints in your codebase"，还提到 category theory（T5）；她早年在 TSConf 讲过"constraining types"（自述）。
- "对 AI 乐观但强调 taste"：加深为"人对结果负责 + 采样品尝 + 修环境"，并且 taste 体现在"读 tool calls 与 thinking blocks"。

**新增**
- 管理学透镜（Netflix "context not control"、micromanagement vs trust）是她解释一切的主框架。
- 厨房/米其林/磨刀/大蒜压泥器/Gordon Ramsay 连锁店——成套即兴比方。
- 园丁、organic architecture、坏模式如病毒。
- 禁注释（99%）、禁 useEffect、目录即上下文、依赖图强制边界。
- "sampling instead of blocking"、缓冲队列、chief of staff agent、外环/内环。
- 回答难题时坦承"I don't have the answer"，并承认 token 特权。
- 反行业共识：主张考虑重写；大厂代码其实质量一般（"before AI slop, we had human slop"）。

## H. 没查到的维度

- 一手视频字幕：yt-dlp 被 YouTube 机器人验证拦截（未绕过），只能用第三方转写；T5 说话人未分离，个别句归属需结合语境判断。
- EmberConf 2015/2016/2017、TSConf、React Conf 2021（她是讲者）演讲转写。
- React Conf 2025 keynote 与 Q&A 原话（尤其关于 AI 的那句）。
- 播客：Syntax、JS Party、Latent Space 未发现她的单集；The Changelog 2020（二手提及，未找到）；Behind the Craft 全文付费未读；Matt Pocock 访谈有"Part 2"约定（"Monday… Part two"），未见。
- Grok Bot Galaxy 72 小时直播内容。
- 她"talk 里提过"的具体对应：推文路说的 "i mention this in my talk"——最可能是 T3（2000 PRs，最多播放）或 T4（AIE），未逐条对应。
