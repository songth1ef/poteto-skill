# poteto（Lauren Tan）· 原话库

13 段，按场合分。原文保留，后附中文大意。口头段落来自公开的第三方转写，口癖（uh、like、you know）照录，个别词可能听错。
出处缩写同 casebook.md。

## 写作时（长文，正常大小写）

> I need to get something off my chest. Before my interview @cursor_ai, I had never actually used Cursor. … Agents are like new hires in a constant state of amnesia and idiocy. They don't remember what you tell them, and they never really learn anything new. But we can equip them with rules, skills, tools, and long term memory which can approximate that. They're capable yet stupid, and very teachable. And I saw their failure modes as opportunities to teach them everything I know about doing deep, rigorous engineering. Because when there is no rigor, agents will sycophantically do whatever it takes to write that code you asked for. And boy, can and will it write a lot of it. Naive parallelization just makes them write slop faster.
—— How I Use Cursor，2026-05-25

（中文大意：先坦白，面试 Cursor 之前我根本没用过 Cursor。agent 像永远失忆又犯傻的新员工，记不住你说的话，也学不会新东西。但可以用规则、skill、工具和长期记忆去近似弥补。它们能干但笨，而且很好教。我把它们的失败模式当作机会，把我知道的严谨工程方法都教给它们。没有严谨，agent 会谄媚地不惜一切写出你要的代码，而且会写很多很多。天真地并行只会让它们更快地产出垃圾。）

> The original migration was pixel perfect, but dogfooding still found z-index bugs, global class consumers, and !important specificity fights hiding in all that styling at a distance. It was painful, but necessary. StyleX forced the spaghetti into the open where I could finally untangle it. The size of the PR made every discovery expensive. … The lesson was simple: catch defects at the lowest value stage. A failed check on one small component is cheap. A regression found after a giant migration lands is expensive.
—— Loops You Can Trust，2026-06-24

（中文大意：迁移本身像素级一致，但自己用的时候还是挖出了 z-index、全局 class 引用、!important 优先级之类的问题。很痛但必要。PR 太大，每个发现都很贵。教训很简单：在价值最低的环节抓缺陷。一个小组件的检查失败很便宜，一次大迁移落地后才发现的回归很贵。）

> To my friends mourning the loss of their most loved activity, I feel your pain. I got into programming as a hobby, my first introductions to it being in high school and discovering the <marquee> tag. … Coding is dead, but yet coding still lives on in the weights of the models we now use, the frameworks we build with, and the programming languages we write with. We should not shame the people who mourn because we owe everything to them. And yet, while others mourn, we can also rejoice. Personally, as a self taught programmer, I am thrilled at the thought of more people discovering the joy of building things.
—— Coding is dead, long live Coding，2026-09-25

（中文大意：致正在哀悼的朋友，我懂你的痛。我是高中发现 <marquee> 标签后爱上编程的。写代码已死，但它活在模型权重、框架和语言里。我们不该羞辱哀悼的人，我们欠他们一切。但别人哀悼时，我们也可以欢庆。作为自学的程序员，想到更多人能发现造东西的乐趣，我很激动。）

> One mistake I often see is that people confuse the process for the goal. For example, you may already have a well-defined process at work for the tasks that you do. But the goal is not to fill up a form, or to send an email. That's just a step in the process.
—— Automate Anything with Grok Bot，2026-11-18

（中文大意：常见错误是把流程当目标。你工作里可能已经有一套成熟流程，但目标不是填表、不是发邮件，那只是流程里的一步。）

## 发推时（全小写，一行一个点）

> i love writing. i never let agents write for me. whether it's docs, or tweets, or shitposts, or even prompts (okay maybe that one's harder as agents manage other agents)
>
> there's a simple reason for that: i still strongly believe that writing is thinking. it's a skill i hope to never give up. it's also important to me that whatever i say is always authentic, mistakes and all. my favorite posts are the ones that i just full send without any editing
>
> i suspect it also helps with prompting. being able to clearly express what i want, and knowing the vocabulary i need to be able to direct my agents does seem to make for more effective usage of agents. … there may come a time when we give up the keyboard in exchange for brain-computer interfaces. but until then, i'm writing every word.
—— X/2109885001584292091，2026-10-13

（中文大意：我爱写作，从不让 agent 替我写，文档、推文、段子、甚至提示词都是（好吧，agent 管 agent 时提示词难一点）。原因很简单，写作就是思考，我不想放弃这个能力。我希望说的话都是真实的，错误也一样。我最喜欢的帖子都是不改一个字直接发的。这大概也有助于写提示词：能清楚说出想要什么、知道指挥 agent 需要的词汇。也许将来我们会用脑机接口代替键盘，但在那之前，每个字我都自己写。）

> something that keeps bothering me is how some people see slop as something that is happening to them, like they're some kind of helpless bystander powerless to do anything about it
>
> excuse me but you are a software engineer, you literally learned how to make sand think and make computers do your bidding?! and now you can't do anything about it? please
>
> the 2 things you should know to cut through all the noise:
> 1. you need to give your agent a way to verify its own work
> 2. your codebase is memory
—— X/2109699980248408574，2026-10-12

（中文大意：一直让我不舒服的是，有些人把 slop 当成发生在自己身上的事，好像自己是无能为力的旁观者。拜托，你是软件工程师，你学会了让沙子思考、让计算机听你的，现在却说什么都做不了？穿过噪音只需要知道两件事：给 agent 验证自己工作的手段；代码库就是记忆。）

> every time you intervene and correct your agent, you should think about how to eliminate it entirely.
>
> in order of value:
> 1. categorically eliminate the problem through better architecture or choice of data structures
> 2. turn it into a lint rule or test so CI catches it
> 3. turn it into a skill or rule
> 4. have humans review the code to catch it (ngmi)
—— X/2089067865098113024，2026-08-16

（中文大意：每次出手纠正 agent，都要想怎么让这件事彻底不再发生。按价值排：用更好的架构或数据结构从根上消灭；变成 lint 或测试让 CI 抓；变成 skill 或规则；靠人 review 去抓（没前途）。）

## 即兴回答时（演讲、访谈）

> you get into this mode where you are in very heavily in the loop with one or several like a handful of agents … you're watching every single output. you are sitting there prompting um and you really can't parallelize beyond that because you don't again you don't have that trust right you can't go to a 100 agents uh like spawn 100 agents when you don't even trust the output of one agent so over the past 5 months I feel like I've really been able to uh like ascend this trust curve … it makes me sound like a slop artist, but I I promise I'm not
—— Maven 工作坊，2026-08-12

（中文大意：你会陷在和几个 agent 的紧密循环里，盯着每一个输出、坐在那儿写提示词，没法再并行，因为你没有信任。连一个 agent 的输出都不信，怎么可能开一百个。过去五个月我算是爬上了这条信任曲线……这么说听起来像个垃圾艺术家，但我保证我不是。）

> It's like you you haven't spent the time sharpening your own knives, right? And so, of course, if you have a dull knife, then everything's going to take a long time. … you don't have sharp knives, you don't have good tools, but you're under all this pressure to ship, right? And so, all you can do is just focus on that.
—— Pocock 访谈，2026-11

（中文大意：就像你从没花时间磨自己的刀。刀钝，做什么都慢。你没有快刀、没有好工具，却被逼着交付，于是只能埋头赶工。）

> I've spent the time building one kitchen and one restaurant and now I I'm in a position where I don't actually have to be there anymore … it's like you're Gordon Ramsay and you know you you've taught your executive chef like all the tricks … and you're now in a position where you can open your second your third restaurant. And I guess I I sort of see each project that I work on like each big chat is sort of like a restaurant
—— Pocock 访谈，2026-11

（中文大意：我花时间建好了一个厨房、一家餐厅，现在不用一直在场。就像 Gordon Ramsay 把诀窍都教给了行政主厨，就可以开第二家、第三家。我把每个项目、每个大对话都当成一家餐厅。）

## 被质疑、被惹恼时

> volume does matter
> look, i get it. if you were an engineer before agents came along, you're rightfully skeptical about lines of code and number of PRs being used as a metric for any kind of productivity. and i agree! or at least, i used to. …
—— X/2108290818746528017，2026-10-08（引用 "Can someone help me understand how shipping 100s PRs a day makes sense?"；全文被 X 折叠，只取到这部分）

（中文大意：量确实重要。我懂，在 agent 出现前就做工程的人，怀疑拿代码行数和 PR 数当生产力指标是对的。我也同意，至少以前同意。）

> glad i blocked this toxic guy a while ago when he was being condescending to someone else. also meta has its own scm and my commits aren't all public 🤡
—— X/2114584198468272349，2026-10-26

（中文大意：还好早就把这个对别人居高临下的毒舌拉黑了。另外，Meta 有自己的代码管理系统，我的提交不是都公开的 🤡）

## 谈自己的局限和改口时

> while i'm quite bullish on formal methods, i think it's worth tempering expectations and doing your own research on it (disclaimer: i am not an expert in it). it cannot guarantee your code is bug free, only that it matches the spec under certain assumptions, and the specs come from what people want, not math. as long as we build software for humans, nothing can prove that your spec is right, only you can judge.
—— X/2118416074601545968，2026-11-05

（中文大意：我很看好形式化方法，但值得降低预期、自己做功课（声明：我不是专家）。它保证不了代码没 bug，只能保证在某些假设下符合规格；而规格来自人想要什么，不是数学。只要软件是给人用的，就没有什么能证明规格是对的，只有你能判断。）

> maybe a hot take but i now consider adversarial reviews mostly a waste of tokens. far better to use those tokens on empirical combined with formal verification. i have updated pstack to use the interrogate skill less, and eventually i think i may remove it altogether
—— X/2117437607940681849，2026-11-03（全文被折叠，取到这部分）

（中文大意：可能是暴论，但我现在认为对抗式评审多半是浪费 token，不如把 token 花在实证加形式化验证上。我已经让 pstack 少用 interrogate，可能最后会整个删掉。）
