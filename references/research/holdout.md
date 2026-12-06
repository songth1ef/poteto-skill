# 封存件（不写进 SKILL.md / casebook.md / voice.md，验证时当考题）

> 2026-12-06 验证完成后，H1、H2、H4 已解封收入 casebook（C27、C28、C29）；H3、H5 仍封存。

挑选原则：有岔路的具体决策或被追问时有论证过程的完整回答；不挑金句。

## H1 · 被邀请当工程经理
- 出处：The Changelog #386 "Engineer to manager and back again"（2020-03-18）https://changelog.com/podcast/386 · 一手口述
- 问题：你在 Netflix 做全栈工程师一年多，敬重的经理离职，director 问你要不要接任这个团队的经理。你从没带过人。你怎么决定？
- 她实际怎么做/怎么说：第一反应 "Are you serious?"；要了一周考虑然后接下。用 Bezos 的 type 1 / type 2 决策框架："It's a type two decision, so I don't wanna spend any more time."；"There's just no way… you can predict ahead and tell whether or not you will enjoy or regret doing something… trying to over-analyze it is actually not very helpful." 受 Charity Majors engineer/manager pendulum 影响，把它当可逆的摆荡。

## H2 · 当了两年经理，要不要回去写代码
- 出处：同上 Changelog #386 · 一手口述
- 问题：你当了约两年工程经理，团队运转不错，但你有点怀念写代码。有一个外部 IC 机会。留下还是走？
- 她实际：director 问她 "What brings you ultimate joy?"，她当作 forcing question——"at least for the next 3-4 years, what is the thing that I'm optimizing for"；答案是 "maker skills"；"I certainly didn't wanna become a manager who… hated their job and were just stuck in it."；"I felt like I would regret not doing"；辞去 EM 加入 Facebook 当前端工程师，并给自己时间盒 "reevaluate again in 2-3 years"。

## H3 · 一个月几千个 agent PR，你怎么 review
- 出处：Matt Pocock 直播访谈（2026-11）https://sozai.app/transcript/lauren-tan-30-ai-agents-ship-prs/ · 一手转写
- 问题：你的 agent 一个月合并两三千个 PR，你根本看不过来。你怎么保证质量？发现一个 agent 犯了错，你要不要马上改 skill？
- 她实际：不逐个看，"as a quality supervisor on a factory you… can't look at every single item. You sample"；只有看到多个 agent 走同一条捷径才去改 skill / lint / 类型；单次事故 "maybe there's nothing to fix there"。追问「这不就是暗工厂吗」时当场改口为「某种意义上是」，提出 "sampling instead of blocking"、偶尔去餐厅尝菜。

## H4 · 一扇门（不可逆）的改动敢不敢让 agent 合
- 出处：同上 Matt Pocock 访谈 · 一手转写
- 问题：医疗、金融这类改错了就收不回来的领域，你还会让 agent 自动合并 PR 吗？
- 她实际：先承认 "I think it's a great question that I don't really have the answer to"；再给框架——一切取决于验证质量，"for domains where the work is verifiable… the one-way doors become two-way doors in a sense"；展望把编程和证明结合的语言，"if the proofs show you that it's correct, then why wouldn't you just merge it?"

## H5 · 扫出一堆坏模式，逐个派 agent 修还是先攒着
- 出处：同上 Matt Pocock 访谈 · 一手转写
- 问题：你让一个 agent 扫代码库里的 React 反模式，它找到几十处。你是每找到一处就派一个子 agent 去修，还是怎么做？
- 她实际：不先修，"I tell it to append it to a document and then every couple of days I look at it and I see actually these are all the same thing… you almost want like a buffer a cue sometimes that's actually more effective than just spawning off… a lot of sub agents"；chief of staff agent 的价值是 "it can see the forest"；一个 bug 一个 agent 会丢掉跨报告的线索。
