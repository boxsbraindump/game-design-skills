---
name: game-design-lenses
description: Game design critique and prototyping workflow inspired by Jesse Schell's The Art of Game Design, Raph Koster's Theory of Fun for Game Design, Tynan Sylvester's Designing Games, and Steve Swink's Game Feel. Use when designing, reviewing, improving, playtesting, or diagnosing games, game loops, mechanics, controls, player experience, fun, feedback, difficulty, pacing, tactile game feel, or prototype priorities. Supports Chinese game design feedback when the user writes in Chinese.
---

# Game Design Lenses

Use this skill to turn a game idea, prototype, feature, or playtest result into concrete design questions and next actions. If the user writes in Chinese, respond in Chinese.

## 核心流程

1. 先确认目标玩家体验，再评价机制。
2. 描述当前核心循环：玩家目标、玩家动作、系统响应、反馈、奖励或后果、下一个决策。
3. 套用四组镜头：
   - **体验镜头**：玩家应该感到什么、注意什么、决定什么、记住什么。
   - **学习/乐趣镜头**：玩家正在学习什么模式，以及游戏如何让这种学习持续有趣。
   - **体验工程镜头**：规则、激励、信息、资源、风险、叙事如何共同制造体验。
   - **手感镜头**：输入、运动、响应、物理、动画、音效、镜头、特效如何形成触觉质量。
4. 找出目标体验和实际体验之间最大的差距。
5. 提出能验证这个差距的最小原型或 playtest。
6. 最后给出 3-7 个具体改动或实验，并按影响力和实现成本排序。

## 快速检查

除非用户要求深入分析，否则先用这些问题：

- 这个游戏的核心幻想或承诺是什么？
- 玩家反复做什么？为什么这个动作会持续有趣？
- 玩家主要在学习什么技能、模式或心智模型？
- 哪些选择有真实权衡，而不是单纯忙碌？
- 哪些反馈让玩家知道自己行动了、变强了、失败了、冒险了、发现了什么？
- 控制、镜头、时机、受击、动画、声音或物理里，哪里显得延迟、模糊、无重量或嘈杂？
- 下一版可玩原型里，哪一个改动最能让目标体验变清晰？

## 输出格式

分析概念时使用：

```markdown
## 目标体验
## 当前核心循环
## 最有价值的设计机会
## 风险 / 未知
## 下一个原型
## Playtest 问题
```

诊断功能时使用：

```markdown
## 观察到的问题
## 可能原因
## 镜头分析
## 推荐实验
## 成功信号
```

整理 playtest 时使用：

```markdown
## 玩家实际做了什么
## 玩家似乎学到了什么
## 摩擦点
## 手感观察
## 设计决策
## 下一次测试
```

## 参考材料

当用户要求某本书的精华、深入批评、或想知道建议来自哪个设计镜头时，读取 `references/book-lenses.md`。

不要长篇引用或复现书籍内容。使用原创综合、短转述和可执行的设计清单。
