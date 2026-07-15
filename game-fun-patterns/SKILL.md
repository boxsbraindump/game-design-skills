---
name: game-fun-patterns
description: Fun, boredom, mastery, learning-pattern, and replayability analysis inspired by Raph Koster's Theory of Fun for Game Design. Use when a game loop feels boring, shallow, repetitive, too confusing, too easy, solved too quickly, or when evaluating what players learn and why the game is fun. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Fun Patterns

Use this skill to diagnose whether a game is fun because it teaches a learnable pattern that deepens over time. If the user writes in Chinese, respond in Chinese.

## Core Principle

Fun often comes from recognizing, practicing, varying, and mastering patterns. Boredom appears when the pattern is solved; frustration appears when the pattern is unreadable, unfair, or poorly taught.

## Analysis Flow

1. Identify the pattern the player is learning.
2. Separate surface rewards from actual learning pleasure.
3. Check whether feedback lets the player form hypotheses.
4. Find where mastery plateaus or the optimal strategy becomes obvious.
5. Add variation, combination, pressure, or expressive choice without hiding the pattern under noise.

## Pattern Types

- Spatial reading
- Timing and rhythm
- Resource prioritization
- Risk assessment
- Enemy intention reading
- Route optimization
- Social prediction
- System discovery
- Build crafting
- Memory and recognition
- Execution mastery
- Strategic tradeoff evaluation

## Diagnosis

- **Boring**: pattern is solved, repeated without variation, or rewards replace decisions.
- **Confusing**: pattern is hidden, feedback is delayed, or failure does not teach.
- **Shallow**: player improves once, then has no new layer to master.
- **Unfair**: outcome feels unrelated to readable information or player skill.
- **Overloaded**: too many patterns arrive before the first one is learned.

## Output

```markdown
## 玩家正在学习什么
## 当前乐趣来源
## 无聊 / 困惑 / 挫败的原因
## 可以深化的模式
## 推荐改动
## 下一次测试问题
```

Always end with one concrete way to make the core pattern more learnable or more variable.
