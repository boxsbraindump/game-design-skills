# Game Design Skills

A Codex skill pack for game design critique, prototype planning, game feel analysis, fun diagnosis, systems design, and playtest synthesis.

这是一套面向游戏创作者的 Codex skills。它综合了四本经典游戏设计书的核心思想，并把它们拆成更容易调用的专项工具。

- Jesse Schell - *The Art of Game Design: A Book of Lenses*
- Raph Koster - *Theory of Fun for Game Design*
- Tynan Sylvester - *Designing Games: A Guide to Engineering Experiences*
- Steve Swink - *Game Feel*

This repository does not reproduce the books. It provides original, practical workflows inspired by their design ideas.

## Skill Pack Structure

```text
game-design-skills/
  README.md
  game-design-index/
  game-design-lenses/
  game-concept-lenses/
  game-fun-patterns/
  game-systems-emotion/
  game-feel-lab/
  game-playtest-diagnostics/
  game-prototype-planner/
```

## Skills

### `$game-design-index`

Use this when you do not know which skill to call.

It routes your request to the right design lens:

- concept
- fun and learning
- systems and emotion
- game feel
- playtest diagnosis
- prototype planning

Example:

```text
Use $game-design-index 帮我判断这个游戏点子应该先从哪个角度分析。
```

### `$game-design-lenses`

The original all-in-one skill.

Use it when you want a general game design critique based on all four books.

Example:

```text
Use $game-design-lenses 帮我评估这个动作解谜游戏的核心循环。
```

### `$game-concept-lenses`

Inspired mainly by Jesse Schell.

Use it for early concepts, core fantasy, target player experience, theme/mechanic coherence, and game pitch clarity.

Example:

```text
Use $game-concept-lenses 帮我把这个模糊点子整理成核心承诺和核心循环。
```

### `$game-fun-patterns`

Inspired mainly by Raph Koster.

Use it when a game feels boring, repetitive, too easy, too confusing, or when you want to understand what players are learning.

Example:

```text
Use $game-fun-patterns 分析为什么这个采集-升级-打怪循环 5 分钟后就腻了。
```

### `$game-systems-emotion`

Inspired mainly by Tynan Sylvester.

Use it for rules, resources, risks, rewards, incentives, uncertainty, depth, balance, and emotional outcomes.

Example:

```text
Use $game-systems-emotion 帮我分析这个资源系统会制造什么玩家情绪。
```

### `$game-feel-lab`

Inspired mainly by Steve Swink.

Use it for movement, combat, input response, camera, hit feedback, animation timing, polish, and tactile game feel.

Example:

```text
Use $game-feel-lab 帮我诊断为什么跳跃很飘、攻击没有打击感。
```

### `$game-playtest-diagnostics`

Use it to turn messy playtest notes into clear design decisions.

Example:

```text
Use $game-playtest-diagnostics 整理这些测试反馈，并告诉我下一版应该优先改什么。
```

### `$game-prototype-planner`

Use it to decide what the next prototype should test and how to scope it.

Example:

```text
Use $game-prototype-planner 帮我决定下一版最小可玩原型应该做什么。
```

## Installation

Copy the skill folders you want into your Codex skills directory.

macOS / Linux:

```text
~/.codex/skills/
```

Windows:

```text
C:\Users\<YourName>\.codex\skills\
```

For the full pack, copy every folder whose name starts with `game-` except `.git`.

Expected installed structure:

```text
~/.codex/skills/
  game-design-index/
  game-design-lenses/
  game-concept-lenses/
  game-fun-patterns/
  game-systems-emotion/
  game-feel-lab/
  game-playtest-diagnostics/
  game-prototype-planner/
```

## Recommended Usage

If you are not sure where to start:

```text
Use $game-design-index ...
```

If you know the exact problem:

```text
Use $game-feel-lab ...
Use $game-fun-patterns ...
Use $game-playtest-diagnostics ...
```

## Prompt Template

```text
Use $game-design-index 帮我分析：
游戏类型：
玩家扮演：
核心动作：
目标体验：
目前问题：
我想得到：
```

You do not need to fill every field. The skills are designed to help clarify messy or early ideas.

## Design Philosophy

This pack is organized by real design tasks rather than by book title.

The books are the intellectual source. The skills are working tools.

In practice, creators usually ask:

- Why is this not fun?
- Why does combat feel bad?
- What should I prototype next?
- Why are players confused?
- Does this concept have a strong core?

So each skill maps to one of those practical questions.

## License

Choose a license before broader public release.

Recommended options:

- MIT License for broad reuse and modification.
- CC BY 4.0 for a documentation/knowledge style release with attribution.
