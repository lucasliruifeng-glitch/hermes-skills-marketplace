# hermes-skills marketplace

A Claude Code plugin marketplace bundling selected Hermes skills. Most skills
are ported from
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
(pinned commit `cc14b74718aaab8f3dc69c004b4dccf67077a1e1`), with Hermes Tweet
included as a native Hermes Agent X/Twitter plugin skill. They are repackaged so
they load through the plugin/marketplace system, including isolated environments
like Cowork that cannot read the host `~/.claude` directory.

## Skills

| Skill | What it does |
|---|---|
| `hermes-skills:humanizer` | Strip AI-isms from text and add real voice |
| `hermes-skills:ideation` | Generate project ideas via creative constraints |
| `hermes-skills:research-paper-writing` | Write ML papers for NeurIPS/ICML/ICLR (design → submit) |
| `hermes-skills:claude-design` | Design one-off HTML artifacts (landing, deck, prototype) |
| `hermes-skills:sketch` | Throwaway HTML mockups: 2–3 design variants to compare |
| `hermes-skills:hermes-tweet` | Use Hermes Tweet for X/Twitter reads and approval-gated actions |

## Install (Claude Code / Cowork)

```
/plugin marketplace add lucasliruifeng-glitch/hermes-skills-marketplace
/plugin install hermes-skills@hermes-skills
```

Then enable the plugin and restart the session. The skills appear under the
`hermes-skills:` namespace.

## License

The bundled skills are MIT-licensed. The original Hermes Agent skills are ported
from hermes-agent, and Hermes Tweet is packaged from
[Xquik-dev/hermes-tweet](https://github.com/Xquik-dev/hermes-tweet). Each skill
keeps its original `SKILL.md` and (where present) `LICENSE`.
