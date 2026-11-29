<div align="center">

<img src="assets/banner.svg" width="100%" alt="workflow-skills: 让下一个 AI 会话接得住 · So the next AI session can pick up the work.">

[![Skills](https://img.shields.io/badge/skills-2-16161D)](#skills) [![License: MIT](https://img.shields.io/badge/license-MIT-16161D)](LICENSE) [![Claude Code](https://img.shields.io/badge/Claude_Code-skills-E4533A)](#install) [![Codex](https://img.shields.io/badge/Codex-skills-E4533A)](#install)

</div>

和编程 agent 长期合作时用的技能：一个检查代码库能不能让以后的 AI 会话接着维护，一个把每次会话里你的纠正和认可沉淀成规则。

<sub>Skills for working with coding agents over the long run: one checks whether future AI sessions can keep maintaining a codebase, the other turns your corrections and approvals into rules.</sub>

<a id="skills"></a>

## 技能 · Skills

<table>
<tr>
<td width="96" align="center"><img src="assets/frames/arch-review.svg" width="84" alt=""></td>
<td><a href="skills/arch-review/SKILL.md"><b>arch-review</b></a> · 架构<br>
检查一个代码项目是否解耦、以后的 AI 会话能不能持续维护和扩展它，出一份带证据、改法和执行顺序的报告。<br>
<sub>Checks whether a codebase is decoupled enough for future AI sessions to keep maintaining it, and writes a report with evidence, fixes and an order of work.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/session-retro.svg" width="84" alt=""></td>
<td><a href="skills/session-retro/SKILL.md"><b>session-retro</b></a> · 复盘<br>
做完一件事后复盘这次会话，把你的纠正、改过的要求和认可记成带适用范围的反馈；同类问题第二次出现，再提议写进 skill 或 AGENTS.md。<br>
<sub>After a task, records your corrections and approvals as scoped feedback, and proposes a rule once the same issue comes back.</sub></td>
</tr>
</table>

<a id="install"></a>

## 安装 · Install

**让 AI 帮你装**：把这句话发给 Claude Code 或 Codex，默认装上这里的全部技能；只想装其中几个，就在后面写上名字。

```text
帮我安装这个仓库里的技能：https://github.com/chipfighter/workflow-skills
```

<sub>Or in English: “Install the skills from https://github.com/chipfighter/workflow-skills”. Add names to install only some.</sub>

**手动装**：把 `skills/` 里要用的文件夹整个复制过去，然后重开一个会话。

| 客户端 · Client | 复制到 · Copy into |
|---|---|
| Claude Code | `~/.claude/skills/<名字>/` |
| Codex | `~/.agents/skills/<名字>/` |

<details>
<summary>给安装它的 AI · For the installing agent</summary>

只装 `skills/` 下的文件夹，每个都整个复制，里面的文件一个不落；仓库里其他东西不用装。用户没说装哪个就全部装上。目标位置已有同名文件夹时，先问用户是覆盖还是保留。装完提醒用户重开会话。

<sub>Install only the folders under `skills/`, each copied whole with every file inside; nothing else in the repo is needed. Install all of them unless the user named some. Ask before replacing a folder of the same name, and remind the user to start a new session.</sub>

</details>

## 需要什么 · Requirements

- git。arch-review 会运行项目自己已有的构建、lint 和测试命令，不额外装依赖。<sub>git; arch-review runs the project's own build, lint and test commands.</sub>

## 同系列 · Series

- `01` [aigc-skills](https://github.com/chipfighter/aigc-skills) — 把 AI 生图生视频，变成可以导演的事 · 9 个技能
- `02` [video-skills](https://github.com/chipfighter/video-skills) — 用代码做有风格的短视频 · 2 个技能
- `03` [design-skills](https://github.com/chipfighter/design-skills) — 界面和标志，先定方向再动手 · 2 个技能
- `04` **workflow-skills**（这里）— 让下一个 AI 会话接得住 · 2 个技能

## 许可 · License

MIT，见 [LICENSE](LICENSE)。
