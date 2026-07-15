---
name: game-feel-lab
description: Game feel, controls, movement, combat response, camera, input, hit feedback, animation timing, juice, and virtual sensation diagnostic workflow inspired by Steve Swink's Game Feel. Use when tuning movement, jumping, attacks, aiming, collision, camera shake, responsiveness, impact, weight, polish, or tactile quality. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Feel Lab

Use this skill to diagnose and improve the tactile sensation of controlling a game. If the user writes in Chinese, respond in Chinese.

## Core Principle

Feel is not late-stage decoration. It is the moment-to-moment connection between player intention and virtual response.

## Feel Stack

Inspect the most repeated action through this stack:

1. **Input**: latency, buffering, dead zones, hold/tap rules, cancel windows.
2. **Response**: acceleration, deceleration, turn speed, recovery, gravity, hitstop, recoil.
3. **Context**: level geometry, enemy spacing, collision shape, camera framing, speed readability.
4. **Rules**: what counts as a hit, miss, dodge, block, cancel, combo, or failure.
5. **Metaphor**: does the motion match the fantasy: heavy, sharp, floaty, sticky, elastic, graceful, brutal, precise?
6. **Polish**: animation, sound, particles, shake, trails, flash, rumble, UI confirmation.

## Diagnosis Flow

1. Name the target feel in 3-5 adjectives.
2. Identify the action that players repeat most.
3. Locate the broken layer: input, response, context, rules, metaphor, or polish.
4. Propose tuning knobs with direction, not just "make it better".
5. Define a micro-test area or combat sandbox for repeated comparison.

## Common Fix Patterns

- Feels delayed: reduce startup, add input buffering, shorten recovery, confirm input immediately.
- Feels weightless: adjust acceleration/gravity, add anticipation, impact pause, bassier sound, stronger landing state.
- Feels slippery: increase friction/deceleration, improve turn control, clarify collision.
- Feels weak: strengthen hit reaction, freeze frames, enemy stagger, sound transient, camera impulse, damage readability.
- Feels chaotic: reduce overlapping effects, improve enemy tells, stabilize camera, clarify hit rules.
- Feels stiff: add cancel windows, coyote time, animation blending, buffered actions, responsive facing.

## Output

```markdown
## 目标手感
## 当前手感问题
## 可能出问题的层级
## 具体调参方向
## 需要增加或减少的反馈
## 最小手感测试场
## 成功信号
```

Do not stop at "add juice"; specify what feedback fires at input, action start, impact, success, failure, and recovery.
