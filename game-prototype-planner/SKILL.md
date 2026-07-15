---
name: game-prototype-planner
description: Prototype scoping and experiment planning workflow for game development. Use when deciding what to build next, reducing scope, choosing the smallest playable prototype, testing risky assumptions, planning vertical slices, or sequencing design experiments. Inspired by lens-based design and systems-first experience engineering. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Prototype Planner

Use this skill to decide what the next prototype should test. If the user writes in Chinese, respond in Chinese.

## Core Principle

A prototype is not a small version of the whole game. It is a focused test for the riskiest unknown.

## Planning Flow

1. State the intended player experience.
2. List assumptions that must be true for the game to work.
3. Rank assumptions by risk and uncertainty.
4. Choose the smallest playable test for the top assumption.
5. Define what to fake, cut, hardcode, or leave ugly.
6. Define success signals and kill signals.
7. Decide what the next test would be if this one succeeds.

## Prototype Types

- **Core loop prototype**: tests whether the repeated action is compelling.
- **Feel sandbox**: tests movement, combat, camera, input, and feedback.
- **Paper prototype**: tests economy, strategy, resources, and turn structure.
- **Comprehension test**: tests whether first-time players understand goals and feedback.
- **Pacing mock**: tests a 5-10 minute session arc with placeholder content.
- **Content slice**: tests whether one finished example proves the content pipeline.
- **System simulation**: tests balance and emergent behavior before full implementation.

## Scope Rules

- Build only what answers the question.
- Fake everything outside the question.
- Prefer one sharp test over a diluted mini-game.
- Do not polish before the core risk is visible, unless feel itself is the risk.
- Write the playtest question before building.

## Output

```markdown
## 最大未知
## 要验证的假设
## 最小原型
## 需要做
## 可以假装 / 暂时不做
## Playtest 问题
## 成功信号
## 下一步分支
```

End with a build order the user can start implementing.
