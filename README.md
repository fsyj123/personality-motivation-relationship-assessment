# Personality, Motivation & Relationship Assessment Skill

A reusable adaptive interview skill for personality, motivation, social style, relationship dynamics, self-worth, and partner-fit exploration.

## Design

This package intentionally does **not** require every user to answer the same fixed questionnaire.

It uses:

1. **Core-48** reusable coverage;
2. **adaptive discriminator modules** for ambiguous mechanisms;
3. **behavior-event validation** to ground interpretations in real life;
4. **confidence tracking** so tentative conclusions stay tentative;
5. **stop criteria** to avoid unnecessary questionnaire fatigue.

The item bank is reusable. The assessment path and final formulation are personalized.

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── manifest.txt
├── references/
│   ├── question_bank.md
│   ├── branch_rules.md
│   ├── interpretation_framework.md
│   ├── safety_and_boundaries.md
│   └── report_template.md
└── examples/
    └── adaptive_session.md
```

## Install

Copy this repository into the skills directory of an agent/runtime that supports `SKILL.md`-style skills.

The runtime should load `SKILL.md` first and follow references progressively rather than loading every reference file at once.

## Example trigger prompts

- “帮我做一次全面的性格和恋爱模式测试。”
- “我总是开始项目很兴奋但后面没动力，帮我分析我的人格和动力机制。”
- “我正在找对象，想知道自己真正适合什么样的人。”
- “不要只给我 MBTI，我想做一套基于真实行为的全面人格分析。”

## Important limitation

This is a structured self-exploration workflow, not a standardized psychometric instrument or clinical diagnostic tool.

See `references/safety_and_boundaries.md`.
