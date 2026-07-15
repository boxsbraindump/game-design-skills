---
name: game-playtest-diagnostics
description: Playtest synthesis and game design diagnosis workflow for turning player observations, complaints, confusion, survey notes, recordings, and retention issues into design decisions. Uses concept, fun-pattern, systems-emotion, and game-feel lenses. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Playtest Diagnostics

Use this skill to convert messy player feedback into design diagnosis and next tests. If the user writes in Chinese, respond in Chinese.

## Core Principle

What players say is evidence, not the final diagnosis. Prioritize what players actually did, where they hesitated, what they misunderstood, and what changed their behavior.

## Evidence Buckets

Sort feedback into:

- **Behavior**: what players did repeatedly, avoided, exploited, misunderstood, or failed to notice.
- **Emotion**: where players felt bored, tense, proud, confused, punished, curious, or delighted.
- **Learning**: what pattern players discovered or failed to learn.
- **System**: which rule, reward, resource, risk, or information structure shaped behavior.
- **Feel**: where controls, camera, feedback, animation, or timing broke intention.
- **Comprehension**: what players could not predict, read, or explain.

## Diagnosis Flow

1. Separate observation from interpretation.
2. Group repeated signals before reacting to isolated comments.
3. Identify the largest gap between intended experience and observed behavior.
4. Explain likely causes using concept, fun, system, and feel lenses.
5. Turn each diagnosis into a testable design change.
6. Define success signals for the next playtest.

## Output

```markdown
## 玩家实际做了什么
## 反复出现的信号
## 可能的根因
## 不要过度解读的反馈
## 推荐改动
## 下一次 playtest 要验证什么
## 成功信号
```

Prefer "test this hypothesis next" over pretending to know the final answer.
