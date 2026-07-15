---
name: game-design-index
description: Router and front door for the game design skill pack. Use when the user has a game idea, prototype, mechanic, playtest result, game feel issue, fun problem, systems design question, or does not know which game design skill to use. Routes to concept lenses, fun patterns, systems emotion, game feel lab, playtest diagnostics, or prototype planning. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Design Index

Use this skill as the first stop when the user wants game design help but has not named a specific sub-skill. If the user writes in Chinese, respond in Chinese.

## Route The Request

Pick the smallest useful path:

- Use `$game-concept-lenses` when the request is about an early idea, theme, fantasy, target audience, genre fit, mechanics/aesthetics/story coherence, or "is this concept good?"
- Use `$game-fun-patterns` when the request is about whether something is fun, boring, repetitive, too easy, too confusing, or what players are learning.
- Use `$game-systems-emotion` when the request is about rules, resources, rewards, risks, incentives, uncertainty, depth, balance, or emotional outcomes created by systems.
- Use `$game-feel-lab` when the request is about movement, combat, controls, input, camera, hit feedback, juice, animation timing, responsiveness, or tactile sensation.
- Use `$game-playtest-diagnostics` when the request includes player observations, survey notes, complaints, confusion, retention problems, or test results.
- Use `$game-prototype-planner` when the request is about what to build next, how to scope a prototype, or how to test the biggest unknown.

If more than one path applies, combine at most two and explain why.

## Default Triage

Ask or infer:

1. What is the intended player experience?
2. What does the player repeatedly do?
3. What is not working yet?
4. What is the smallest next thing to test?

## Output

Use this structure:

```markdown
## 我会调用的设计镜头
## 当前问题的核心
## 建议使用的小 skill
## 立刻可做的下一步
```

Do not produce a long book report. Route, summarize, and move the user toward action.
