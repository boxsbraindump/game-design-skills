# Game Design Lenses Skill

一个用于游戏设计分析、原型规划、玩法诊断和 playtest 复盘的 Codex skill。

这个 skill 综合了四本经典游戏设计书的核心思想：

- Jesse Schell - *The Art of Game Design: A Book of Lenses*
- Raph Koster - *Theory of Fun for Game Design*
- Tynan Sylvester - *Designing Games: A Guide to Engineering Experiences*
- Steve Swink - *Game Feel*

它不是书籍摘录，也不是原书替代品，而是把这些书的设计思想整理成可执行的游戏设计检查流程。

## What It Does

`game-design-lenses` 可以帮助你：

- 评估一个游戏点子是否有清晰的核心乐趣
- 把模糊概念整理成目标体验和核心循环
- 诊断 demo 或原型为什么不好玩
- 改进动作、移动、攻击、镜头、反馈等游戏手感
- 整理 playtest 反馈并决定下一轮该测什么
- 判断哪些功能应该保留、砍掉或推迟
- 为下一版原型制定更小、更明确的验证目标

## Core Ideas

这个 skill 使用四组设计镜头：

### 1. Experience Lens

来自 Jesse Schell。

先定义玩家应该获得什么体验，再判断机制、美术、声音、故事和 UI 是否共同服务这个体验。

### 2. Learning / Fun Lens

来自 Raph Koster。

把乐趣理解为玩家学习模式、形成假设、练习、掌握和遇到变化的过程。

### 3. Experience Engineering Lens

来自 Tynan Sylvester。

分析规则、资源、风险、信息、激励和反馈如何稳定制造玩家情绪。

### 4. Game Feel Lens

来自 Steve Swink。

检查输入响应、运动曲线、碰撞、动画、镜头、音效和反馈是否让游戏动作有触感。

## Installation

把 `game-design-lenses` 文件夹放到你的 Codex skills 目录中：

```text
~/.codex/skills/game-design-lenses
```

Windows 示例：

```text
C:\Users\<YourName>\.codex\skills\game-design-lenses
```

目录结构应类似：

```text
game-design-lenses/
  SKILL.md
  agents/
    openai.yaml
  references/
    book-lenses.md
```

## Usage

在 Codex 中使用：

```text
Use $game-design-lenses 帮我评估这个游戏点子：
玩家是一名梦境修理工，需要进入不同人的梦里修复坏掉的记忆。
```

也可以用于诊断具体问题：

```text
Use $game-design-lenses 帮我诊断：
我的俯视角动作 roguelike 战斗很乱，玩家不知道自己为什么死。
核心动作是闪避、近战、吸收敌人能力。
```

或者整理 playtest：

```text
Use $game-design-lenses 帮我整理 playtest 反馈：
3 个玩家不知道死亡原因，2 个玩家觉得奖励不明显，1 个玩家喜欢闪避反击。
下一版我应该优先改什么？
```

## Recommended Prompt Format

```text
Use $game-design-lenses 帮我分析：
游戏类型：
玩家扮演：
核心动作：
目标体验：
目前问题：
我想得到：
```

不需要每一项都填满。这个 skill 的作用就是帮助你把模糊想法整理成可执行的设计判断。

## Example Outputs

它通常会输出：

- 目标体验
- 当前核心循环
- 最有价值的设计机会
- 风险和未知
- 下一个最小原型
- playtest 问题
- 推荐实验
- 成功信号

## Notes

本项目是对四本游戏设计书的原创综合和实战化整理。

它不会包含原书长篇内容，也不用于替代阅读原书。建议在真正深入学习游戏设计时阅读原书，并把这个 skill 当成日常设计工作中的检查工具。

## License

如果你公开发布，可以根据自己的偏好选择许可证。常见选择：

- MIT License：适合希望别人自由使用和修改
- CC BY 4.0：适合偏知识整理/文档型项目，并要求署名
- All Rights Reserved：适合暂时不想开放复用
