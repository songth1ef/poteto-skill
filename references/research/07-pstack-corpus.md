# 07 · pstack 全量通读（她本人的方法论成品）

来源：https://github.com/cursor/plugins/tree/main/pstack （MIT）。2026-05-23 首次提交 "Add pstack plugin"，到 2026-12-04 共约 179 次提交，作者署名 lauren。约 7.7 万词 markdown。
可信度：一手（她的仓库、她署名的提交）。注意：README 是她的小写口吻；guide 各页、skill 正文是规范书面英语，很可能是她用 agent 起草、按自己的 `/technical-writing` + `/unslop` 规则改过的——**算她认可并发布的方法论，但不当作她的口语样本**。
本地副本：`references/sources/cursor-plugins/`（不公开）。下文链接前缀 `P/` = `https://github.com/cursor/plugins/blob/main/pstack/`。

## 一、她怎么介绍 pstack（README，她的口吻）

- "i'm not a president or ceo, but i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler." — P/README.md（自述履历：Meta、Netflix、Cursor、React 核心团队 / React Compiler）
- "there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first."
  （大家觉得 AI 写了太多垃圾代码，我同意。我不想像二十个垃圾艺术家组成的团队那样交付。没有质量的吞吐量不是我的目标。想快，先深。）
- "the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code."
- "pstack gives you fearless parallelism. when you can go deep on one agent and trust it to write good, verifiable code, you can truly parallelize with confidence."
- "personally, i don't believe in planning. the best spec is code." — P/README.md「why are there no planning skills?」
- "`poteto-mode` is my style. you may not want exactly that." → `/automate-me` 从你自己的会话记录里挖出你的 `<your-name>-mode`。
- "fork it. improve it. make it yours."

## 二、结构即主张

- **一个入口 + 22 个 playbook**：`/poteto-mode` 读请求→匹配 playbook→把步骤原样抄进 todo→按步骤调其他 skill。主张：人只说目标和验收，流程由结构承担（P/docs/guide/02-poteto-mode.md "Say the goal, not the ceremony"）。
- **24 条原则各成一个 skill**，用名字来「转向」agent："You don't invoke principles. You use their names to steer… one phrase redirects the work more precisely than a paragraph of instructions."（P/docs/guide/08-principles.md）——她把「词汇」当控制杆，与 2026-12-02 推文「learn new words」同源（推断：同一思路的两种表现）。
- **Comment Sicko**（P/agents/comment-sicko.md）：一个「憎恨注释的疯子」子代理，开口第一句 "Yes... Ha ha ha... Yes!"，"A long justification without a proven keep-list exception is a confession. Kill it." —— 幽默方式：把严苛规则写成一个夸张人格。
- 其他命名玩梗：`/ketchup`（catch up）、`/bro`（用人话复述）、Benny（Slack 修 bug 机器人）、`unslop`、`no-prose`、`brainmaxxing`。

## 三、反复出现的核心论点（每条 ≥3 处出现）

1. **验证先于一切 / 证据才算完成**
   - Prove It Works："Proxies (file mtimes, self-reports, cached output, 'it compiles') do not count. When a check fails, suspect the observation method before the system." — P/skills/principle-prove-it-works/SKILL.md
   - Pitfalls："Reporting success off a green build. A build proves it compiles." "Looping before you trust the loop. A loop that can't verify its own work only makes unchecked work faster." — P/docs/guide/10-recipes-and-pitfalls.md
   - 夜间运行合同：先赢得信任再开循环（四条前提）— P/docs/guide/07-overnight.md
   - poteto-mode："Never hand the human a check you could run." — P/skills/poteto-mode/SKILL.md
   - `/create-formal-verification-skill`、`/statechart`（TLA+、Lean 4 证明，2026-11 新增）——把测试够不着的性质交给形式化验证。
2. **把教训编码进结构，而不是写更多文字**
   - Encode Lessons in Structure："Encode the rule as a lint, metadata flag, runtime check, or script instead of more text… If the fix is structural, only use the structural fix. The instruction is the symptom."
   - `/correct` 排序：①架构/数据结构让错误不可能 ②类型、lint、CI ③测试 ④文档/agent 规则（"Nothing fails when an agent skips a rule, so this comes last."）"Human review isn't on the list." — P/docs/guide/09-make-it-yours.md
   - `/no-prose`（2026-12-04 加）：把可执行的规则换成代码/类型/lint/测试，剩下的 prose 必须通过**盲测消融**（三臂对照、预注册删除规则、跨厂商评审模型）才保留。"Never rationalize keeping prose that missed the bar."
   - Build the Lever："A deterministic tool beats fan-out." "If a script can do a step the same way every time, use the script, and save agents for the judgment calls."
3. **少写、删除、减法**
   - Laziness Protocol："Bias toward deletion and the smallest change that solves the problem." "Fewer lines beat 'elegant' boilerplate."
   - Subtract Before You Add："Design for observed usage, not speculative edge cases." "Simplify prompts (remove redundant instructions, excessive templates)."
   - Migrate callers then delete legacy APIs；Outcome-Oriented Execution（不为平滑过渡保留兼容层）。
4. **先把数据形状/领域模型定对**
   - Foundational Thinking："Get the data shape right before writing logic." Model the Domain：状态机、类型模型、表、reducer 代替散落的条件分支。Type System Discipline："Make illegal states unrepresentable."
   - poteto-mode 硬规则："Code → name the data shape first."
5. **人不阻塞 agent，但人决定方向**
   - Never Block on the Human："Proceed, then present… Product direction comes from the human. Execution should not block." 不可逆操作才停。
   - "No is an acceptable answer… candor over sycophancy." — poteto-mode Autonomy
6. **原型/实验胜过讨论**
   - "A fork you could settle by running something → prototype it… instead of asking." "You pick from things that run, not from descriptions."
   - Pitfall："Polishing an abstract plan. Adversarial review of a plan with no code behind it invents risks that will never happen."
   - Exhaust the Design Space：2–3 个竞争原型并排比较。
7. **多模型对抗与盲评**
   - `/arena`（同一 brief 多次尝试取长）、`/swarm`（分片并行）、`/interrogate`（不同模型挑刺，"keeping only findings a run proves"）、"A second opinion is the same prompt on another vendor's model."
8. **数字要解释**
   - Explain the Number："Ask 'why not double?'… List what else the number could be measuring… Keep the run count, the spread, and the limiter with the number."
9. **提示词：目标 + 可判定的验收，不要先抛你的病因猜测**
   - 五要素：goal / done check（"must be able to pass or fail"）/ proof you want to see / what you already know / real constraints。"Two things are worth leaving out: The how… Your theory of the cause, at first." — P/docs/guide/02-poteto-mode.md
   - `/in-your-own-words`：全文就一句——让 agent 复述用户目标和问题。"A misreading shows up in the restatement, before any code exists."
   - `/sharpen`：让提示「更深而不是更大」——顶级专业人士会做而你没要求的事、最原始的素材、他们的方法和工具、一个独立于你和 agent 的外部检查。
   - `/reframe`（2026-11-23）：学会你在做的东西的行话（8–12 个专家术语，带已核实链接），借 2–3 个邻近领域的词并说明类比在哪断掉。
10. **写作纪律**（unslop / technical-writing / poteto-mode 回复规则）
    - "Write short declarative sentences with no long dash and no colon as a connector. Lead with what changes for the user. Give each claim its evidence or a label (measured, inferred, or guess)."
    - unslop 规则：禁 em dash、禁 "not just X, but Y"、别硬凑三点、"One name per thing"、禁抽象隐喻名词（substrate, wedge, harness, flywheel…）、"Say what it does, not how it feels. Name the mechanism or the number."

## 四、她做过的事（过去时）

- 2026-05-23 在 Cursor 时把自己日常用的 skill 以 pstack 名义开源进 cursor/plugins；README 写「these are the same skills i use every day to ship high quality code at Cursor」。之后半年持续迭代到 22 个 playbook、24 条原则，2026-12-04 仍在提交（/no-prose）。
- 2026-06-24 加 Benny 自动化包：在 Slack 里分诊问题报告，确认的 bug 用真实 UI 证据复现并修复（P/automations/benny/）。GitHub poteto/benny-avatars 写明 Benny 是 anysphere/everysphere 里 orchestrate skill 的 Slack bot。
- 2026 下半年 pstack 里出现 `/make-bot-ui`："Use when building a custom UI… that should wake a Grok Bot over a webhook"——pstack 已开始面向 Grok Bot（与她 GitHub bio「Software Engineer @xai-org」吻合；Cursor 与 xAI 的关系本路未核实）。
- 默认模型配置写明「opus 5.5 xhigh 承担代码/文字/判断；fable 5.2 只在点名或两次 opus 失败后才用；评审面板 fable/opus/gemini 三家」——她把**模型选择也当成显式的、可配置的工程决策**。

## 五、和先验不一样的地方

- 新增：她的 AI 编程方法论是一个可安装的成品（pstack），不是零散推文；核心卖点是「质量」「验证」「少写代码」而不是速度。
- 新增：「我不相信计划，最好的规格就是代码」——与「先定数据形状」并存，形成张力（见下）。
- 新增：极端反「prose」：规则写进代码/类型/lint，文字要过盲测消融才能留下；连 agent 规则文件也要做 eval。
- 新增：形式化验证（TLA+ / Lean 4）进入日常 agent 工作流（2026-11）。
- 新增：多模型对抗评审是默认配置，且明确偏好「跨厂商」第二意见。
- 加深：先验里「编译器思维：把隐式约定变显式规则」——pstack 把它推广为通用原则（Encode Lessons in Structure、/correct 的四级排序）。
- 加深：先验「写作直接、小写」——README 小写；但她对 agent 输出强制的是一套极严格的反 AI 腔写作规范。
- 推翻（部分）：先验「对 AI 乐观但强调人把控 taste」——她的立场更具体：人负责方向和验收，执行不阻塞；「taste」被尽量编码成可检查的规则。
- 新增：幽默方式——给严苛规则造夸张人格（Comment Sicko）、谐音命名（ketchup、bro）。

## 六、内部张力（不调和）

- 「i don't believe in planning / the best spec is code」 vs 「Code → name the data shape first」「/architect 先定调用方与模块形状」「multi-phase plan playbook」。
- 「write less」「subtract」 vs pstack 本身体量（约 7.7 万词、50+ skill、22 playbook）。
- 「deterministic tool beats fan-out」 vs 默认大量多模型并行（arena/swarm/interrogate）——token 成本高。
- 「no-prose：文字要过消融才留」 vs pstack 本身绝大部分是 prose。

## 七、没覆盖的

- 22 个 playbook 正文只抽读，未逐篇精读；statechart 脚本代码未读。
