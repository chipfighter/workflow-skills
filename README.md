<div align="center">

<img src="assets/banner.svg" width="100%" alt="coding-skills: 让编程 agent 守住工程的基本功 · Engineering basics for coding agents.">

[![Skills](https://img.shields.io/badge/skills-6-16161D)](#skills) [![License: MIT](https://img.shields.io/badge/license-MIT-16161D)](LICENSE) [![Claude Code](https://img.shields.io/badge/Claude_Code-skills-E4533A)](#install) [![Codex](https://img.shields.io/badge/Codex-skills-E4533A)](#install)

</div>

和编程 agent 一起写代码时用的技能：动手前把需求问透，先写测试再写实现，调试先造一条能复现的命令，检查以后的 AI 会话还能不能接着维护，再把每次会话里你的纠正沉淀成规则。

<sub>Skills for writing code with coding agents: grill the requirements before any code, write the failing test first, debug from a command that reproduces the bug, check that future AI sessions can keep maintaining the codebase, and turn your corrections into rules.</sub>

<a id="skills"></a>

## 技能 · Skills

<table>
<tr><td colspan="2"><b>规划</b> · <sub>Plan</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/spec-grill.svg" width="84" alt=""></td>
<td><a href="skills/spec-grill/SKILL.md"><b>spec-grill</b></a> · 追问<br>
动手前把需求问透：按决策树一轮轮追问，每题带推荐答案；问完写成带验收条件的需求单，做完按它核对漏做、多做和做错。<br>
<sub>Grills you on the requirements before any code, one round at a time with a recommended answer for each question, then checks the finished change against the agreed spec.</sub></td>
</tr>
<tr><td colspan="2"><b>实现</b> · <sub>Build</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/test-first.svg" width="84" alt=""></td>
<td><a href="skills/test-first/SKILL.md"><b>test-first</b></a> · 测试<br>
先写一个会失败的测试，再写刚好让它通过的代码；只测公开接口，期望值不照着代码算，替身只用在外部边界。<br>
<sub>Red before green, one small slice at a time: tests through public interfaces, expected values from an independent source, mocks only at system boundaries.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/bug-diagnosis.svg" width="84" alt=""></td>
<td><a href="skills/bug-diagnosis/SKILL.md"><b>bug-diagnosis</b></a> · 调试<br>
先造一条能稳定复现 bug 的命令再找原因；缩小复现，列出能被证伪的猜测，一次只改一个变量，修好后补回归测试、清掉调试日志。<br>
<sub>Builds a command that reproduces the bug before any guessing, then minimises it, ranks falsifiable hypotheses, changes one thing at a time and leaves a regression test.</sub></td>
</tr>
<tr><td colspan="2"><b>检查</b> · <sub>Review</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/arch-review.svg" width="84" alt=""></td>
<td><a href="skills/arch-review/SKILL.md"><b>arch-review</b></a> · 架构<br>
检查一个代码项目是否解耦、以后的 AI 会话能不能持续维护和扩展它，出一份带证据、改法和执行顺序的报告。<br>
<sub>Checks whether a codebase is decoupled enough for future AI sessions to keep maintaining it, and writes a report with evidence, fixes and an order of work.</sub></td>
</tr>
<tr><td colspan="2"><b>沉淀</b> · <sub>Keep</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/session-retro.svg" width="84" alt=""></td>
<td><a href="skills/session-retro/SKILL.md"><b>session-retro</b></a> · 复盘<br>
做完一件事后复盘这次会话，把你的纠正、改过的要求和认可记成带适用范围的反馈；同类问题第二次出现，再提议写进 skill 或 AGENTS.md。<br>
<sub>After a task, records your corrections and approvals as scoped feedback, and proposes a rule once the same issue comes back.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/agent-doc-writing.svg" width="84" alt=""></td>
<td><a href="skills/agent-doc-writing/SKILL.md"><b>agent-doc-writing</b></a> · 写法<br>
写 skill、CLAUDE.md、AGENTS.md 的方法：触发描述怎么写，什么放正文、什么拆出去，每一步的完成标准，删掉模型本来就会做的话。<br>
<sub>How to write skills, CLAUDE.md and AGENTS.md so agents take the same path every run: trigger wording, what to split out, completion criteria and pruning.</sub></td>
</tr>
</table>

<a id="install"></a>

## 安装 · Install

**让 AI 帮你装**：把这句话发给 Claude Code 或 Codex，默认装上这里的全部技能；只想装其中几个，就在后面写上名字。

```text
帮我安装这个仓库里的技能：https://github.com/chipfighter/coding-skills
```

<sub>Or in English: “Install the skills from https://github.com/chipfighter/coding-skills”. Add names to install only some.</sub>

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

- git，以及项目自己的构建、lint 和测试命令。技能不额外装依赖；项目还没有测试框架时，test-first 会先问你要不要加。<sub>git and the project's own build, lint and test commands. Nothing extra gets installed; test-first asks before adding a test framework.</sub>

## 同系列 · Series

- `01` [aigc-skills](https://github.com/chipfighter/aigc-skills) — 把 AI 生图生视频，变成可以导演的事 · 9 个技能
- `02` [video-skills](https://github.com/chipfighter/video-skills) — 用代码做有风格的短视频 · 2 个技能
- `03` [design-skills](https://github.com/chipfighter/design-skills) — 界面和标志，先定方向再动手 · 2 个技能
- `04` **coding-skills**（这里）— 让编程 agent 守住工程的基本功 · 6 个技能

## 许可 · License

MIT，见 [LICENSE](LICENSE)。

收进来的第三方代码保留各自的许可证 · Third-party code keeps its own license:

- [skills/agent-doc-writing/THIRD_PARTY.md](skills/agent-doc-writing/THIRD_PARTY.md)
- [skills/arch-review/THIRD_PARTY.md](skills/arch-review/THIRD_PARTY.md)
- [skills/bug-diagnosis/THIRD_PARTY.md](skills/bug-diagnosis/THIRD_PARTY.md)
- [skills/spec-grill/THIRD_PARTY.md](skills/spec-grill/THIRD_PARTY.md)
- [skills/test-first/THIRD_PARTY.md](skills/test-first/THIRD_PARTY.md)
