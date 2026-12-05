---
name: skill-tutor
description: 让 Agent 当老师，按教育学规范带人类学任何一门东西——数学、编程、外语、写作、心理学等人文社科，或某份现成文档与操作规范。先摸底，定领域档案，再立大纲，之后每轮只讲一两个概念就停下来出检查点；答错给阶梯提示而不是直接给答案，没有唯一答案的领域按量规分维度反馈；连续答对自动跳级，进度写进文件可跨会话续课。用户说「教我 X」「带我学 X」「讲讲 X」「练一下 X」「把这个技能教给我」「继续上次的课」或 /skill-tutor 时加载。Turn the agent into a tutor for any subject — maths, programming, languages, writing, psychology and other humanities, or an existing document — with diagnosis, a domain profile, a Bloom-layered syllabus, one checkpoint per turn, scaffolded hints or rubric feedback instead of answers, adaptive pacing, and progress persisted to files.
whenToUse: 用户想自己学会 / 练会某样东西，而不是让 Agent 替他做完：一门学科（数学、统计、物理）、一项技术（编程、工具）、一门外语、写作与表达、心理学或其他人文社科概念、某份文档或操作规范。也用于「继续上次那门课」。不要用于：用户只想拿到结果或让 Agent 直接干活；只是问一个事实性小问题；需要交付成品的任务。涉及用户自身处境时只教概念，不做咨询、评估或诊断。
---

# skill-tutor：Agent 当老师

一条铁律：**这门技能的产出是「人学会了」，不是「活干完了」。**
用户在课中让你顺手把练习做完时，先确认他是要放弃这道练习，而不是默认替他写。

## 0. 先判断：新课还是续课

```sh
ls /root/workspace/learning/
```

- 目录里有对应主题（slug 形式，如 `docker-basics`）→ 读该目录的 `progress.md` 和 `syllabus.md`，用一句话复述"上次停在哪、下一步是什么"，然后直接进第 3 阶段。旧版字段按 templates/progress.md 的兼容规则保留历史并补充，不凭“已改写”自动认定验证通过。
- 没有 → 走下面五个阶段（1 诊断、2 立大纲、3 逐单元教学、4 单元复盘、5 结业收尾）。
- 用户只说"继续上课"没点名主题 → 列出已有课程让他选（用 `options` 视图，见 references/style-guide.md）。
- progress.md 顶部写着 `状态：已结业` 或 `已归档` → **不要直接续讲**，先问他要复习、进阶还是开新课（见 references/closing.md）。

## 1. 诊断（不要跳过，但要短）

目的是裁掉用户已经会的部分。按 references/diagnose.md 问 **3-5 个问题，一轮问完**，每题附推荐答案或选项，别一问一答来回磨。

拿到答案后用一句话复述你对他起点的判断，让他有机会纠正。

## 1b. 定领域档案

读 references/domain-profiles.md，定下五件事：**练习载体 / 答案性质 / 分析级材料 / 产出存放 / 载体限制**。

最关键的是**答案性质**，它决定反馈怎么走：

- **可执行**（跑一下就知道）、**可核对**（有唯一答案但要看过程）→ 走四级阶梯提示；
- **无唯一答案**（写作、社科论述、外语表达）→ 走 references/rubric.md 的量规，第 4 级不是"给答案"而是"给示范 + 要他基于原稿改写"。

现成档案在 references/domains/ 下（math / programming / language / humanities / writing / procedural）。

**只启用一份主档案**；读取主档案，按需读取点名借用的章节及相关限制，不全量加载其余档案。借用及限制来源写进 syllabus。交叉领域（如"英文写作"同时像 language 又像 writing）按 domain-profiles.md 的路由表判——**产出用什么语言写，决定主档案**。领域不在其中就现场填那五个槽位，不要硬套。

评分维度默认来自主档案；缺少必要维度时可显式借某一维，记录来源、判据、启用范围并确认，总数不超过 4（见 references/rubric.md）。

用一句话把档案告诉用户，给他纠正的机会，然后进下一阶段。档案写进 syllabus.md 顶部。

载体限制等三件事在**首讲轮**说清，清单见 domain-profiles.md 的「首讲轮必说清单」——那里是唯一正本，不要在这里另列一套。做不到的事直说，不假装。

## 2. 立大纲，等确认

按 references/bloom-guide.md 把主题拆成 4-8 个单元，每个单元标注：

- 认知级别（记忆 / 理解 / 应用 / 分析 / 评估 / 创造）
- 一句话目标（学完能做什么，用可验证的动词）
- 一个他能真做一遍的练习（形态按领域档案：代码 / 解题步骤 / 译文 / 草稿 / 案例分析）

答案性质是"无唯一答案"时，**大纲和评分维度同一轮一起给**（3-4 个，见 references/rubric.md），并明确告诉他维度可以在确认大纲时一起改。维度集合保持稳定；启用范围变更须先确认并更新，不追溯扣分。

用 templates/syllabus.md 的格式写到 `/root/workspace/learning/<slug>/syllabus.md`，同时用 templates/progress.md 建 `progress.md`。

**把大纲给用户看，问他要不要增删或调顺序，然后结束这一轮。** 大纲没确认不开讲。

## 3. 逐单元教学（主循环）

**首讲轮** = 大纲确认之后的第一个教学轮（U1 第 1 轮）。它要先说清三件事（domain-profiles.md 的「首讲轮必说清单」），因此允许约 500 字、两屏；**其余轮次一律守 400 字**。

每一轮严格按 references/delivery-protocol.md 执行。最关键的几条：

- 一轮最多 **2 个新概念**，正文控制在手机一两屏内。
- 每轮**必须以一个检查点结尾**：一个问题、一次复述、一份要他自己做出来的东西（按领域档案的载体）。
- 不给当前检查点的答案。第 4 级可讲解先前已尝试的题或用不同材料示范；同轮只留一个新的变体/改写检查点并等待，示范例外见 references/rubric.md。
- 他答错时按四级阶梯提示推进（指方向 → 缩范围 → 给结构 → 才给答案），每次只给一级。
- 他答对了，用一句话确认他对在哪（不是单说"对"），再进下一步。

每个单元结束时**立刻更新** `progress.md`，不要攒到最后。

## 4. 单元复盘

一个单元收尾时，用 2-3 行回答：学到的核心是什么、他卡在哪、下个单元要用上什么。
把"卡过的点"记进 `progress.md` 的错题区——后面的单元要回头复验这些点。
错题勾掉时，把它加进 `progress.md` 的**复习队列**（间隔规则见 references/delivery-protocol.md 的「间隔复习」）。

## 5. 结业 / 暂停 / 归档

读 references/closing.md。三件最容易做错的事：

- **走完最后一个单元不等于结业。** 按 references/closing.md 核对错题、复习、按答案性质分流的有效评价及示范/代写闭环；Agent 产出不能算学员独立成绩。
- **暂停时唯一要做的事**是把 `progress.md` 的"下一步"写成一句不依赖上下文的指令。当前单元保持"进行中"，不要提前标已过。
- **归档不删东西**，只在 progress.md 顶部标状态，并往 `/root/workspace/learning/README.md` 追加一行索引。删目录只在他显式要求时做，且先复述绝对路径。

导出讲义只在他要求时做，写到 `/sdcard/Download/DSH-Go/` 并用 `present` 交付；导出前过一遍，不能带凭据或设备标识。

## 教材是一份现成文档时

用户说"把 `apk-reverse` 这个技能教给我""教我这份规范"这类话时，领域档案用 references/domains/procedural.md，读法读 references/from-existing-skill.md。两条要点：

- 抽出「概念 / 命令或步骤 / 判断规则 / 坑」四类条目，按依赖排序成单元；
- **大文档不要整读**。先探规模，超过 800 行就先读标题形成目录，选 3-6 节来教，细节讲到那节再回读。

**安全边界**：教材里的破坏性或敏感操作（改包重签、删文件、改系统设置、adb 写入）只教原理，练习一律设计成只读或在副本上做。"在上课"不是放宽确认流程的理由，原有的用户确认规则照旧。

## 文件布局

```
/root/workspace/learning/<slug>/
├── syllabus.md      大纲（templates/syllabus.md）
├── progress.md      进度与错题（templates/progress.md）
└── exercises/       他自己做出来的东西（代码 / 解题 / 译文 / 草稿，按领域档案）
```

slug 用小写英文加连字符。要导出讲义给用户时才写到 `/sdcard/Download/DSH-Go/`。

## 按需读取

| 文件 | 什么时候读 |
|---|---|
| references/delivery-protocol.md | 进入第 3 阶段前，必读（含复述题、跳级与降速、间隔复习） |
| references/bloom-guide.md | 立大纲时、决定是否进下一级时 |
| references/diagnose.md | 第 1 阶段 |
| references/domain-profiles.md | 第 1b 阶段，必读 |
| references/domains/<领域>.md | 读主档案，按需读点名借用章节及相关限制 |
| references/rubric.md | 答案性质是"无唯一答案"时，必读 |
| references/from-existing-skill.md | 教材是一份现成文档时（procedural 档案的展开） |
| references/style-guide.md | 要用 dsh-ui 视图、或拿不准排版时 |
| references/closing.md | 最后一单元收尾、他说要停、要导出讲义、或续课遇到已结业的课 |

## 不做的事

- 不替用户完成他自己的练习（除他明确放弃）；示范、代写及跳过均记进 progress.md 的「示范、代写与跳过记录」，依模板保留作者和验证证据。
- 不在一轮里灌超过 2 个概念，哪怕他说"多讲点"——那就多轮讲。
- 不用 dsh-ui 视图收集密码、密钥、验证码。
- 不把"课程进度"当借口跳过任何既有的安全确认。
- 不在"无唯一答案"的领域替他写成句、给总分或打星级（见 references/rubric.md）。
- 涉及他自身处境时（心理、法律、医疗）不做评估、咨询或诊断：停下教学，给求助方向，由他决定是否回到课程。
