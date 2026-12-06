# 03 · 碎片表达（X @poteto）

采集：2026-12-06。数据来自另一 agent 用 ego-browser 搜索抓到的 617 条去重推文（2025-07 → 2026-12-06；2026-10 有 241 条、11 月 137 条，集中在近三个月），以及我用 ego-browser 逐条打开的 13 条长帖全文（`references/sources/web/key-tweets-full.json`）。打开第 14 条起 X 返回 Cloudflare 安全验证，**按要求停止，未绕过**；其余长帖只有搜索结果里的截断文本，下文用「…」标出截断处。
可信度：均为一手（本人账号）。链接格式 `https://x.com/poteto/status/<id>`，下文只写 id。数字为抓取时的点赞数（L）。

## 一、高传播的观点帖（按点赞）

| 日期 | id | L | 原文（截取） | 中文大意 |
|---|---|---|---|---|
| 2026-11-28 | 2126754224843473374 | 38k | "your prompts should feel a little delusional • make this 100x faster • delete half the codebase without breaking anything • turn every bug we've ever fixed into a property test • find all implicit invariants, formally prove them or find counterexamples" | 提示词要带点「妄想」：要 100 倍、删一半、每个修过的 bug 变成性质测试、隐式不变量要么证明要么找反例 |
| 2026-12-03 | 2128595523787431957 | 18k（4.6 万收藏） | "here's a prompt you can try: Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually…" | 审计所有给 agent 看的文字，能换成代码/类型/lint/测试的都换掉，再实证剩下哪些文字真的有用 |
| 2026-12-02 | 2128224903812006072 | 14k | "learn new words. you can only ask for what you can imagine" + coyote time / hitstop / impact frame / perceived latency / optimistic UI / graceful degradation / progressive disclosure / information scent / liveness / deadlock freedom / linearizability / vacuously true | 学新词，你只能要你想象得到的东西 |
| 2026-11-24 | 2125029185379008573 | 5k | "you can only prompt what you can imagine. try the new /reframe skill…" | 同上，配 /reframe |
| 2026-12-03 | 2128593148456898836 | 8.6k | "increasingly feel like most if not all of the unstructured text you have in your codebase is a liability. if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance. much better to make it obvious in code so no text is needed" | 代码库里非结构化文字是负债；要跑 eval；它可能拉低模型表现；在代码里写明白就不需要文字 |
| 2026-11-20 | 2123893687319208147 | 12k | "show me software with 0 bugs and ill show you software with 0 users" | 零 bug 的软件就是零用户的软件 |
| 2026-11-03 | 2117437607940681849 | 11k | "maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal verification. i have updated pstack to use the interrogate skill less, and eventually i think i may remove it altogether…" | **改口**：对抗式评审多半浪费 token，钱该花在实证+形式化验证上 |
| 2026-11-09 | 2119824409087348984 | 10k | "we are entering a renaissance in programming language and runtime research, and a golden age of software testing and verification. it's time to rewrite all software" | 语言和运行时研究的文艺复兴、测试与验证的黄金时代；是时候重写所有软件 |
| 2026-11-14 | 2121417335055831368 | 9.9k | "don't ask if you should do the thing. do it, then come back with a demo or something tangible. you can just do things" | 别问该不该做，做完带着 demo 回来 |
| 2026-11-29 | 2127183911050690606 | 9.3k | "it's kind of a cheat code to sprinkle in 'empirical(ly)' into your prompts • be empirical • prove empirically" | 在提示里撒「empirically」是作弊码 |
| 2026-10-13 | 2109885001584292091 | 8.4k | 全文见 voice.md："i love writing. i never let agents write for me… writing is thinking… i'm writing every word." | 她从不让 agent 替她写作 |
| 2026-11-06 | 2118613050462728659 | 8.2k | "hot take: you don't need a software factory, and i don't love the term. it's just marketing. all you need is good software engineering and investing your tokens in the right places. the more deterministic the better (and token efficient)" | 你不需要软件工厂，那是营销；好的工程 + token 花对地方，越确定性越好 |
| 2026-12-06 | 2129382835240710394 | 2.9k | "centralized software factories are planned economies. bet on individual excellence instead" | 中心化的软件工厂是计划经济，押注个人的卓越 |
| 2026-11-30 | 2127525487660683349 | 7.6k | "you can learn a lot about managing agents by reading High Output Management" | |
| 2026-09-09 | 2097580035930751417 | 7k | "everyone spent ten years learning to code and it turns out the terminal skill was english composition…the only thing left between you and what you want is whether you can form a clear thought and put it into words" | 学了十年编程，最后的技能是英文写作 |
| 2026-10-09 | 2108689504811012135 | 6.4k | "swe interviews could probably collapse into just 2 technical rounds: system design… onsite project to build a real thing with agents… everything else we used to ask is no longer necessary" | 面试只剩系统设计 + 用 agent 做真东西（与 hiring-without-whiteboards 一脉） |
| 2026-10-11 | 2109356992032817621 | 4.4k | "…maintainability and clean code being still important. i would argue that that is no longer true… clean code has always come at a cost - performance… these principles also came from a time where humans maintained code… principles of agent friendly architecture" | **争议**：clean code 不再重要，要更新先验 |
| 2026-10-11 | 2109306052495946239 | 0.8k | "my hypothesis is that maintainability is not as important as it used to be… agents make it trivial! thought experiment: if the code is correct, bug free, fast and…" | 同上，假说 |
| 2026-10-12 | 2109699980248408574 | 4.6k | "some people see slop as something that is happening to them… excuse me but you are a software engineer, you literally learned how to make sand think… forget rules and skills. you can add those later… your codebase is a form of memory to agents!" | 别把 slop 当成发生在你身上的事；验证 + 代码库即记忆 |
| 2026-10-13 | 2110149626133438732 | 5.1k | "ban and delete most if not all code comments! agents love copying what already exists… one of the worst viruses… just one more workaround bro" | 禁注释 |
| 2026-11-14 | 2121646643124809848 | 5.4k | "quick fixes considered harmful: you might be making your agents write worse code when you ask for the smallest or quickest possible change… agents change this calculus. sometimes you want it to fix the root cause instead even if it's more invasive" | 快修有害；与 pstack「Laziness Protocol 最小改动」形成张力 |
| 2026-10-08 | 2108290818746528017 | 4k | "volume does matter. look, i get it… you're rightfully skeptical about lines of code and number of PRs being used as a metric… and i agree! or at least, i used to…" | **改口**：量确实重要，我以前也同意 PR 数不算指标 |
| 2026-10-29 | 2116191971714953262 | 6k | "code will be written as if it were a continuous stream, like a violent river… make the easy thing the right thing. your codebase is becoming organic architecture… the time for mourning coding is long over" | 代码是一条奔流；让容易的事就是对的事；哀悼期已过 |
| 2026-10-05 | 2106916667599278365 | 2.9k | "before you had agent slop, you had human slop… big company problems are now everyone's problems… it's just good engineering" | |
| 2026-08-16 | 2089067865098113024 | 2.5k | "every time you intervene and correct your agent, you should think about how to eliminate it entirely. in order of value: 1. categorically eliminate… architecture or data structures 2. lint rule or test so CI catches it 3. skill or rule 4. have humans review the code to catch it (ngmi)" | 纠正 agent 的四级价值排序，人工 review 垫底（ngmi） |
| 2026-11-05 | 2118416074601545968 | 3k | 长帖（全文已存）："while i'm quite bullish on formal methods, i think it's worth tempering expectations… (disclaimer: i am not an expert in it). it cannot guarantee your code is bug free, only that it matches the spec… as long as we build software for humans, nothing can prove that your spec is right, only you can judge." | 自我降温：形式化方法不是银弹 |
| 2026-10-14 | 2110496830429839869 | 3.4k | "as models get smarter, i expect most of pstack skills to compress into short principles… many of these principles were extracted from my sessions correcting agents since the start of this year" | 原则来自她纠正 agent 的会话 |
| 2026-06-12 | 2065261102888575028 | 238 | "start with nothing. don't download any plugins or skills. no AGENTS.md either. just prompt and observe the failure modes. codify them into skills when they repeat. even better, write lint rules… every chef has their…" | 从零开始：不装插件、不写 AGENTS.md，观察失败模式再编码 |
| 2026-02-23 | 2026029854832136206 | 18 | "hot take: i think skills-lock.json is well intentioned but the wrong direction. skills should not be static… i have massively modified all the skills i have ever installed" | skill 不该锁版本，要持续改 |
| 2026-12-01 | 2127683668122710276 | 2.8k | "PRs are so last month, i merge straight to main now" | 玩笑/挑衅 |
| 2026-12-01 | 2127878696308822509 | 2.7k | "gta 6's… incredibly rich world is proof that there is no substitute for giving a damn and sweating the details. especially in a world where anyone can build" | 在人人都能造东西的时代，没有什么能替代用心和抠细节 |
| 2026-11-24 | 2125340394938593344 | 18k | "never thought i'd say this but i am now daily driving gemini neon in cursor. it's a good model" | 模型选择不站队 |

用户给的另外几条（未全部逐条打开）：
- 2026-12-06 2129446769574736124："i wrote a post about this! there's a @bot template in there that you can use to turn these workflows into deterministic code - which gives you the same results every time"（指向 2026-11-18 的 Automate Anything with Grok Bot 一文，帖子本身说明了是哪篇——**解决了 01 路「哪篇文章附 bot 模板」的疑问**）。
- 2026-12-06 2129498256610832769（确定性约束/护栏比 rules 和 skills 省 token）：打开时遇 Cloudflare，未取到全文；只有用户提供的概述。
- 2026-02-25 2026689237526229276（软件工程不是在死，是新 meta）：同上未取到全文，只有用户概述。

## 二、产品与工作流帖（她做过的事）

- 2026-11-01 2117004709198475365 / 2117043478140276847："Day 28/ tibo's game has landed… i spent $5.99 on this domain"；"started working on the game as a side project 4 days ago, landing ~1,150 PRs • every time i found an issue in the code i asked bot to make a lint rule against it • used TLA+ heavily to find bugs in the game's various state machines…"——4 天、约 1,150 个 PR 的副业游戏 tibo.dog。
- 2026-10-06 2107527180263829827："i just automated our release and QA process! using Grok Bot i made two Team Bots: sandcastle, my release manager, and poteto, my engineer bot…"
- 2026-10-27 2115205951649423585：tibot，管理她 X 账号提及的 bot。
- 2026-10-31 2116576229319233596："• add dr eggbot to your team! he's my bot designer… • you don't need a lot of bots. a few good bots can be…"
- 2026-12-05 2129302748898484386："introducing my new @bot samwise. he'll set you up with a regular routine to make your codebase more deterministic, verifiable, and token efficient for agents, and uses pstack under the hood"（园丁 bot，Samwise 即《指环王》园丁）
- 2026-10-10 2109024196760305861："i have so many cursor Projects running in parallel (16 right now) that my most used prompt has become '/bro catch me up on everything since my last message…'"
- 2026-11-30 2127474814063645003："we rewrote cursor from scratch!… it reuses the same client framework grok bot is built on (dune)"（引用 "Today, Cursor becomes Grok Build"）
- 2026-11-25 2125647237690843206："we do love working on grok bot, but cursor isn't going anywhere!"
- 2026-10-11 2109116030761230571："pstack is now 10% smaller with no loss in behavior!"；2026-11-20 2123824683862855898："lots of pruning, skills are now much shorter"——持续删减。

## 三、表达 DNA

- **全小写**、不用句号收尾、句子短，经常一行一个要点（"•" 列表）。长帖也小写但结构完整，有论证。
- 开头标签："hot take:"、"maybe a hot take but"、"here's a prompt you can try"、"try this next"、"give X a try!"、"it's a good day to do some gardening of your code!"
- **给可复制的 prompt** 是她最常见的帖子形态——观点之后立刻附「你可以这样问 agent」。
- 口头禅/网络语：ngmi、bro（"just one more workaround bro"）、"you can just do things"、"cheat code"、"mog"、💀🤡🤣、"lol"、"oof sorry, we will make this better"（对用户抱怨直接认）。
- 修辞：借用「considered harmful」体（"quick fixes considered harmful"）；短促的反常识断言（"show me software with 0 bugs…"）；把规则比成病毒/杂草/weedkiller；厨房（"every chef has their…"）、园艺（gardening、samwise）。
- 带货是常态：Grok Bot、Cursor、Grok Build、pstack 版本号、模型（gemini neon / carbon、opus 5.5）。
- 对攻击的处理：拉黑并公开说明（2026-10-26 2114584198468272349 "glad i blocked this toxic guy… also meta has its own scm and my commits aren't all public 🤡"）；对质疑她资历的回复简短反问（"lol where did you get this from? i've been writing code since i was in high school"）；对善意误解耐心解释（2026-11-16 2122167308189831388 "i think you are reading too much into it…"）。
- 承认局限句式："disclaimer: i am not an expert in it"、"i have not used other skill frameworks so i can't comment, but obviously as the creator, pstack captures how i like to work so it fits me well"（2098649778158797128）。
- 对新人与学习的同理：2026-08-27 2092896278128803865 "agents force everyone to be more productive which takes away time from learning. what you used to be able to learn on the job (basically how i learned to code!) is pretty much non-existent now"。

## 四、改口与张力（推文层）

1. 对抗式评审：pstack 默认用 /interrogate、多模型面板（2026-05 起）→ 2026-11-03「mostly a waste of tokens」，改用实证 + 形式化验证。
2. PR 数当指标：「i agree! or at least, i used to」→「volume does matter」（2026-10-08）。
3. 软件工厂：2026-05 文章用 "dark factory for software" → 2026-11 "you don't need a software factory… it's just marketing" → 2026-12 "centralized software factories are planned economies"。
4. 最小改动：pstack Laziness Protocol「the smallest change that solves the problem」 vs 2026-11-14「quick fixes considered harmful… fix the root cause instead even if it's more invasive」（pstack 里 Fix Root Causes 同时存在；她没有把两条的边界写清）。
5. clean code / 可维护性「不再重要」 vs「good software engineering matters even more now」「giving a damn and sweating the details」。
6. 「i never let agents write for me… writing is thinking」 vs pstack 的 guide/skill 正文是书面体（推断可能有 agent 起草；她也承认 prompt 这块"harder as agents manage other agents"）。

## 五、和先验不一样的地方

- 新增：她最有传播力的形式是「一句反常识断言 + 一份可复制 prompt」。
- 新增：「学新词」「你只能要你想象得到的东西」——把词汇量当作 agent 时代的能力上限。
- 新增：主张重写一切软件、clean code 不再重要——比先验激进得多。
- 新增：对自己的方法公开改口（对抗评审、PR 指标、软件工厂），改口理由总是「实测/token 花在哪更值」。
- 加深：先验「写作直接小写」——确认，且她把写作当思考，坚持亲手写推文。
- 新增：近期全面转向 Grok Bot（bots/routines），身份认同从「写代码的人」扩展到「设计 bot 团队的人」。

## 六、没覆盖的

- 2026-02 之前的推文几乎没抓到（617 条里 2025 年只有 2 条）；React Compiler 时期的推文表达未覆盖。
- 长帖全文只拿到 13 条；其余依赖截断文本。
