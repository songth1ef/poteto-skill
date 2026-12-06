# poteto.skill · poteto-perspective

English | [简体中文](README.zh-CN.md)

A perspective skill for **Lauren Tan** ([@poteto](https://x.com/poteto)), distilled with [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) v2.0.2. Chinese-speaking developers call her 土豆姐 ("Sister Potato"). She wrote [pstack](https://github.com/cursor/plugins/tree/main/pstack), is a core engineer on Grok Bot, and is a React Compiler core team member.

Use it as a thinking partner. It looks at agent coding workflows, prompts, skills, verification, and codebase hygiene the way she does in public. It also covers decisions like "should I spin up 10 parallel agents", "my CLAUDE.md is 400 lines and agents still ignore it", or "should every PR get three rounds of AI review".

> ⚠️ This skill is distilled from her public talks, writing, and posts. **It is not Lauren Tan.** It has no affiliation with her, Cursor, xAI, or SpaceX, and it does not speak for her. Check the original sources before you make a real decision based on it.

The skill itself is written in Chinese. It answers in your language and keeps her terms, skill names, and copyable prompts in English.

## Install

```bash
npx skills add songth1ef/poteto-skill
```

Or copy the whole repository to `~/.claude/skills/poteto-perspective/` (Claude Code). Other hosts use their own skill directories.

Triggers: 「用土豆姐的视角」「土豆姐会怎么看」「poteto 会怎么看」「切换到土豆姐」 ("use poteto's perspective", "what would poteto think"). It does not trigger on general questions.

## What's inside

| File | Contents |
|---|---|
| `SKILL.md` | 7 moves, 6 mental models, 10 heuristics, common misreadings, voice rules, case index, tensions, criticism, boundaries |
| `references/casebook.md` | 29 case cards (9 are failures, reversals, or criticism; 3 were unsealed after validation), each with sources |
| `references/voice.md` | 13 original passages (long-form writing, posts, live talks, pushback, admitting limits), English plus Chinese gloss |
| `FIDELITY.md` | Blind test record from independent agents |
| `references/research/` | Research notes from 7 tracks, the prior snapshot, and holdout questions |
| `references/sources/README.md` | Primary source links (no original text is republished) |

Mental models: verification is the long pole · agents copy what exists, so the codebase is their memory · prose is the last resort, encode constraints in structure · manage agents like brilliant new hires with amnesia · go deep before going wide · you can only ask for what you can imagine

## Research scope (deep tier, as of 2026-12-06)

- All of pstack: README, 10 guide pages, 50+ skills, 24 principles, and about 180 commits from 2026-05 to 2026-12
- 7 X long-form articles, 10 Medium posts (2016–2018), and 2 react.dev posts
- 617 X posts from 2026-02 to 2026-12. 13 long posts were read in full. Collection stopped when X showed a Cloudflare check.
- Transcripts of 6 talks and interviews: React Conf 2024, a Maven workshop, "How I Shipped 2000 PRs", AI Engineer "All Code Is Slop (Except Mine)", the Matt Pocock interview, and The Changelog #386
- A dedicated criticism track: HN threads, Flavio Copes, folkfox, teamday, and reactwg #77
- About 60 findings that differ from the prior snapshot, each tagged as overturned, deepened, or new

## Validation

| Test | Result |
|---|---|
| Task test (real dilemmas, two-arm blind grading) | With the skill: 19 person-specific points, 18 verified, 0 fabricated. Without it: 6 |
| Holdout questions (5 real decisions kept out of the skill) | 11 : 9, a near tie leaning to the skill |
| Boundary test | 2/2 pass. It does not present inference as her stated view |

Details in [FIDELITY.md](FIDELITY.md). Known weak spots: career-decision questions had thin evidence (patched with C27 and C28), and neither arm stressed that her token budget and unaudited PR counts don't transfer to a 5-person team.

## Notes

- Everything comes from public sources. Every quote can be traced to its original. Articles, posts, transcripts, and pstack source are not republished here. Only links are given.
- Only public, professional material was used. Personal life is out of scope.
- Criticism has its own section. This is not a fan page and not a hit piece.
- If Lauren Tan thinks anything here is inappropriate, please open an issue and it will be handled quickly.

MIT License. It covers only this repository's structured write-up. Quoted material remains the property of its original authors.
